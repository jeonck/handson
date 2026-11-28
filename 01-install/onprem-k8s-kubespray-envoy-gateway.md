---
title: On-prem Kubernetes with kubespray, and an Envoy Gateway route that proves itself
date: 2026-11-28
domain: install
tags: [on-prem, cluster-bootstrap, gateway-api]
stack: [ubuntu, kubernetes, kubespray, ansible, calico, containerd, etcd, envoy-gateway, gateway-api, helm]
summary: Build the same three-node cluster kubeadm built by hand, with one Ansible command, then put Envoy Gateway in front of two backends and check that the route decides rather than merely connects. A second cluster.yml run is not a no-op, reset.yml flushes firewall rules it did not create, and three of the checks you would reach for first pass on a cluster that is not serving.
source: handson
env: Ubuntu 24.04.5 LTS · kubespray master 0ed08f8a (2026-11-26) · Kubernetes 1.37.3 · containerd 2.3.7 · etcd 3.7.4 · Calico vxlan · Gateway API 1.6.3 · Envoy Gateway 1.10.0 — run on 3× AWS EC2 t3.medium, not on bare metal
verified: 2026-11-28
verifiability: partial
verifiability-note: Ran on EC2 in one VPC subnet. Bare-metal NIC behaviour, a host firewall that is actually enforced, and multi-subnet VXLAN stay unproven.
duration: 90–120 min
risk: medium
---

> **Verified 2026-11-28 on three EC2 instances, not on bare metal.** Every command below ran in
> order on 3× `t3.medium` (2 vCPU / 4 GB / 30 GB gp3, Ubuntu 24.04.5) in one VPC subnet, with a
> security group that allowed everything inside the group and SSH only from one address. The whole
> run — build, two re-runs, the gateway work, a reset, and teardown — billed **1.64 hours for $0.22**.
>
> **What that does not cover**: real NIC and driver behaviour, a host firewall that something
> depends on (the reset finding below is about exactly that, and it is worse on a machine where
> `ufw` is load-bearing), and VXLAN across subnets, since all three nodes shared one.

[[onprem-3node-kubeadm-ubuntu]] builds this cluster by hand in 133 lines of `bash`. This builds it
with one `ansible-playbook`, and the interesting part is not that it is shorter. It is which of that
document's four traps disappear, which one survives, and what kubespray substitutes in their place.

---

## Topology

| Host | Groups | Role |
|---|---|---|
| `node1` | `kube_control_plane`, `etcd` | control plane, tainted `NoSchedule` |
| `node2` | `kube_node` | worker |
| `node3` | `kube_node` | worker |

Same shape as the kubeadm document, so the numbers compare. One control plane means **two
schedulable nodes**, which matters for anything whose HA values assume three.

## 1. The harness

```hcl title="main.tf"
resource "aws_instance" "node" {
  count                  = 3
  ami                    = data.aws_ami.ubuntu.id   # ubuntu-noble-24.04-amd64-server-*
  instance_type          = "t3.medium"
  key_name               = aws_key_pair.k.key_name
  vpc_security_group_ids = [aws_security_group.sg.id]
  tags                   = merge(local.tags, { Name = "ksp-node${count.index + 1}" })

  root_block_device {
    volume_size           = 30
    volume_type           = "gp3"
    delete_on_termination = true
  }
}
```

The security group opens 22 and 6443 to `<YOUR_IP>/32` and **everything inside the group to itself**.
That last rule is why no port trap in this document reproduces the kubeadm one — see §7.

```bash
terraform apply -auto-approve -var "my_ip=$(curl -s https://checkip.amazonaws.com)"
```

> If your laptop's address changes mid-run, re-run that exact line. It is the whole fix, and §7 has
> the version of this that cost real time.

## 2. Ansible, pinned where kubespray says

```bash
git clone --depth 1 https://github.com/kubernetes-sigs/kubespray.git
cd kubespray && git log -1 --format='%H %ad' --date=short   # 0ed08f8a 2026-11-26
cat requirements.txt                                        # ansible==14.6.0
```

Homebrew's `ansible` was **14.1.0** against kubespray's pinned **14.6.0** — same `ansible-core`
series, different bundled collections. Rather than find out which collection version the difference
lands in, use a venv:

```bash
uv venv --python 3.12 venv && . venv/bin/activate
uv pip install -r kubespray/requirements.txt
ansible --version | head -1    # ansible [core 2.21.6]
```

**You cannot grep the Kubernetes version out of this checkout.** It is computed:

```yaml
kube_version: "{{ (kubelet_checksums['amd64'] | dict2items)[0].key }}"
```

— the first key of the checksum dict, meaning "the newest version this commit knows about".
`containerd_version`, `calico_version` and `gateway_api_version` are built the same way. And because
those defaults live inside the `kubespray_defaults` role rather than in `group_vars`, an ad-hoc
lookup does not see them:

```bash
ansible -i inventory/lab/hosts.yaml node1 -m debug -a 'msg={{ kube_version }}'
# FAILED! => "Error while resolving value for 'msg': 'kube_version' is undefined"
```

The version is knowable only once the play runs, or from the cluster afterwards. Pin `kube_version`
explicitly in `group_vars` if you need to know before you start.

## 3. Inventory

```yaml title="inventory/lab/hosts.yaml"
all:
  hosts:
    node1: { ansible_host: <NODE1_PUBLIC_IP>, ip: <NODE1_PRIVATE_IP>, access_ip: <NODE1_PRIVATE_IP> }
    node2: { ansible_host: <NODE2_PUBLIC_IP>, ip: <NODE2_PRIVATE_IP>, access_ip: <NODE2_PRIVATE_IP> }
    node3: { ansible_host: <NODE3_PUBLIC_IP>, ip: <NODE3_PRIVATE_IP>, access_ip: <NODE3_PRIVATE_IP> }
  children:
    kube_control_plane: { hosts: { node1: } }
    kube_node:          { hosts: { node2: , node3: } }
    etcd:               { hosts: { node1: } }
    k8s_cluster:        { children: { kube_control_plane: , kube_node: } }
    calico_rr:          { hosts: {} }
```

```yaml title="inventory/lab/group_vars/all/lab.yml"
ansible_user: ubuntu
ansible_ssh_private_key_file: ../ksp.pem
ansible_ssh_common_args: '-o StrictHostKeyChecking=no'
```

```bash
cp -r inventory/sample inventory/lab
ansible -i inventory/lab/hosts.yaml all -m ping
```

## 4. Build

```bash
time ansible-playbook -i inventory/lab/hosts.yaml --become cluster.yml
```

**27 minutes 0 seconds**, 536 tasks:

```
node1 : ok=555  changed=127  unreachable=0  failed=0  skipped=711  ignored=4
node2 : ok=396  changed=85   unreachable=0  failed=0  skipped=375  ignored=0
node3 : ok=396  changed=85   unreachable=0  failed=0  skipped=374  ignored=0
```

> **`fatal:` lines in this log are expected.** The first one arrives early:
>
> ```
> TASK [etcd : Get currently-deployed etcd version]
> fatal: [node1]: FAILED! => "cmd": "/usr/local/bin/etcd --version", "rc": 2
> ...ignoring
> ```
>
> That is etcd being asked its version before it exists. `grep fatal:` is the wrong success test and
> will tell you a good run failed — `ignored=4` in the recap is where those went. The signal is
> **`failed=0`**.

## 5. What kubespray substitutes

Against the four failures [[onprem-3node-kubeadm-ubuntu]] actually hit:

| kubeadm trap | kubespray default | checked by |
|---|---|---|
| `conntrack` missing, fatal preflight | installed for `k8s_cluster` members | `dpkg -l conntrack` → `ii 1:1.4.8-1ubuntu1` |
| BIRD needs 179/tcp, every `calico-node` 0/1 | `calico_network_backend: vxlan` — no BGP | no `bird` process; probe is `-felix-ready`; nothing on 179 |
| confd needs 5473/tcp to Typha | not in this path at all | — |
| cgroupfs vs systemd mismatch | `containerd_use_systemd_cgroup: true` | `SystemdCgroup = true` **and** `cgroupDriver: systemd` |
| `scp admin.conf` denied, `0600 root:root` | **unchanged** — `kubeconfig_localhost` defaults false | still `sudo cat` or set the flag |

Three of four are gone. The fourth is identical. And the substitutions are not free:

- **etcd runs as a host systemd service, not a static pod.** `/etc/kubernetes/manifests/` holds only
  `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml`. `kubectl get pods -n
  kube-system` never shows etcd, so every etcd procedure written against kubeadm needs re-reading.
- **`kube_proxy_mode: ipvs`**, not iptables. `ipvsadm -L -n` has the real table.
- Components kubeadm never installs: `nginx-proxy` on each worker (local API server proxy),
  `nodelocaldns` on every node, `dns-autoscaler`. Cluster DNS resolves via **169.254.25.10**, not the
  CoreDNS service address — so a DNS problem has one more hop than you expect.
- 20 binaries in `/usr/local/bin`, including `calicoctl`, `nerdctl`, `crictl`, `etcdutl` and
  `k8s-certs-renew.py`.
- **All 18 addon toggles default to `false`.** kubespray does not hand you more than kubeadm by
  default; it hands you a switch instead of a procedure. The two follow-ups the kubeadm page left
  open are `local_path_provisioner_enabled` and `metallb_enabled`.

## 6. A second `cluster.yml` run is not a no-op

The reason to care: people reach for `cluster.yml` as a drift check.

| | first run | second run |
|---|---|---|
| wall time | 27m 00s | **19m 42s** |
| `changed` (node1/2/3) | 127 / 85 / 85 | **20 / 8 / 8** |

36 tasks still report `changed` on an unchanged cluster, so **`changed=0` never happens** and the
playbook cannot tell you whether anything drifted. The repeat offenders:

```
12  kubernetes/dns_config : Write Kubespray DNS settings to systemd-resolved
10  kubernetes-apps/ansible : Kubernetes Apps | CoreDNS
 6  kubernetes/control-plane : Backup old certs and keys
 4  kubernetes/control-plane : Backup old confs
 3  kubernetes/preinstall : Disable swap
```

The backups overwrite `<file>.old` in place, so they do not pile up — you keep exactly one
generation, refreshed every run. **`Disable swap` reports `changed` on a host with no swap at all**
(`swapon --show` empty, nothing in `/etc/fstab`, `Swap: 0`), which is a changed that means nothing.

The cluster survived both re-runs intact: three nodes `Ready`, 21 pods `1/1`, and a deployment
created before the second run still `3/3` after it. Re-running is safe; it is just not a check.

**Tagged runs are the usable form.** Turning on two addons took **69 seconds** and 43 tasks:

```bash
ansible-playbook -i inventory/lab/hosts.yaml --become cluster.yml --tags gateway_api,helm
```

## 7. Where the port list went, and why blocking it the obvious way does nothing

kubespray's Calico uses VXLAN, so 179/tcp is irrelevant and **4789/udp** carries every cross-node
pod packet instead. The port list did not shrink; it moved. Proving it took three attempts, and the
first two are the point.

```bash
# the honest test: a pod on node3, curled by pod IP from a pod on node2
kubectl exec prober -- curl -s -o /dev/null -w '%{http_code}' http://<POD_IP_ON_NODE3>
```

**Attempt 1 — block it in `filter`:**

```bash
iptables -I INPUT 1 -p udp --dport 4789 -j DROP
```

Still `200`. Ten seconds later the chain explained itself:

```
num   pkts bytes target
1      309 36684 cali-INPUT    <- felix put itself back on top
2        6  1340 DROP  udp dpt:4789   <- my rule, demoted, 6 stray packets
```

Felix re-inserts `cali-INPUT` at position 1 on its refresh cycle and accepts the tunnel traffic
itself. **You cannot firewall Calico's VXLAN from the host's `filter` table**, and the 6-packet
counter is the tell that the rule is live but bypassed. Anyone who "verifies" their firewall blocks
VXLAN this way, sees traffic keep flowing, and concludes the port is not needed has been lied to by
their own test.

**Attempt 2 — raw table, which runs before `filter`:**

```bash
iptables -t raw -I PREROUTING 1 -p udp --dport 4789 -j DROP
```

`200` → **`000`**, 70 packets dropped, and `200` again on removal. 4789/udp is load-bearing.

So the real statement is narrower than "add 4789 to the port table": the port must be open **at the
network boundary** — security group, switch ACL, physical firewall — and the host's own `iptables`
is not where that decision lives any more, because Calico owns those chains. This document's
security group allowed everything inside the group, which is why no port trap reproduced here; a
firewall built from the kubeadm page's port list would fail differently, not identically.

## 8. Envoy Gateway, and a route that decides

```bash
ansible-playbook -i inventory/lab/hosts.yaml --become cluster.yml --tags gateway_api,helm
kubectl get crd | grep gateway.networking.k8s.io   # 10 CRDs, bundle-version v1.6.3, channel standard
```

**`gateway_api_enabled` installs CRDs and no controller.** Apply a `GatewayClass` pointing at a
controller that does not exist and the API accepts it happily:

```
GatewayClass nobody : Accepted=Unknown  Pending  "Waiting for controller"
Gateway orphan-gw   : Accepted=Unknown, Programmed=Unknown  "Waiting for controller"
lastTransitionTime  : 1970-01-01T00:00:00Z
```

> `PROGRAMMED` is **`Unknown`**, not `False`, and `lastTransitionTime` is epoch zero because no
> controller ever wrote one. A check like `kubectl get gateway | grep -v False` passes on a gateway
> that serves nothing.

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm --version 1.10.0 \
  -n envoy-gateway-system --create-namespace --wait --timeout 6m
```

Two things worth knowing, both measured rather than assumed:

- The chart's `crds.enabled: true` ships Gateway API CRDs too, so I expected it to overwrite
  kubespray's. **It did not** — `bundle-version` read `v1.6.3` before and after, because Helm leaves
  existing CRDs alone. Envoy Gateway 1.10.0 runs against kubespray's 1.6.3.
- **The chart creates no `GatewayClass`.** You write it:

```yaml title="gatewayclass.yaml"
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata: { name: eg }
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

```
eg      gateway.envoyproxy.io/gatewayclass-controller   Accepted=True
nobody  example.com/no-such-controller                  Accepted=Unknown
```

### The on-prem wall

```
Gateway eg-gw                 Programmed=False  AddressNotAssigned
envoy-default-eg-gw-63522087  LoadBalancer  EXTERNAL-IP=<none>
HTTPRoute split               Accepted=True  ResolvedRefs=True
```

The route is healthy and nothing is reachable, because a cluster with no cloud load balancer leaves
`type: LoadBalancer` pending forever. The two statuses are reporting different facts, as
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] sets out: the `HTTPRoute` conditions
say the route is wired to its parent, and `Programmed` on the `Gateway` says whether an address
exists. **Both are needed, and neither alone is a readiness check** — a route wired to a gateway
with no address serves nothing. That note reaches for `kubectl port-forward`, which is right for a
kind lab; on a real cluster, either supply a LoadBalancer ([[metallb-l2-onprem]]) or tell Envoy
Gateway to use NodePort through its own config:

```yaml title="envoyproxy-nodeport.yaml"
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata: { name: nodeport, namespace: envoy-gateway-system }
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyService:
        type: NodePort
```

```bash
kubectl patch gatewayclass eg --type=merge -p '{"spec":{"parametersRef":{"group":"gateway.envoyproxy.io","kind":"EnvoyProxy","name":"nodeport","namespace":"envoy-gateway-system"}}}'
```

`Programmed=True`, address `<NODE3_PRIVATE_IP>`, nodePort `30910`.

### Two backends, so the route has something to decide

```yaml title="route.yaml"
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: split }
spec:
  parentRefs: [{ name: eg-gw }]
  hostnames: ["route.handson.test"]
  rules:
    - matches: [{ path: { type: PathPrefix, value: /a } }]
      filters:
        - type: URLRewrite
          urlRewrite: { path: { type: ReplacePrefixMatch, replacePrefixMatch: / } }
      backendRefs: [{ name: svc-a, port: 80 }]
    - matches: [{ path: { type: PathPrefix, value: /b } }]
      filters:
        - type: URLRewrite
          urlRewrite: { path: { type: ReplacePrefixMatch, replacePrefixMatch: / } }
      backendRefs: [{ name: svc-b, port: 80 }]
```

`svc-a` and `svc-b` are nginx serving `backend-a` and `backend-b` from a ConfigMap, so the response
body names which backend answered. A single backend would only have proved connectivity.

```bash
curl -s -H 'Host: route.handson.test' http://<NODE_IP>:30910/a   # backend-a
curl -s -H 'Host: route.handson.test' http://<NODE_IP>:30910/b   # backend-b
curl -s -o /dev/null -w '%{http_code}' -H 'Host: route.handson.test' http://<NODE_IP>:30910/c   # 404
curl -s -o /dev/null -w '%{http_code}' -H 'Host: wrong.example'      http://<NODE_IP>:30910/a   # 404
```

> **`PathPrefix` does not strip the prefix.** Without the `URLRewrite` filter, `/a` arrives at nginx
> as `/a`, which does not exist, and you get a 404 — from nginx, with an HTML body. A 404 for an
> unmatched route comes from Envoy, with an **empty** body. Same status code, opposite meanings:
> "reached the backend, wrong path" versus "no route matched". Check the body, not the code.

### The NodePort check that passes on every node and means nothing

`externalTrafficPolicy` on that Service is `Local`, and the single envoy pod sits on `node3`.
Curling `/a` from every node to every node:

```
from \ to       node1   node2   node3
node1            200     000     200
node2            000     200     200
node3            000     000     200
```

Only **node3** serves remote traffic — the whole `node3` column. But the diagonal is `200` too: a
node curling **its own** NodePort succeeds even with no local endpoint, because locally-originated
traffic does not take the path `Local` filters. So `curl localhost:30910` passes on all three nodes
and tells you nothing about whether a client outside the cluster can reach any of them. Test from
somewhere else, or put the check in a pod and pin it to a different node.

This is the measurement [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] left open,
since kind has no real `LoadBalancer` and no second node to fail over to. It is only half closed
here: the `Local` reachability pattern is now measured on three real nodes, but the failover timing
against a `LoadBalancer` service still needs MetalLB.

## Verification checklist

Each of these fails on a cluster that is broken in the matching way.

- [x] `failed=0` on every host in the `PLAY RECAP` — **not** an empty `grep fatal:`, which a healthy run fails
- [x] `kubectl get nodes` shows all three `Ready` **and** the expected `v1.37.3` — the `STATUS` column, not mere presence
- [x] every pod's container readiness is `true`, not its phase: `kubectl get pods -A -o custom-columns='N:.metadata.name,READY:.status.containerStatuses[*].ready'` — 21/21 here
- [x] `node1` carries `node-role.kubernetes.io/control-plane:NoSchedule`, so you know you have two schedulable nodes, not three
- [x] `dpkg -l conntrack` is `ii`, and `cgroupDriver: systemd` appears in **both** `/var/lib/kubelet/config.yaml` and `/etc/containerd/config.toml` — one alone passes on a mismatch
- [x] `etcdutl snapshot status <snap> -w table` reads back a snapshot you just took, with a non-zero key count (635 here). `etcdctl snapshot save` succeeding is not evidence the file is restorable
- [x] cross-node pod-to-pod by **pod IP**, from a pod, not from a node
- [x] `Gateway` shows `PROGRAMMED=True` **and** an address. `Unknown` is the no-controller state and is not `False`
- [x] `/a` returns `backend-a` and `/b` returns `backend-b` — two different bodies, or the route was never exercised
- [x] an unmatched path returns 404 **with an empty body**; an HTML 404 means you reached a backend
- [x] the node-to-node NodePort matrix, if you depend on more than one node answering

## Rollback

```bash
ansible-playbook -i inventory/lab/hosts.yaml --become reset.yml -e reset_confirmation=yes
```

**8 minutes 51 seconds.** What it does and does not do, measured by planting markers first:

| | after reset |
|---|---|
| `/etc/kubernetes`, `/var/lib/etcd`, `vxlan.calico` | gone |
| kubelet, etcd, containerd services | `inactive` |
| `/usr/local/bin` | 20 binaries → **0**, `helm` among them |
| an unrelated `iptables` rule on port 9999 | **gone** — INPUT went 9 rules → 1, policy `ACCEPT` |
| an unrelated `/etc/myapp.conf` | present |
| the `conntrack` package it installed | **still installed** |

**`reset.yml` flushes iptables and sets the default policies to `ACCEPT`.** It wiped a rule that had
nothing to do with Kubernetes. On a node where `ufw` protects something else, reset opens it — take
the rules off the node before you run it, or put them back after. Teardown of the harness itself:

```bash
terraform destroy -auto-approve -var "my_ip=$(curl -s https://checkip.amazonaws.com)"
```

53 seconds, 7 resources. Then verify, because `destroy` reporting success is not the same as nothing
billing:

```bash
aws ec2 describe-instances --filters "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'length(Reservations[].Instances[])'          # 0
aws ec2 describe-volumes --query 'length(Volumes)'      # 0 — orphaned volumes bill in silence
aws ec2 describe-security-groups --filters "Name=group-name,Values=ksp" --query 'SecurityGroups[].GroupId'
aws ec2 describe-key-pairs --key-names ksp              # InvalidKeyPair.NotFound
```

All six came back empty. Billed window 15:28→17:06 UTC, **1.64 h, ~$0.22**.

## Where this bit us

Six failures on the 2026-11-28 run, in the order they happened.

**A WiFi change hung the playbook instead of failing it.** The second `cluster.yml` run stopped
advancing at task 97 and sat there. The cluster was fine — all three nodes `Ready`, kubelet active,
`/readyz` ok — and fresh SSH worked. `netstat` had the answer:

```
10.8.0.6.63209   <NODE3>.22  ESTABLISHED   <- ansible's sockets, opened 09:33
10.8.0.14.49247  <NODE1>.22  TIME_WAIT     <- my new connections
```

The host's local address had moved from `10.8.0.6` to `10.8.0.14`. Ansible's `ControlPersist`
sockets were bound to an address that no longer existed, and kubespray's `ansible.cfg` ships
`ConnectionAttempts=100`, so it retried instead of erroring. The public IP never changed, so the
security group was never involved. **A 27-minute play over a laptop link needs
`-o ServerAliveInterval=15 -o ServerAliveCountMax=4` in `ssh_args`**, which makes a dropped link
fail in a minute instead of hanging forever. The run was discarded and redone; its timings are not
in §6.

**I measured an exit code through a pipe and nearly published the wrong one.**
`etcdctl snapshot restore ... | head -5; echo $?` reported `0`, which would have made a dangerous
claim. `$?` was `head`'s. Measured without the pipe, etcd 3.7.4 is worse than the pipe suggested:

| command | rc | what happens |
|---|---|---|
| `etcdctl snapshot restore <f> --data-dir <d>` | 1 | `Error: unknown flag: --data-dir` |
| `etcdctl snapshot restore <f>` | **0** | prints help, **restores nothing** |
| `etcdutl snapshot restore <f> --data-dir <d>` | 0 | actually restores |

`etcdctl snapshot` has only `save` in 3.7.4. `restore` is not a known subcommand, so cobra treats it
and the filename as arguments, prints group help, and exits **0**. A restore script written without
`--data-dir` succeeds silently and restores nothing. kubespray ships both binaries and an
`etcdctl.sh` wrapper that supplies the cert paths; there is no `etcdutl.sh`.

**I claimed Calico's VXLAN was blocked when it was not.** Covered in §7 — the `filter INPUT` rule
was demoted by felix and the test passed for the wrong reason. The first write-up of this document
would have said "add 4789/udp to your port table"; the correct statement is that the host's filter
table is no longer where that decision is made.

**I expected Helm to clobber kubespray's Gateway API CRDs and it did not.** I was ready to write a
warning about two systems fighting over the same CRDs. `bundle-version` was `v1.6.3` before and
after the chart install. Helm does not touch existing CRDs. The warning would have been fiction.

**Three `000` results from nested shell quoting, read as application failures.** `curl` inside
`ssh "$(...)"` inside a loop produced `000` and `/tmp/b: No such file or directory` — the quoting
collapsed and curl never ran. Twice more, `kubectl run --overrides='{...}'` through an `ssh` string
gave `error: Invalid JSON Patch`. Every one of these was fixed by writing a script to a file and
`scp`-ing it. Stop composing nested quotes over SSH; the failure looks like the thing you are
testing is broken.

**`$SSH` as a variable holding a command did not word-split.** zsh does not split unquoted
expansions, so `$SSH ubuntu@host 'cmd'` became a single command name:
`no such file or directory: ssh -i ... -o StrictHostKeyChecking=no`. This is the third time this
exact bite is in this repository ([[cka-practice-cluster-and-checks-that-lie]] has two). A shell
function is the fix and the only form that survives both shells. Separately, `timeout` does not
exist on macOS — use `ssh -o ConnectTimeout`.

---

## Follow-ups

- [ ] Re-run §7's port test with the security group narrowed to the kubeadm page's port list, to see which kubespray component fails first 📅 2026-12-12
- [ ] Verify the etcd restore path end to end on this cluster — snapshot, stop etcd, `etcdutl` restore, start, confirm a key written before the snapshot is back 📅 2026-12-05
- [ ] Build the same cluster with nodes in two subnets, where `vxlanMode: Always` and `CrossSubnet` actually diverge 📅 2026-12-19
- [ ] Give the gateway a real LoadBalancer via `metallb_enabled` and re-run the node-to-node matrix, which should go all-200 📅 2026-12-12

## Related

[[onprem-3node-kubeadm-ubuntu]] — the same cluster by hand. Read its Ports table against §7 before
trusting either list; they describe different CNI modes and only one of them is what kubespray gives
you.
[[cka-practice-cluster-and-checks-that-lie]] — the etcd snapshot and restore drills. Its
`etcdctl`/`etcdutl` split is the same boundary this document hit from the other side, and its
kubeadm-based procedures assume etcd is a static pod, which here it is not.
[[metallb-l2-onprem]] — what §8's `AddressNotAssigned` is actually asking for.
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] — the same Envoy Gateway 1.10.0 on
kind, with the chart installing the Gateway API CRDs itself. Read against §8: here kubespray
installed them first and Helm left them alone, so the version you end up on depends on which went
first.
[[the-layer-under-the-three-node-lab]] — why these three nodes are EC2 rather than hardware, and
what that leaves unproven.

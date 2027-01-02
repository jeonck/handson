---
title: On-prem Kubernetes with kubespray, and an Envoy Gateway route that proves itself
date: 2026-11-28
domain: install
tags: [on-prem, cluster-bootstrap, gateway-api]
stack: [ubuntu, kubernetes, kubespray, ansible, calico, containerd, etcd, envoy-gateway, gateway-api, helm]
summary: Build a three-node cluster with one kubespray playbook, add Gateway API and Envoy Gateway, and prove an HTTPRoute sends /a and /b to different backends. Part 1 is the clean run-through; the lessons — a re-run that is not a no-op, a VXLAN block that does nothing, checks that pass on a cluster that serves nothing — are collected separately at the end.
source: handson
env: Ubuntu 24.04.5 LTS · kubespray master 0ed08f8a (2026-11-26) · Kubernetes 1.37.3 · containerd 2.3.7 · etcd 3.7.4 · Calico vxlan · Gateway API 1.6.3 · Envoy Gateway 1.10.0 — run on 3× AWS EC2 t3.medium, not on bare metal
verified: 2026-11-28
verifiability: partial
verifiability-note: Ran on EC2 in one VPC subnet. Bare-metal NIC behaviour, a host firewall that is actually enforced, and multi-subnet VXLAN stay unproven.
duration: 90–120 min
risk: medium
---

> **Verified 2026-11-28 on three EC2 instances, not on bare metal.** Every command in Part 1 ran on
> 3× `t3.medium` (2 vCPU / 4 GB / 30 GB gp3, Ubuntu 24.04.5) in one VPC subnet, with a security group
> that allowed everything inside the group and SSH only from one address. The whole run — build,
> re-runs, the gateway work, a reset, and teardown — billed **1.64 hours for $0.22**.
>
> **How this page is laid out.** Part 1 is the procedure as it runs when nothing goes wrong, in the
> order to type it. Everything learned by getting something wrong first is in
> [Where this bit us](#where-this-bit-us-lessons-from-the-run), each with what was run, what happened,
> and what Part 1 now does about it. Read Part 1 to build; read the lessons before you change it.

See [[ingress-nginx-to-gateway-api-migration]] — the consolidated migration runbook this document's
`URLRewrite`, CRD-ownership, and same-node-NodePort false-pass lessons (§6–8, lesson C) feed into,
synthesized but not yet run.

See also [[etcd-snapshot-backup-restore]] — the consolidated etcd backup/restore runbook built from
this document's section 5 and lesson D (the `etcdctl`/`etcdutl` restore-verb trap) alongside
[[cka-practice-cluster-and-checks-that-lie]]'s static-pod drill. The systemd-service restore step
there is flagged unverified — this document's own restore follow-up below is exactly that gap.

[[onprem-3node-kubeadm-ubuntu]] builds this same cluster by hand. This builds it with one
`ansible-playbook`, then puts Envoy Gateway in front of two backends.

## Topology

| Host | Groups | Role |
|---|---|---|
| `node1` | `kube_control_plane`, `etcd` | control plane, tainted `NoSchedule` |
| `node2` | `kube_node` | worker |
| `node3` | `kube_node` | worker |

One control plane means **two schedulable nodes** — anything whose HA values assume three needs
adjusting.

---

## Part 1 — The build

### 1. The harness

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

The security group opens 22 and 6443 to `<YOUR_IP>/32` and **everything inside the group to
itself**. On real hardware, the inside rule has to include **4789/udp** for Calico's VXLAN, enforced
at the network boundary — see [lesson B](#b-network-the-port-that-moved).

```bash
terraform apply -auto-approve -var "my_ip=$(curl -s https://checkip.amazonaws.com)"
```

If your workstation's public address changes mid-run, re-run that exact line.

### 2. The Ansible environment

Use kubespray's pinned Ansible in a venv, not a system package:

```bash
git clone --depth 1 https://github.com/kubernetes-sigs/kubespray.git
cd kubespray && git log -1 --format='%H %ad' --date=short   # 0ed08f8a 2026-11-26
cat requirements.txt                                        # ansible==14.6.0
```

```bash
uv venv --python 3.12 venv && . venv/bin/activate
uv pip install -r kubespray/requirements.txt
ansible --version | head -1    # ansible [core 2.21.6]
```

Make a dropped SSH link fail instead of hang. Prepend keepalives to the `ssh_args` line in
kubespray's `ansible.cfg`, so it starts:

```ini title="kubespray/ansible.cfg"
ssh_args = -o ServerAliveInterval=15 -o ServerAliveCountMax=4 …
```

Leave the rest of that line as shipped. Without this, a 27-minute play over a laptop link that
changes networks hangs forever — [lesson D](#d-operator-side-traps-our-own-mistakes).

The Kubernetes version kubespray installs is **computed** (the newest it knows; 1.37.3 here) and
cannot be read before the play runs. Pin `kube_version` in `group_vars` if you need to know it in
advance — [lesson A](#a-kubespray-behaves-differently-than-you-expect).

### 3. Inventory

```bash
cp -r inventory/sample inventory/lab
```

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
ansible -i inventory/lab/hosts.yaml all -m ping
```

### 4. Build

```bash
time ansible-playbook -i inventory/lab/hosts.yaml --become cluster.yml
```

**27 minutes**, 536 tasks. The pass condition is `failed=0` on every host:

```text
node1 : ok=555  changed=127  unreachable=0  failed=0  skipped=711  ignored=4
node2 : ok=396  changed=85   unreachable=0  failed=0  skipped=375  ignored=0
node3 : ok=396  changed=85   unreachable=0  failed=0  skipped=374  ignored=0
```

> **`fatal:` lines in the log are expected.** The first arrives early — `TASK [etcd : Get
> currently-deployed etcd version]`, `fatal: … rc: 2 … ...ignoring` — because etcd is asked its
> version before it exists. They are counted in `ignored=4`. Do not grep for `fatal:`; read the recap.

### 5. Verify the cluster

Everything from here runs on `node1`, as root, against kubespray's admin kubeconfig:

```bash
K="sudo kubectl --kubeconfig /etc/kubernetes/admin.conf"
$K get nodes -o wide
$K get pods -A -o custom-columns='N:.metadata.name,READY:.status.containerStatuses[*].ready'
```

Three nodes `Ready` at `v1.37.3`; every pod's readiness `true` (21 here). Then the properties
kubespray is supposed to have set:

```bash
dpkg -l conntrack | tail -1                                   # ii  1:1.4.8-1ubuntu1
sudo grep cgroupDriver /var/lib/kubelet/config.yaml           # cgroupDriver: systemd
sudo grep SystemdCgroup /etc/containerd/config.toml           # SystemdCgroup = true
```

etcd runs as a systemd service here, not a static pod. Take a snapshot and read it back:

```bash
sudo /usr/local/bin/etcdctl.sh snapshot save /tmp/snap.db
sudo /usr/local/bin/etcdutl snapshot status /tmp/snap.db -w table   # non-zero key count (635)
```

Cross-node pod networking, tested pod-to-pod by **pod IP**, not from a node:

```yaml title="podnet-test.yaml"
apiVersion: v1
kind: Pod
metadata: { name: tgt, labels: { app: tgt } }
spec:
  nodeName: node3
  containers:
    - name: nginx
      image: nginx:1.27-alpine
---
apiVersion: v1
kind: Pod
metadata: { name: prober }
spec:
  nodeName: node2
  containers:
    - name: c
      image: curlimages/curl:8.10.1
      command: ["sleep", "3600"]
```

```bash
$K apply -f podnet-test.yaml
$K exec prober -- curl -s -o /dev/null -w '%{http_code}' http://<POD_IP_OF_TGT>   # 200
```

### 6. Gateway API CRDs and Helm, from kubespray

In `inventory/lab/group_vars/k8s_cluster/addons.yml` set:

```yaml title="inventory/lab/group_vars/k8s_cluster/addons.yml"
gateway_api_enabled: true
helm_enabled: true
```

Apply only those two, not the whole playbook — **69 seconds**, 43 tasks:

```bash
ansible-playbook -i inventory/lab/hosts.yaml --become cluster.yml --tags gateway_api,helm
```

```bash
$K get crd | grep gateway.networking.k8s.io    # 10 CRDs, bundle-version v1.6.3, channel standard
```

These are CRDs only. Nothing acts on a `Gateway` until step 7 installs a controller.

### 7. Envoy Gateway

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm --version 1.10.0 \
  -n envoy-gateway-system --create-namespace --wait --timeout 6m
```

The chart ships no `GatewayClass`, and an on-prem cluster with no load balancer cannot give the
gateway's `type: LoadBalancer` Service an address. Create the class, then point it at an `EnvoyProxy`
config that uses NodePort:

```yaml title="gatewayclass.yaml"
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata: { name: eg }
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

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
$K apply -f gatewayclass.yaml
$K apply -f envoyproxy-nodeport.yaml
$K patch gatewayclass eg --type=merge -p '{"spec":{"parametersRef":{"group":"gateway.envoyproxy.io","kind":"EnvoyProxy","name":"nodeport","namespace":"envoy-gateway-system"}}}'
```

With [[metallb-l2-onprem]] in place, skip the `EnvoyProxy` and keep `LoadBalancer`.

Two backends that say who they are, so the route has something to decide between:

```yaml title="backends.yaml"
apiVersion: v1
kind: ConfigMap
metadata: { name: idx-a }
data: { index.html: "backend-a\n" }
---
apiVersion: v1
kind: ConfigMap
metadata: { name: idx-b }
data: { index.html: "backend-b\n" }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: svc-a }
spec:
  replicas: 1
  selector: { matchLabels: { app: svc-a } }
  template:
    metadata: { labels: { app: svc-a } }
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports: [{ containerPort: 80 }]
          volumeMounts: [{ name: idx, mountPath: /usr/share/nginx/html }]
      volumes: [{ name: idx, configMap: { name: idx-a } }]
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: svc-b }
spec:
  replicas: 1
  selector: { matchLabels: { app: svc-b } }
  template:
    metadata: { labels: { app: svc-b } }
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports: [{ containerPort: 80 }]
          volumeMounts: [{ name: idx, mountPath: /usr/share/nginx/html }]
      volumes: [{ name: idx, configMap: { name: idx-b } }]
---
apiVersion: v1
kind: Service
metadata: { name: svc-a }
spec:
  selector: { app: svc-a }
  ports: [{ port: 80, targetPort: 80 }]
---
apiVersion: v1
kind: Service
metadata: { name: svc-b }
spec:
  selector: { app: svc-b }
  ports: [{ port: 80, targetPort: 80 }]
```

The Gateway, and a route that sends `/a` and `/b` to different backends. The `URLRewrite` filters
are required: `PathPrefix` does not strip the prefix, so without them nginx receives `/a` and
returns 404:

```yaml title="gateway.yaml"
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: eg-gw }
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes: { namespaces: { from: Same } }
```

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

```bash
$K apply -f backends.yaml -f gateway.yaml -f route.yaml
$K get gatewayclass eg
$K get gateway eg-gw
$K -n envoy-gateway-system get svc
```

`GatewayClass eg` `Accepted=True`; `Gateway eg-gw` **`Programmed=True` with an address**; the
`envoy-default-eg-gw-…` Service is `NodePort` (`30910` here — read yours from the `PORT(S)` column).

### 8. Test the route

From a machine that is not the node running the envoy pod — see
[lesson C](#c-gateway-statuses-and-checks-that-pass-on-nothing) for why that matters:

```bash
curl -s -H 'Host: route.handson.test' http://<NODE_IP>:<NODEPORT>/a                                # backend-a
curl -s -H 'Host: route.handson.test' http://<NODE_IP>:<NODEPORT>/b                                # backend-b
curl -s -o /dev/null -w '%{http_code}' -H 'Host: route.handson.test' http://<NODE_IP>:<NODEPORT>/c # 404
curl -s -o /dev/null -w '%{http_code}' -H 'Host: wrong.example' http://<NODE_IP>:<NODEPORT>/a      # 404
```

Two different bodies for `/a` and `/b` is the pass. The two 404s come from Envoy with an **empty
body**; an HTML 404 would mean a backend was reached with the wrong path.

`<NODE_IP>` must be the node that runs the envoy pod: the Service is `externalTrafficPolicy:
Local`, so only that node answers traffic from elsewhere. Find it with
`$K -n envoy-gateway-system get pods -o wide`.

## Verification checklist

Each of these fails on a cluster broken in the matching way.

- [x] `failed=0` on every host in the `PLAY RECAP` — **not** an empty `grep fatal:`, which a healthy run fails
- [x] `kubectl get nodes` shows all three `Ready` **and** the expected `v1.37.3` — the `STATUS` column, not mere presence
- [x] every pod's container readiness is `true`, not its phase — 21/21 here
- [x] `node1` carries `node-role.kubernetes.io/control-plane:NoSchedule`, so you know you have two schedulable nodes, not three
- [x] `dpkg -l conntrack` is `ii`, and the systemd cgroup driver appears in **both** the kubelet and containerd configs — one alone passes on a mismatch
- [x] `etcdutl snapshot status` reads back a snapshot you just took, with a non-zero key count (635 here). `snapshot save` succeeding is not evidence the file is restorable
- [x] cross-node pod-to-pod by **pod IP**, from a pod, not from a node
- [x] `Gateway` shows `PROGRAMMED=True` **and** an address. `Unknown` is the no-controller state and is not `False`
- [x] `/a` returns `backend-a` and `/b` returns `backend-b` — two different bodies, or the route was never exercised
- [x] an unmatched path returns 404 **with an empty body**; an HTML 404 means you reached a backend
- [x] the NodePort answers from a node **other** than the one curling it — a node curling its own NodePort passes regardless

## Rollback

```bash
ansible-playbook -i inventory/lab/hosts.yaml --become reset.yml -e reset_confirmation=yes
```

**8 minutes 51 seconds.** It removes `/etc/kubernetes`, `/var/lib/etcd`, the 20 binaries in
`/usr/local/bin`, and stops kubelet, etcd and containerd.

> **`reset.yml` flushes iptables and sets every policy to `ACCEPT`** — including rules that have
> nothing to do with Kubernetes. On a node where `ufw` or hand-written rules protect something else,
> save them before running it. Details in [lesson A](#a-kubespray-behaves-differently-than-you-expect).

Abort and roll back if the `PLAY RECAP` shows `failed` above 0 on any host, or if any node is not
`Ready` ten minutes after the play ends.

Teardown of the harness, then check nothing is still billing — `destroy` reporting success is not
the same thing:

```bash
terraform destroy -auto-approve -var "my_ip=$(curl -s https://checkip.amazonaws.com)"
```

```bash
aws ec2 describe-instances --filters "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'length(Reservations[].Instances[])'          # 0
aws ec2 describe-volumes --query 'length(Volumes)'      # 0 — orphaned volumes bill in silence
aws ec2 describe-security-groups --filters "Name=group-name,Values=ksp" --query 'SecurityGroups[].GroupId'
aws ec2 describe-key-pairs --key-names ksp              # InvalidKeyPair.NotFound
```

---

## Where this bit us — lessons from the run

Everything below happened while running Part 1 on 2026-11-28. Each entry says what was run, what
came back, and what Part 1 now does because of it. Nothing here is hypothetical.

### A. kubespray behaves differently than you expect

**The version is computed, not written down.** Grepping the checkout for the Kubernetes version
finds this:

```yaml
kube_version: "{{ (kubelet_checksums['amd64'] | dict2items)[0].key }}"
```

— the first key of a checksum dict, "the newest version this commit knows". `containerd_version`,
`calico_version` and `gateway_api_version` work the same way, and because the defaults live in the
`kubespray_defaults` role, an ad-hoc lookup fails:

```bash
ansible -i inventory/lab/hosts.yaml node1 -m debug -a 'msg={{ kube_version }}'
# FAILED! => "Error while resolving value for 'msg': 'kube_version' is undefined"
```

→ Part 1 §2: pin `kube_version` if you need to know before you start.

**A second `cluster.yml` run is not a no-op.** Re-running is how people drift-check, so it was
measured:

| | first run | second run |
|---|---|---|
| wall time | 27m 00s | **19m 42s** |
| `changed` (node1/2/3) | 127 / 85 / 85 | **20 / 8 / 8** |

36 tasks report `changed` on an unchanged cluster, so `changed=0` never happens and the playbook
cannot tell you whether anything drifted:

```text
12  kubernetes/dns_config : Write Kubespray DNS settings to systemd-resolved
10  kubernetes-apps/ansible : Kubernetes Apps | CoreDNS
 6  kubernetes/control-plane : Backup old certs and keys
 4  kubernetes/control-plane : Backup old confs
 3  kubernetes/preinstall : Disable swap
```

The backups overwrite `<file>.old` in place — one generation, not a pile. `Disable swap` reports
`changed` on a host with no swap at all. The cluster survived both re-runs intact (three nodes
`Ready`, 21 pods `1/1`, a pre-existing deployment still `3/3`). → Part 1 §6 uses a **tagged run**
for changes: 69 seconds instead of 20 minutes.

**What kubespray replaces from the kubeadm build**, against the traps [[onprem-3node-kubeadm-ubuntu]]
actually hit:

| kubeadm trap | kubespray default | checked by |
|---|---|---|
| `conntrack` missing, fatal preflight | installed for `k8s_cluster` members | `dpkg -l conntrack` → `ii 1:1.4.8-1ubuntu1` |
| BIRD needs 179/tcp, every `calico-node` 0/1 | `calico_network_backend: vxlan` — no BGP | no `bird` process; probe is `-felix-ready`; nothing on 179 |
| confd needs 5473/tcp to Typha | not in this path at all | — |
| cgroupfs vs systemd mismatch | `containerd_use_systemd_cgroup: true` | `SystemdCgroup = true` **and** `cgroupDriver: systemd` |
| `scp admin.conf` denied, `0600 root:root` | **unchanged** — `kubeconfig_localhost` defaults false | Part 1 §5 uses `sudo kubectl --kubeconfig` on the node |

The substitutions have their own costs:

- **etcd is a host systemd service, not a static pod.** `kubectl get pods -n kube-system` never
  shows it, and every etcd procedure written for kubeadm needs re-reading.
- **`kube_proxy_mode: ipvs`**, not iptables — `ipvsadm -L -n` has the real table.
- Components kubeadm never installs: `nginx-proxy` on each worker, `nodelocaldns` everywhere, and
  `dns-autoscaler`. Pods resolve via **169.254.25.10**, one hop more than the CoreDNS address.
- **All 18 addon toggles default to `false`.** You get switches, not more software.

**`reset.yml` wiped a firewall rule it did not create.** Markers were planted before reset, then
checked:

| | after reset |
|---|---|
| `/etc/kubernetes`, `/var/lib/etcd`, `vxlan.calico` | gone |
| `/usr/local/bin` | 20 binaries → **0**, `helm` among them |
| an unrelated `iptables` rule on port 9999 | **gone** — INPUT went 9 rules → 1, policy `ACCEPT` |
| an unrelated `/etc/myapp.conf` | present |
| the `conntrack` package it installed | still installed |

→ the warning in Part 1's Rollback.

### B. Network: the port that moved

kubespray's Calico uses VXLAN, so 179/tcp is irrelevant and **4789/udp** carries every cross-node
pod packet. Proving that took three attempts, using Part 1 §5's pod-IP test as the probe.

**Attempt 1 — block it in `filter`:** `iptables -I INPUT 1 -p udp --dport 4789 -j DROP`. Still
`200`. The chain explained why:

```text
num   pkts bytes target
1      309 36684 cali-INPUT    <- felix put itself back on top
2        6  1340 DROP  udp dpt:4789   <- the rule, demoted, 6 stray packets
```

Felix re-inserts `cali-INPUT` at position 1 and accepts tunnel traffic itself. Reading this as "the
port is not needed" would have been wrong — the test passed for the wrong reason.

**Attempt 2 — the raw table, which runs before `filter`:**
`iptables -t raw -I PREROUTING 1 -p udp --dport 4789 -j DROP`. `200` → **`000`**, 70 packets
dropped, `200` again on removal. 4789/udp is load-bearing.

→ Part 1 §1: the port must be open **at the network boundary** (security group, switch ACL,
physical firewall). The host's `iptables` is not where that decision lives once Calico owns its
chains.

### C. Gateway: statuses and checks that pass on nothing

**CRDs without a controller accept anything.** After §6, before §7, a `GatewayClass` naming a
controller that does not exist:

```text
GatewayClass nobody : Accepted=Unknown  Pending  "Waiting for controller"
Gateway orphan-gw   : Accepted=Unknown, Programmed=Unknown  "Waiting for controller"
lastTransitionTime  : 1970-01-01T00:00:00Z
```

`Unknown`, not `False`, with an epoch-zero timestamp because no controller ever wrote one.
`kubectl get gateway | grep -v False` passes on a gateway that serves nothing. → the checklist asks
for `PROGRAMMED=True` and an address.

**Helm did not overwrite kubespray's CRDs.** Envoy Gateway's chart ships Gateway API CRDs too, and a
clash was expected. `bundle-version` read `v1.6.3` before and after the install — Helm leaves
existing CRDs alone, so Envoy Gateway 1.10.0 runs against kubespray's 1.6.3. Which version you end up
on depends on which installed first.

**The route was healthy and nothing was reachable.** Before the `EnvoyProxy` patch:

```text
Gateway eg-gw                 Programmed=False  AddressNotAssigned
envoy-default-eg-gw-63522087  LoadBalancer  EXTERNAL-IP=<none>
HTTPRoute split               Accepted=True  ResolvedRefs=True
```

The `HTTPRoute` conditions say the route is wired to its parent; `Programmed` on the `Gateway` says
whether an address exists — see [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]]. Both
are needed. → Part 1 §7 adds the NodePort `EnvoyProxy`.

**`PathPrefix` did not strip the prefix.** The first route had no `URLRewrite`. `/a` reached nginx as
`/a` and came back 404 — from nginx, with an HTML body. An unmatched route's 404 comes from Envoy
with an empty body. Same code, opposite meanings. → Part 1 §7's route has the filters, and §8 checks
the body.

**A NodePort check that passes everywhere and means nothing.** With one envoy pod on `node3` and
`externalTrafficPolicy: Local`, curling `/a` from every node to every node:

```text
from \ to       node1   node2   node3
node1            200     000     200
node2            000     200     200
node3            000     000     200
```

Only node3 serves remote traffic (its column), but the diagonal is `200` too: a node curling its
**own** NodePort succeeds with no local endpoint, because locally-originated traffic skips what
`Local` filters. `curl localhost:<NODEPORT>` passes on all three nodes. → Part 1 §8 curls from
elsewhere, at the envoy pod's node.

### D. Operator-side traps (our own mistakes)

**A WiFi change hung the playbook instead of failing it.** The second `cluster.yml` run stopped at
task 97 and sat there, while the cluster was healthy and fresh SSH worked. `netstat` showed why:

```text
10.8.0.6.63209   <NODE3>.22  ESTABLISHED   <- ansible's sockets, opened before the change
10.8.0.14.49247  <NODE1>.22  TIME_WAIT     <- new connections
```

The workstation's local address had moved; ansible's `ControlPersist` sockets were bound to the old
one, and kubespray's `ansible.cfg` ships `ConnectionAttempts=100`, so it retried instead of erroring.
That run was discarded and its timings are not used anywhere above. → Part 1 §2's `ServerAlive`
options, which were in place for the run that succeeded.

**An exit code read through a pipe nearly published a dangerous claim.**
`etcdctl snapshot restore ... | head -5; echo $?` reported `0` — `head`'s status. Measured properly,
etcd 3.7.4:

| command | rc | what happens |
|---|---|---|
| `etcdctl snapshot restore <f> --data-dir <d>` | 1 | `Error: unknown flag: --data-dir` |
| `etcdctl snapshot restore <f>` | **0** | prints help, **restores nothing** |
| `etcdutl snapshot restore <f> --data-dir <d>` | 0 | actually restores |

`etcdctl snapshot` has only `save` in 3.7.4, so a restore script without `--data-dir` "succeeds" and
restores nothing. kubespray ships `etcdctl.sh` with cert paths and no `etcdutl.sh`. → Part 1 §5 reads
snapshots with `etcdutl`.

**Nested quoting over SSH produced `000`s that looked like application failures.** `curl` inside
`ssh "$(...)"` inside a loop returned `000` and `/tmp/b: No such file or directory` — curl never
ran. `kubectl run --overrides='{...}'` through an `ssh` string gave `error: Invalid JSON Patch`.
Writing each script to a file and `scp`-ing it fixed every one.

**`$SSH` holding a command did not word-split in zsh.** `$SSH ubuntu@host 'cmd'` became a single
command name: `no such file or directory: ssh -i ... -o StrictHostKeyChecking=no`. The third time
this exact bite appears in the repository ([[cka-practice-cluster-and-checks-that-lie]] has two).
Use a shell function. Separately, macOS has no `timeout` — use `ssh -o ConnectTimeout`.

---

## Follow-ups

- [ ] Re-run lesson B's port test with the security group narrowed to the kubeadm page's port list, to see which kubespray component fails first 📅 2026-12-12
- [ ] Verify the etcd restore path end to end on this cluster — snapshot, stop etcd, `etcdutl` restore, start, confirm a key written before the snapshot is back 📅 2026-12-05 — drafted as [[etcd-snapshot-backup-restore]] Step 3b, explicitly marked unverified there; still not actually run
- [ ] Build the same cluster with nodes in two subnets, where `vxlanMode: Always` and `CrossSubnet` actually diverge 📅 2026-12-19
- [ ] Give the gateway a real LoadBalancer via `metallb_enabled` and re-run the node-to-node matrix, which should go all-200. Note from [[metallb-pin-loadbalancer-ip]]: on MetalLB 0.14.8 the pin annotation is `metallb.universe.tf/` 📅 2026-12-12

## Related

[[onprem-3node-kubeadm-ubuntu]] — the same cluster by hand. Its Ports table and lesson B describe
different CNI modes; only lesson B is what kubespray gives you.
[[cka-practice-cluster-and-checks-that-lie]] — the etcd snapshot and restore drills, with the same
`etcdctl`/`etcdutl` split; its kubeadm procedures assume etcd is a static pod, which here it is not.
[[metallb-l2-onprem]] — what lesson C's `AddressNotAssigned` is actually asking for.
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] — the same Envoy Gateway 1.10.0 on
kind, with the chart installing the CRDs itself.
[[the-layer-under-the-three-node-lab]] — why these three nodes are EC2 rather than hardware, and
what that leaves unproven.
[[etcd-snapshot-backup-restore]] — the consolidated etcd backup/restore runbook this document's
section 5 and lesson D feed into, alongside [[cka-practice-cluster-and-checks-that-lie]].
[[ingress-nginx-to-gateway-api-migration]] — the consolidated runbook this document's Gateway API
findings feed into, alongside [[2026-08-07-gateway-api]] and
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]].

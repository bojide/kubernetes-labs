# Assignment 05 — Babajide Ajisafe

**GitHub username:** bojide  
**Date completed:** 2026-11-11


## 1. Answers to the 10 questions

### Q1 — Control-plane components and per-node Pods

- `kube-apiserver` receives Kubernetes API requests and provides the interface that `kubectl` and other components use to read or change cluster resources.
- `etcd` stores Kubernetes API objects and cluster state.
- `kube-scheduler` chooses a suitable node for each Pod that does not yet have one assigned.
- `kube-controller-manager` runs controllers that watch cluster resources and act to bring the actual state in line with the desired state.

In my kind cluster, `kube-proxy` and `kindnet` each ran once per node. A `DaemonSet` keeps a copy of its Pod on every eligible node. The four control-plane components ran on the control-plane node, and CoreDNS ran as two replicas rather than one copy per node.

### Q2 — Static Pods and control-plane startup

The kubelet watches `/etc/kubernetes/manifests` and starts the static Pods described in that directory. I confirmed the directory by checking `staticPodPath` in the kubelet configuration. This lets the API server start from a local file before there is a working API server to accept Pod creation requests.

Deleting the static Pod's mirror object through `kubectl` removes its representation from the API, but the underlying Pod keeps running. As long as the local manifest remains in place, the kubelet recreates the mirror object.

### Q3 — etcd quorum and the stateless API server

etcd needs a majority of its members to agree on changes. A one-member cluster needs one vote, a two-member cluster needs two votes, and a three-member cluster needs two votes. That means one and two members both tolerate zero failures, while three members tolerate one. A second member alone does not improve failure tolerance.

The API server relies on etcd for durable cluster state. In my lab, I verified this by finding `/registry/pods/default/etcd-canary` in etcd. If the etcd data were lost without a backup, Kubernetes would lose the saved records for resources such as Deployments, Services, and Secrets. Containers already running on healthy nodes could keep running for a time, but Kubernetes would lack the stored state it needs to manage and recover those workloads normally.

### Q4 — Kubeconfig contexts

My `kind-k8s-lab` context points to the `kind-k8s-lab` cluster and uses the `kind-k8s-lab` user entry. A kubeconfig context can also set a default namespace. A context configured with `namespace: kube-system` makes `kubectl get pods` list system Pods when I omit `-n`. If no namespace is set in the context and I omit `-n`, the command uses `default`.

In production, I could accidentally delete a live Deployment if I thought my current context pointed to staging. For commands that make changes, I explicitly specify both `--context` and `-n` so the target cluster and namespace are visible in the command.

### Q5 — Following a kubectl apply request

I ran `kubectl apply` against the existing `flow-demo` Deployment using `--dry-run=server -v=8`. The trace showed a `GET` for the current Deployment, followed by this update request:

`PATCH /apis/apps/v1/namespaces/default/deployments/flow-demo?dryRun=All&fieldManager=kubectl-client-side-apply&fieldValidation=Strict`

The API server returned `200 OK`, and kubectl printed `deployment.apps/flow-demo configured (server dry run)`.

1. Authentication identified the caller using the credentials from my kubeconfig.
2. Authorization checked whether that caller could patch Deployments in the `default` namespace.
3. Admission processed the proposed update and checked it against applicable policies.
4. Persistence would save the updated Deployment to etcd during a normal apply. Because I used a server dry run, this request did not save the update.

When I generated `flow-demo.yaml` with `kubectl create deployment --dry-run=client -o yaml`, kubectl checked the command inputs and built the Deployment definition locally. That step could not tell me whether the API server would authorize the change or whether an admission policy would reject it. The later server dry run let the API server check the proposed update without saving it.

### Q6 — Pod replacement and reconciliation

I deleted the flow-demo Pod whose name ended in jxn5d while watching the Deployment’s Pods. The old Pod showed Terminating, and a new Pod ending in 4kln7 appeared and reached 1/1 Running. I then checked the Deployment and confirmed that it was back to 3/3 ready with three replicas available. 

This showed that the ReplicaSet created a replacement Pod to bring the workload back to its desired replica count.

The ReplicaSet controller observed that one Pod was being deleted, compared the two remaining active Pods with the desired count of three, and created one replacement Pod. The desired count changed when I scaled the Deployment to three. Deleting the Pod changed the actual state, while the desired count stayed at three.

### Q7 — What stopped when the scheduler went down?

I moved the kube-scheduler manifest out of the static Pod directory and confirmed that the scheduler Pod disappeared. When I scaled `flow-demo` from three to five replicas, the ReplicaSet controller, which runs in kube-controller-manager, still created two new Pod objects. Both stayed `Pending`, and `spec.nodeName` was empty because the scheduler was unavailable to select and bind them to a node.

The three existing Pods kept running. Those Pods already had nodes, so their containers did not need the scheduler to keep running or to serve traffic over an existing network path. I observed the Pods running; I did not test application traffic during the outage. After I restored the manifest, the scheduler assigned the waiting Pods to workers, and all five showed `1/1 Running`.

### Q8 — Kubelet, kube-proxy, and the pause container

On `k8s-lab-worker`, I confirmed that the kubelet was active as a systemd service. Running it as a host service lets it start independently of the Pods it manages. That is also why the kubelet can start static Pods on the control-plane node before the API server is available.

In iptables mode, kube-proxy sets up the rules for forwarding Service traffic to its backend Pods. The Linux kernel applies those rules as packets pass through; kube-proxy does not forward each packet itself.

I used `crictl ps` and `crictl pods` to match sandbox ID `92a29759c7894` to the NGINX container in the `flow-demo` Pod ending in `q4ggp`. I also saw `/pause` processes on the worker. The pause container holds the Pod's shared network namespace so its application containers can share the same IP and use `localhost` to talk to each other. That network namespace can stay in place when an application container restarts.

### Q9 — Why kubectl top failed while kubectl get pods worked

`kubectl get pods` worked because the main API server serves Pod objects through the core Kubernetes API. `kubectl top` failed because it asks for recent CPU and memory usage through a separate API group, `metrics.k8s.io`, which was not available in my cluster.

The API aggregation layer lets the main API server route requests for a registered extension API to another service. In my lab, the `v1beta1.metrics.k8s.io` APIService pointed to Metrics Server in `kube-system`. After installing Metrics Server and configuring it to skip kubelet certificate verification for this local lab, I verified that the APIService showed `AVAILABLE=True`. Both `kubectl top nodes` and `kubectl top pods -n kube-system` then returned CPU and memory usage.

### Q10 — Three ways to check the Deployment image

- `kubectl describe deployment drill -n default | grep 'Image:'`
- `kubectl get deployment drill -n default -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'`
- `kubectl get deployment drill -n default -o yaml | grep 'image:'`

All three returned `nginx:1.27-alpine`. I would use JSONPath in a script because it reads the image field directly from the Deployment's Pod template without depending on how `describe` or YAML displays it.

## 2. Cluster survey

### Nodes

Command: `kubectl --context=kind-k8s-lab get nodes -o wide`

```text
NAME                    STATUS   ROLES           VERSION   CONTAINER-RUNTIME
k8s-lab-control-plane   Ready    control-plane   v1.32.2   containerd://2.0.2
k8s-lab-worker          Ready    <none>          v1.32.2   containerd://2.0.2
k8s-lab-worker2         Ready    <none>          v1.32.2   containerd://2.0.2
```

### System Pods

Command: `kubectl --context=kind-k8s-lab get pods -n kube-system -o wide`

| Group | Pod | Status | Node |
|---|---|---|---|
| Control plane only | `etcd-k8s-lab-control-plane` | Running | `k8s-lab-control-plane` |
| Control plane only | `kube-apiserver-k8s-lab-control-plane` | Running | `k8s-lab-control-plane` |
| Control plane only | `kube-controller-manager-k8s-lab-control-plane` | Running | `k8s-lab-control-plane` |
| Control plane only | `kube-scheduler-k8s-lab-control-plane` | Running | `k8s-lab-control-plane` |
| One per node | `kindnet-t76kq` | Running | `k8s-lab-control-plane` |
| One per node | `kindnet-wk9x2` | Running | `k8s-lab-worker` |
| One per node | `kindnet-2clxj` | Running | `k8s-lab-worker2` |
| One per node | `kube-proxy-n6phv` | Running | `k8s-lab-control-plane` |
| One per node | `kube-proxy-h4f44` | Running | `k8s-lab-worker` |
| One per node | `kube-proxy-nmch9` | Running | `k8s-lab-worker2` |
| Other | `coredns-668d6bf9bc-29xsn` | Running | `k8s-lab-control-plane` |
| Other | `coredns-668d6bf9bc-klxgt` | Running | `k8s-lab-control-plane` |
| Other | `metrics-server-56ff78d5b7-cqjvh` | Running | `k8s-lab-worker` |

Both CoreDNS replicas happened to be on the control-plane node at the time of the survey. I classified them separately because they are replicas of a Deployment, not control-plane static Pods.

### Static Pod manifests

```text
$ docker exec k8s-lab-control-plane ls /etc/kubernetes/manifests
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
```

## 3. Evidence

### Part 2.2 — The canary Pod's etcd key

```text
$ kubectl exec -n kube-system etcd-k8s-lab-control-plane -- \
  etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/pods/default --prefix --keys-only
/registry/pods/default/etcd-canary
```

### Part 3.2 — The context supplies the namespace

```text
$ kubectl config set-context k8s-lab-system \
  --cluster=kind-k8s-lab --user=kind-k8s-lab --namespace=kube-system
Context "k8s-lab-system" modified.

$ kubectl --context=k8s-lab-system get pods
NAME                                    READY   STATUS
coredns-668d6bf9bc-29xsn                 1/1     Running
etcd-k8s-lab-control-plane               1/1     Running
kube-apiserver-k8s-lab-control-plane     1/1     Running
kube-scheduler-k8s-lab-control-plane     1/1     Running
metrics-server-56ff78d5b7-cqjvh          1/1     Running
```

This excerpt shows system Pods even though I did not pass `-n kube-system`.

### Part 4.2 — HTTP trace from kubectl apply

```bash
kubectl --context=kind-k8s-lab -n default apply \
  -f "$HOME/kubernetes-january-2026-cohort-main/flow-demo.yaml" \
  --dry-run=server -v=8 2>&1 |
  grep -E '"Request"|"Response"|dry run|error:|Error from server'
```

Relevant lines from the trace, with the host, timestamps, and headers omitted:

```text
GET /apis/apps/v1/namespaces/default/deployments/flow-demo
200 OK
PATCH /apis/apps/v1/namespaces/default/deployments/flow-demo?dryRun=All&fieldManager=kubectl-client-side-apply&fieldValidation=Strict
200 OK
deployment.apps/flow-demo configured (server dry run)
```

### Part 5.1 — Kubernetes replaced the deleted Pod

```text
$ kubectl get pods -n default -l app=flow-demo -w
NAME                         READY   STATUS
flow-demo-7b574c4775-jxn5d   1/1     Terminating
flow-demo-7b574c4775-4kln7   0/1     Pending
flow-demo-7b574c4775-4kln7   0/1     ContainerCreating
flow-demo-7b574c4775-4kln7   1/1     Running
```

### Part 5.2 — New Pods had no node while the scheduler was down

```text
$ kubectl get pods -n default -l app=flow-demo -o wide
NAME                         READY   STATUS    NODE
flow-demo-7b574c4775-f8shs   0/1     Pending   <none>
flow-demo-7b574c4775-q4ggp   0/1     Pending   <none>

$ kubectl get pod flow-demo-7b574c4775-f8shs -n default \
  -o jsonpath='nodeName=[{.spec.nodeName}]{"\n"}phase={.status.phase}{"\n"}'
nodeName=[]
phase=Pending
```

### Part 5.3 — The same Pods ran after the scheduler returned

```text
$ kubectl get pods -n default -l app=flow-demo -o wide
NAME                         READY   STATUS    NODE
flow-demo-7b574c4775-f8shs   1/1     Running   k8s-lab-worker2
flow-demo-7b574c4775-q4ggp   1/1     Running   k8s-lab-worker
```

### Part 7.3 — JSONPath and field selectors

**(a) List Pods by namespace, name, and node.** Selected rows:

```text
$ kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'
default             drill-7c7848ffb4-8t657                       k8s-lab-worker2
default             drill-7c7848ffb4-wc9wp                       k8s-lab-worker
kube-system         etcd-k8s-lab-control-plane                   k8s-lab-control-plane
local-path-storage  local-path-provisioner-7dc846544d-47wq6      k8s-lab-control-plane
```

**(b) List unique images in `kube-system`.** This was captured before I installed Metrics Server:

```text
$ kubectl get pods -n kube-system -o jsonpath='{.items[*].spec.containers[*].image}' | tr ' ' '\n' | sort -u
docker.io/kindest/kindnetd:v20250214-acbabc1a
registry.k8s.io/coredns/coredns:v1.11.3
registry.k8s.io/etcd:3.5.16-0
registry.k8s.io/kube-apiserver:v1.32.2
registry.k8s.io/kube-controller-manager:v1.32.2
registry.k8s.io/kube-proxy:v1.32.2
registry.k8s.io/kube-scheduler:v1.32.2
```

**(c) Find Pods whose phase is not `Running`.** No Pods matched at the time of the check:

```text
$ kubectl get pods -A --field-selector 'status.phase!=Running'
No resources found
```

**(d) Show allocatable memory per node:**

```text
$ kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.allocatable.memory}{"\n"}{end}'
k8s-lab-control-plane   8025148Ki
k8s-lab-worker          8025148Ki
k8s-lab-worker2         8025148Ki
```

### Part 7.4 — Node metrics worked after installing Metrics Server

```text
$ kubectl --context=kind-k8s-lab top nodes
NAME                    CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
k8s-lab-control-plane   173m         1%       690Mi           8%
k8s-lab-worker          43m          0%       287Mi           3%
k8s-lab-worker2         38m          0%       234Mi           2%
```

## 4. One trade-off I had to make

I used a server dry run to capture the `kubectl apply` trace without changing the live `flow-demo` Deployment. This let me see the API request and confirm that the server accepted the proposed update. A normal apply would have let me verify the persisted result afterward, but it could also have changed the workload I was using for the other exercises.

## 5. One thing I'm still unsure about

If new Pods remain `Pending` in a production cluster, what is the quickest way to distinguish an unavailable scheduler from a healthy scheduler that cannot find an eligible node?

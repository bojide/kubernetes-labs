# Lab 21 — Kubernetes RBAC and Resource Quotas

I ran this lab on my K3s home cluster to practice controlling what a workload can do through the Kubernetes API and setting resource quotas for a namespace.

## 1. Configure RBAC

I created the `rbac-lab` namespace and a ServiceAccount named `dev-user`. I used the `pod-reader` Role to define read permissions for Pods, Pod logs, and Services. The `dev-user-pod-reader` RoleBinding granted those permissions to `dev-user` in `rbac-lab`.

![The pod-reader Role and its permissions](screenshots-lab21/01-pod-reader-role.jpg)

I checked whether `dev-user` could list Pods before and after reapplying the RoleBinding. Both checks returned `yes`, and `kubectl apply` reported `unchanged`. The binding was already in place when I ran the first check.

![Permission checks before and after reapplying the existing RoleBinding](screenshots-lab21/02-rolebinding-before-and-after.jpg)

## 2. Test the ServiceAccount from inside a Pod

I deployed `rbac-test-pod` with `serviceAccountName: dev-user`. The Pod initially showed `ImagePullBackOff`. I checked its events and found that the registry could not find `bitnami/kubectl:1.29`. I changed the image to `docker.io/alpine/kubectl:1.35.1`, reapplied the manifest, and confirmed the Pod became Ready.

Inside the Pod, I ran `kubectl auth whoami` and confirmed that the API recognized the identity as `system:serviceaccount:rbac-lab:dev-user`. I could list Pods in `rbac-lab`. The same command returned `Forbidden` in `default`.

![ServiceAccount identity and Pod listing results in two namespaces](screenshots-lab21/03-pod-rbac-allowed-and-denied.jpg)

I also used a server-side dry run to test whether `dev-user` could create a Deployment in `rbac-lab`. Kubernetes denied the request. Back in my admin terminal, I checked the same ServiceAccount with `kubectl auth can-i` and `--as`. The results were `yes` for listing Pods and `no` for creating Deployments.

![Authorization checks for listing Pods and creating Deployments](screenshots-lab21/04-rbac-read-vs-write.jpg)

## 3. Test the ResourceQuota

I applied `rbac-lab-quota` with a limit of five Pods and quotas for CPU and memory requests and limits. I created five BusyBox Pods and submitted a server-side dry run for a sixth. Kubernetes rejected the request:

```text
exceeded quota: rbac-lab-quota, requested: pods=1, used: pods=5, limited: pods=5
```

I deleted `quota-test-5` and confirmed the quota showed four of five Pod slots in use. With one slot available, I submitted a dry-run request for a Pod without CPU or memory settings. Kubernetes rejected the request and identified the four missing fields: `requests.cpu`, `requests.memory`, `limits.cpu`, and `limits.memory`.

![Quota showing four of five Pod slots in use and a rejection for missing CPU and memory settings](screenshots-lab21/05-resourcequota-missing-requests-and-limits.jpg)

## Lab files

| Manifest | Purpose |
| --- | --- |
| [01-serviceaccount.yaml](01-serviceaccount.yaml) | Creates the `dev-user` ServiceAccount |
| [02-role.yaml](02-role.yaml) | Defines read permissions for Pods, Pod logs, and Services |
| [03-rolebinding.yaml](03-rolebinding.yaml) | Assigns the `pod-reader` Role to `dev-user` in `rbac-lab` |
| [04-test-pod.yaml](04-test-pod.yaml) | Runs the test Pod as `dev-user` |
| [05-resourcequota.yaml](05-resourcequota.yaml) | Defines resource quotas for `rbac-lab` |

## Conclusion

This lab helped me see where RBAC and ResourceQuota apply. RBAC controlled which API actions `dev-user` could perform and in which namespace. ResourceQuota enforced the five-Pod cap and the CPU and memory requirements for new Pods. I verified both by testing requests that Kubernetes allowed and requests it rejected.

## Cleanup

To remove the lab resources, delete the `rbac-lab` namespace and verify its removal:

```bash
kubectl delete namespace rbac-lab
kubectl get namespace rbac-lab
```

The second command returns `NotFound` once the namespace is gone.

---

# Created

## Babajide Ajisafe

Cloud | DevOps | Kubernetes

GitHub: [https://github.com/bojide](https://github.com/bojide)

LinkedIn: [https://linkedin.com/in/babajide-ajisafe](https://linkedin.com/in/babajide-ajisafe)

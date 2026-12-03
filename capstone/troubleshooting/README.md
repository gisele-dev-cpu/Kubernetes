# PLAT-121 — Kubernetes Troubleshooting

## 1. Troubleshooting Reference

| Failure | Diagnostic Command | Common Root Cause |
|---|---|---|
| ImagePullBackOff | kubectl describe pod | Invalid image, tag or registry credentials |
| CrashLoopBackOff | kubectl logs --previous | Application repeatedly terminating |
| OOMKilled | kubectl describe pod | Memory limit exceeded |
| Pending | kubectl describe pod | Insufficient resources or scheduling constraints |
| CreateContainerConfigError | kubectl describe pod | Missing Secret, ConfigMap or required key |
| Probe failure | kubectl describe pod | Incorrect health endpoint or unhealthy application |
| DNS failure | nslookup | Incorrect service name or DNS configuration |
| Service connectivity | kubectl describe svc | Selector mismatch or missing endpoints |
| NetworkPolicy | kubectl describe networkpolicy | Restricted ingress or egress |
| Missing debugging tools | kubectl debug | Minimal application image |

## 2. Troubleshooting CrashLoopBackOff

CrashLoopBackOff is a symptom, not a root cause.

The container may terminate too quickly for kubectl exec
to work. Instead, investigate logs, events and configuration.

### Potential Root Causes

| Potential Root Cause | What to Investigate |
|---|---|
| Application error | Application logs |
| Incorrect startup command | Container command and arguments |
| Missing configuration | ConfigMaps and environment variables |
| Authentication failure | Secrets and credentials |
| Database connectivity | Database availability and network access |
| Insufficient memory | Exit code, termination reason and resource limits |
| Liveness probe failure | Probe configuration and events |

### Diagnostic Commands

```bash
kubectl get pods -n <namespace>

kubectl describe pod <pod> -n <namespace>

kubectl logs <pod> -n <namespace>

kubectl logs <pod> -n <namespace> --previous

kubectl get pod <pod> -n <namespace> -o yaml

kubectl get events -n <namespace> \
  --field-selector involvedObject.name=<pod>
```

### Important Fields

- State: Current container state.
- Last State: Previous container state.
- Reason: Reason for container termination or waiting.
- Exit Code: Process termination code.
- Restart Count: Number of container restarts.
- Events: Kubernetes operational and failure messages.

## 3. Kubernetes Resource Modification Commands

| Command | Purpose |
|---|---|
| kubectl edit | Interactively modify a live resource |
| kubectl patch | Modify specific fields of a resource |
| kubectl apply | Declaratively create or update resources from configuration files |

In production, prefer declarative manifests managed
through Git, CI/CD and GitOps to maintain traceability
and prevent configuration drift.

## 4. Network and Service Troubleshooting

| Symptom | What to Investigate |
|---|---|
| Hostname not resolving | DNS and Service name |
| Service has no endpoints | Selectors, pod labels and readiness |
| Connection refused | Service endpoints, application listening port and targetPort |
| Connection timeout | NetworkPolicy, routing and firewall rules |
| HTTP 500 | Application logs |

IMPORTANT: Whenever a Kubernetes Service is unreachable,
checking its endpoints should be one of the first
troubleshooting steps.

### Diagnostic Commands

```bash
kubectl get svc -n <namespace>

kubectl describe svc <service> -n <namespace>

kubectl get pods -n <namespace> --show-labels

kubectl get endpointslices -n <namespace> \
  -l kubernetes.io/service-name=<service>

kubectl get networkpolicy -n <namespace>

kubectl exec <client-pod> -n <namespace> \
  -- nslookup <service>

kubectl exec <client-pod> -n <namespace> \
  -- cat /etc/resolv.conf

kubectl get pods -n kube-system -l k8s-app=kube-dns
```

### Key Networking Concepts

- Service: Provides a stable address for accessing an application.
- Service selector: Identifies backend pods by matching labels.
- EndpointSlice: Tracks backend IP addresses, ports and readiness.
- CoreDNS: Provides DNS resolution within the cluster.
- NetworkPolicy: Controls permitted network traffic.
- DNS resolution does not guarantee application connectivity.

Service FQDN format:

<service-name>.<namespace>.svc.cluster.local

The nameserver IP in /etc/resolv.conf identifies the DNS
server, not the destination application Service.

## 5. Memory and Scheduling Troubleshooting

| Concept | Purpose |
|---|---|
| Memory request | Used by the scheduler for resource placement |
| Memory limit | Maximum memory a container is permitted to consume |
| CPU request | Used for scheduling and CPU resource allocation |
| CPU limit | Restricts CPU consumption through throttling |

- OOMKilled commonly has exit code 137.
- Exit code 137 alone does not prove an OOM event.
- Investigate memory leaks before increasing memory limits.
- A pod object can exist before its container is created.
- The scheduler selects a suitable node.
- The kubelet starts and manages containers on the node.
- Recreating a pod with unchanged scheduling constraints
  does not resolve insufficient resource capacity.

## 6. Health Probe Troubleshooting

| Probe | Purpose | Failure Behavior |
|---|---|---|
| Liveness | Checks whether the container is healthy | Restarts the container after the failure threshold |
| Readiness | Checks whether the application can receive traffic | Removes the pod from normal Service traffic |
| Startup | Checks whether the application has completed startup | Restarts the container after the failure threshold |

A container can be Running without being Ready.

Readiness probe failure does not restart the container.

## 7. NetworkPolicy Troubleshooting

- spec.podSelector selects the pods being protected.
- ingress.from.podSelector selects authorized source pods.
- egress.to.podSelector selects permitted destination pods.
- An empty podSelector selects all pods in the namespace.
- NetworkPolicy controls access rather than routing traffic.
- NetworkPolicy enforcement requires a compatible CNI.
- Applying a NetworkPolicy does not require restarting pods.
- Always verify both permitted and denied traffic.

## 8. Ephemeral Containers

Ephemeral containers provide troubleshooting tools without
modifying the original application image.

| kubectl exec | kubectl debug |
|---|---|
| Executes commands inside an existing container | Can add an ephemeral debugging container |
| Uses existing installed tools | Can use a dedicated troubleshooting image |
| Does not create a container | Can create a debugging container |

### Example

```bash
kubectl debug -it <pod> \
  -n <namespace> \
  --image=nicolaka/netshoot \
  --target=<container> \
  --profile=general -- /bin/bash
```

### Useful Debugging Tools

| Tool | Purpose |
|---|---|
| nslookup | DNS resolution |
| curl | HTTP connectivity |
| wget | HTTP connectivity |
| tcpdump | Packet capture |
| ss | Listening ports and network connections |
| ip addr | Network interfaces and IP addresses |
| ps aux | Running processes |

- Containers within a pod share a network namespace.
- Containers in the same pod can communicate using localhost.
- Adding an ephemeral container does not restart the application.
- Ephemeral containers are not automatically restarted.
- Process visibility depends on runtime support and permissions.

## 9. Production Troubleshooting Workflow

1. Identify the affected resource and namespace.
2. Check pod status and readiness.
3. Review events and termination reasons.
4. Inspect current and previous application logs.
5. Review application configuration and dependencies.
6. Verify DNS resolution.
7. Check Service selectors and endpoints.
8. Check ports, NetworkPolicies and firewall rules.
9. Identify and remediate the root cause.
10. Verify recovery and document the incident.

## 10. Lab Verification Notes

- ImagePullBackOff remediation confirmed.
- OOMKilled remediation confirmed.
- Missing Secret remediation confirmed.
- DNS resolution and HTTP connectivity confirmed.
- Service selector mismatch identified and corrected.
- NetworkPolicy enforcement remains to be verified.
- Ephemeral container command results remain to be verified.
- EndpointSlice Unauthorized warning requires investigation
  if it recurs.


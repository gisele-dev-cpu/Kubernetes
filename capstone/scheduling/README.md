# PLAT-123 — Advanced Kubernetes Scheduling

## 1. Overview

Kubernetes scheduling is the process of determining which
eligible node should run a newly created Pod.

The kube-scheduler watches for unscheduled Pods, evaluates
available nodes, and selects a suitable node.

### Scheduling process

1. Filtering: Eliminate nodes that cannot satisfy the Pod's
   requirements.
2. Scoring: Rank the remaining eligible nodes.
3. Binding: Assign the Pod to the selected node.
4. Execution: The kubelet on that node starts the containers.

The scheduler considers:

- CPU and memory requests
- Node labels
- Node selectors
- Node affinity
- Pod affinity and anti-affinity
- Taints and tolerations
- Topology spread constraints
- Pod priority
- Storage and volume placement requirements

## 2. Scheduling mechanisms

| Mechanism | Purpose |
|---|---|
| NodeSelector | Select nodes using exact label matches |
| Node affinity | Advanced node selection |
| Pod affinity | Place related Pods together |
| Pod anti-affinity | Separate matching Pods |
| Taints | Repel Pods from nodes |
| Tolerations | Allow Pods onto tainted nodes |
| Topology spread | Balance Pods across failure domains |
| PriorityClass | Establish scheduling priority |
| Preemption | Remove lower-priority Pods when necessary |

## 3. Lab environment

- Kubernetes: Minikube
- Kubernetes version: v1.35.1
- Number of nodes: 1
- Namespace: scheduling-lab
- Application image: nginx:1.28
- Ticket: PLAT-123

The existing ShopSphere application runs in a separate
namespace and must not be disrupted.

## 4. Node labels and NodeSelector

### What is a node label?

A node label is a key-value property attached to a node.

Examples:

    workload=security
    environment=production
    disktype=ssd
    accelerator=gpu

Labels describe node characteristics or intended usage.

### What is NodeSelector?

NodeSelector is a mandatory scheduling requirement
configured in the Pod specification.

Example:

    spec:
      nodeSelector:
        workload: security

The Pod can only be scheduled on a node that has the
label workload=security.

If multiple keys are specified, all must match.

### Practical exercise

Assign a label to the Minikube node:

    kubectl label node minikube workload=general

Display the label:

    kubectl get nodes -L workload

Deploy the matching Pod:

    kubectl apply -f capstone/scheduling/node-selector.yaml

Deploy a Pod with a nonmatching selector:

    kubectl apply -f capstone/scheduling/node-selector-failure.yaml

Inspect the scheduling failure:

    kubectl describe pod node-selector-failure -n scheduling-lab

The second Pod remains Pending because no node has
the required workload=security label.

Change the existing node label:

    kubectl label node minikube workload=security --overwrite

The --overwrite flag replaces the existing label value.

It does not rename the node or modify the Pod's
nodeSelector.

### Observed results

- The first Pod was successfully scheduled.
- The second Pod initially remained Pending.
- Changing the node label allowed the second Pod to run.
- The first Pod continued running after the label changed.
- Both Pods were verified Running.

NodeSelector is evaluated during scheduling.
Changing a node label does not automatically evict
an existing Pod.

However, a replacement Pod must satisfy the current
scheduling requirements.

### Production use cases

- Schedule GPU workloads on GPU-enabled nodes.
- Schedule databases on storage-optimized nodes.
- Separate development and production node pools.
- Place security workloads on designated nodes.

## 5. Node affinity

Node affinity is a more flexible method of selecting
nodes based on node labels.

Unlike NodeSelector, it supports mandatory requirements,
preferences, and advanced matching operators.

### Required node affinity

    requiredDuringSchedulingIgnoredDuringExecution

The rule must be satisfied before the Pod is scheduled.

Example:

    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:
            - matchExpressions:
                - key: workload
                  operator: In
                  values:
                    - security
                    - general

The node must have workload=security OR workload=general.

It does not need both values.

IgnoredDuringExecution means a subsequent label change
does not automatically evict the running Pod.

### Preferred node affinity

    preferredDuringSchedulingIgnoredDuringExecution

This is a scheduling preference rather than a
mandatory requirement.

Example:

    affinity:
      nodeAffinity:
        preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
                - key: workload
                  operator: In
                  values:
                    - database

The scheduler prefers database nodes but can select
another eligible node if necessary.

The weight ranges from 1 to 100.

A weight of 100 does not make the preference mandatory.

### Matching operators

| Operator | Meaning |
|---|---|
| In | Label value matches one of the listed values |
| NotIn | Label value is not among the listed values |
| Exists | Label key exists |
| DoesNotExist | Label key does not exist |
| Gt | Integer label value is greater than specified value |
| Lt | Integer label value is less than specified value |

### Matching logic

- Multiple nodeSelectorTerms are evaluated using OR.
- Multiple matchExpressions within one term use AND.
- Multiple values under the In operator use OR.
- If nodeSelector and required node affinity are both
  configured, both must be satisfied.

### Practical exercise

    kubectl apply -f capstone/scheduling/node-affinity.yaml

    kubectl apply -f capstone/scheduling/preferred-affinity.yaml

    kubectl get pods -n scheduling-lab -o wide

### Observed results

- Required affinity Pod successfully scheduled.
- Preferred affinity Pod successfully scheduled even
  though the preferred database label was unavailable.

### Production use cases

Required affinity:

- GPU-dependent applications
- Dedicated database node pools
- Regulated workload placement
- Hardware-specific applications

Preferred affinity:

- Prefer cheaper Spot nodes with regular-node fallback.
- Prefer nodes in a particular availability zone.
- Prefer storage-optimized nodes without blocking deployment.

## 6. NodeSelector vs Node affinity

| Feature | NodeSelector | Required affinity | Preferred affinity |
|---|---|---|---|
| Mandatory | Yes | Yes | No |
| Multiple values per key | No | Yes | Yes |
| Advanced operators | No | Yes | Yes |
| Weights | No | No | Yes |
| Eviction after label change | No | No | No |

NodeSelector is suitable for simple placement requirements.

Node affinity is suitable for more advanced placement
requirements and preferences.

## 7. Taints and tolerations

### What is a taint?

A taint is a restriction configured on a node.

It repels Pods that do not have matching tolerations,
according to the taint's effect.

### What is a toleration?

A toleration is configured on a Pod.

It allows the Pod to tolerate a matching node taint.

A toleration does not guarantee that the scheduler
will select that node.

Other scheduling requirements must still be satisfied.

### Taint effects

| Effect | New Pods without toleration | Existing Pods without toleration |
|---|---|---|
| NoSchedule | Blocked | Remain running |
| PreferNoSchedule | Discouraged | Remain running |
| NoExecute | Blocked | Evicted |

NoExecute tolerations can optionally specify
tolerationSeconds to control how long a Pod can remain
on a node after the matching taint is applied.

### Apply a taint

    kubectl taint node minikube dedicated=security:NoSchedule

Components:

- dedicated: Taint key
- security: Taint value
- NoSchedule: Taint effect

### Matching toleration

    tolerations:
      - key: dedicated
        operator: Equal
        value: security
        effect: NoSchedule

The Pod can tolerate the dedicated security taint.

The Equal operator matches the specified key and value.

The Exists operator matches the specified key without
requiring a particular value.

### Practical exercise

    kubectl apply -f capstone/scheduling/no-toleration.yaml

    kubectl apply -f capstone/scheduling/toleration.yaml

    kubectl get pods -n scheduling-lab -o wide

    kubectl describe pod no-toleration-demo -n scheduling-lab

### Observed scheduling error

    0/1 nodes are available:
    1 node(s) had untolerated taint(s).

The regular Pod remained Pending.

The Pod with a matching toleration was successfully
scheduled.

### Remove the taint

    kubectl taint node minikube dedicated=security:NoSchedule-

After removing the taint, the regular Pod was scheduled.

Both Pods were subsequently verified Running.

### Production use cases

- Dedicated security monitoring node pools
- GPU node pools
- Dedicated database nodes
- Specialized compute workloads
- Reserving expensive infrastructure for eligible workloads

### Important security distinction

Node affinity attracts Pods toward matching nodes.

Taints repel Pods without matching tolerations.

Tolerations permit Pods to use tainted nodes.

For dedicated node pools, combine:

1. Node labels
2. Required node affinity
3. Node taints
4. Matching Pod tolerations
5. Admission policies restricting unauthorized usage

These scheduling mechanisms alone are not a complete
security isolation boundary.

## 8. Pod affinity

Pod affinity places Pods close to other matching Pods.

Unlike node affinity, it evaluates other Pods' labels
and their placement within topology domains.

### Example

    affinity:
      podAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: backend
            topologyKey: kubernetes.io/hostname

The Pod must be scheduled within the same hostname
topology domain as a matching backend Pod.

Without an explicit namespace configuration, this rule
normally matches Pods in the incoming Pod's namespace.

### What is topologyKey?

The topologyKey identifies a node label that defines
a placement boundary.

| Topology key | Boundary |
|---|---|
| kubernetes.io/hostname | Individual node |
| topology.kubernetes.io/zone | Availability zone |
| topology.kubernetes.io/region | Region |

Nodes must have the relevant topology labels.

### Practical exercise

Create a backend Pod:

    kubectl run affinity-backend --image=nginx:1.28 \
      --labels=app=backend -n scheduling-lab

Create the cache Pod:

    kubectl apply -f capstone/scheduling/pod-affinity.yaml

Verify:

    kubectl get pods -n scheduling-lab -o wide

### Observed results

Both the backend and cache Pods ran on Minikube.

Because the cluster has only one node, this confirms
successful scheduling but does not demonstrate selection
between multiple eligible nodes.

NGINX was used to simulate backend and cache workloads.

### Production use cases

- Place applications close to caching services.
- Reduce cross-zone communication.
- Reduce network latency between related workloads.
- Reduce cross-zone data transfer costs.

Excessive co-location can increase the impact of
a single infrastructure failure.

## 9. Pod anti-affinity

Pod anti-affinity separates Pods based on their labels
and topology domains.

It is commonly used to improve application availability.

### Example

    affinity:
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: distributed-backend
            topologyKey: kubernetes.io/hostname

Matching backend Pods cannot share the same hostname
topology domain during scheduling.

### Practical exercise

    kubectl apply -f capstone/scheduling/pod-anti-affinity.yaml

    kubectl get pods -n scheduling-lab -o wide

    kubectl get deployment anti-affinity-demo -n scheduling-lab

### Observed results

Desired replicas: 2
Running replicas: 1
Pending replicas: 1

The first replica was scheduled successfully.

The second replica remained Pending because the cluster
had no additional node satisfying the anti-affinity rule.

### Required vs preferred anti-affinity

Required:

- Matching Pods must be separated.
- Insufficient eligible nodes can leave Pods Pending.

Preferred:

- The scheduler prefers to separate matching Pods.
- Pods may share a node if necessary.

### High availability example

Without anti-affinity:

    Node 1: Backend replica 1, Backend replica 2

If Node 1 fails, both replicas become unavailable.

With anti-affinity:

    Node 1: Backend replica 1
    Node 2: Backend replica 2

If Node 1 fails, the second replica may continue
serving traffic, assuming sufficient capacity and
healthy application dependencies.

### Security distinction

Pod anti-affinity provides workload placement separation.

It does not prevent network communication between Pods.

NetworkPolicy is used to restrict Pod network traffic.

## 10. Topology spread constraints

Topology spread constraints distribute matching Pods
across topology domains to reduce placement imbalance.

They can distribute workloads across:

- Nodes
- Availability zones
- Regions
- Custom topology domains

### Anti-affinity vs topology spread

Anti-affinity focuses on separation.

Topology spread focuses on balanced distribution.

Example with six replicas and three nodes:

Required hostname anti-affinity:

    Node 1: 1 Pod
    Node 2: 1 Pod
    Node 3: 1 Pod
    Pending: 3 Pods

Topology spread:

    Node 1: 2 Pods
    Node 2: 2 Pods
    Node 3: 2 Pods
    Pending: 0 Pods

This example assumes sufficient resources and no
other scheduling restrictions.

### Important parameters

| Parameter | Purpose |
|---|---|
| maxSkew | Maximum permitted scheduling imbalance |
| topologyKey | Defines the topology boundary |
| whenUnsatisfiable | Determines enforcement behavior |
| labelSelector | Identifies Pods to count |
| minDomains | Minimum eligible topology domains for a hard constraint |

### Understanding maxSkew

With maxSkew: 1, an ordinary balanced placement
across two eligible nodes could be:

    Node A: 3 Pods
    Node B: 2 Pods

Difference: 1

An imbalanced placement would be:

    Node A: 4 Pods
    Node B: 1 Pod

Difference: 3

For DoNotSchedule, the scheduler evaluates the
prospective matching Pod count in the target domain
against the global minimum.

Topology spread is evaluated during scheduling.
It does not automatically rebalance existing Pods.

### whenUnsatisfiable

DoNotSchedule:

- Hard scheduling constraint.
- The incoming Pod remains Pending if placement
  would violate the permitted skew.

ScheduleAnyway:

- Soft scheduling preference.
- The scheduler favors placements that reduce skew.
- Scheduling may proceed even if imbalance remains.

### Lab configuration

    topologySpreadConstraints:
      - maxSkew: 1
        minDomains: 2
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: spread-demo

### Understanding minDomains

Our cluster contains only one node, but minDomains
is configured as two.

When eligible domains are fewer than minDomains,
the global minimum is treated as zero.

With three desired replicas:

    Replica 1: 1 - 0 = 1  Allowed
    Replica 2: 2 - 0 = 2  Blocked
    Replica 3: 2 - 0 = 2  Blocked

Expected result:

- One replica Running.
- Two replicas Pending.

Without minDomains: 2, a single eligible node
could accommodate all three replicas under this
spread constraint, assuming sufficient resources.

### Practical commands

    kubectl apply -f capstone/scheduling/topology-spread.yaml

    kubectl get pods -n scheduling-lab -o wide

    kubectl get deployment topology-spread-demo -n scheduling-lab

### Production use cases

- Spread frontend replicas across availability zones.
- Distribute API workloads across worker nodes.
- Reduce the impact of infrastructure failures.
- Improve resilience during node maintenance.
- Balance workload placement across failure domains.

Topology spread does not guarantee that every node
has a Pod, nor does it guarantee application availability.

## 11. PriorityClass

PriorityClass is a cluster-scoped Kubernetes resource
that defines the relative scheduling priority of Pods.

Higher numerical values represent higher priority.

### Illustrative priority values

| Workload | Priority |
|---|---|
| Critical security workloads | 10000 |
| Business-critical applications | 5000 |
| Regular applications | 1000 |
| Noncritical batch workloads | 100 |

These are example organizational values, not Kubernetes
default priority classes.

### Example PriorityClass

    apiVersion: scheduling.k8s.io/v1
    kind: PriorityClass
    metadata:
      name: lab-high-priority
    value: 10000
    globalDefault: false
    preemptionPolicy: Never
    description: "High-priority lab workloads."

### Important parameters

| Parameter | Purpose |
|---|---|
| value | Numerical scheduling priority |
| globalDefault | Default class for Pods without an assigned class |
| preemptionPolicy | Whether the Pod may preempt lower-priority Pods |
| description | Explains the intended use |

### Assign a PriorityClass to a Pod

    spec:
      priorityClassName: lab-high-priority

### Practical exercise

    kubectl apply -f capstone/scheduling/priority-class.yaml

    kubectl apply -f capstone/scheduling/priority-pods.yaml

    kubectl get priorityclass

    kubectl get pods -n scheduling-lab \
      -o custom-columns='NAME:.metadata.name,PRIORITY:.spec.priority,CLASS:.spec.priorityClassName,STATUS:.status.phase'

Expected priority assignments:

- high-priority-demo: 10000
- low-priority-demo: 100

PriorityClass is not a CPU or memory reservation.

It does not guarantee that a Pod will be scheduled.

## 12. Preemption

Preemption occurs when the scheduler removes
lower-priority Pods to make scheduling possible
for a higher-priority Pod.

### Example

A node has 4 CPU cores available for workloads.

Two low-priority Pods each request 2 CPU cores.

A high-priority Pod requesting 2 CPU cores arrives.

If preemption is permitted and removing one of the
lower-priority Pods makes the node eligible, the
scheduler may preempt that Pod.

### Preemption policies

PreemptLowerPriority:

- Default policy.
- Allows preemption of lower-priority Pods when
  necessary and feasible.

Never:

- Prevents the incoming Pod from preempting others.
- The Pod still receives its scheduling priority.
- It can itself be preempted by a higher-priority Pod.

### When preemption cannot help

- No node matches the required node labels.
- All eligible nodes have untolerated taints.
- The Pod requests more resources than any eligible
  node can provide.
- Removing lower-priority Pods would not satisfy
  the remaining scheduling constraints.
- The incoming Pod has preemptionPolicy: Never.

PodDisruptionBudgets influence preemption decisions,
but their protection during preemption is best effort.

### Lab safety

The high-priority lab Pod uses:

    preemptionPolicy: Never

This protects existing ShopSphere workloads from
preemption initiated by this high-priority test Pod.

Actual eviction-based preemption was not intentionally
tested in this shared single-node environment.

## 13. Scheduling troubleshooting

### Common scheduling failures

| Error or symptom | Possible cause | Resolution |
|---|---|---|
| Pod Pending | No eligible node | Inspect scheduling events |
| FailedScheduling | Scheduling constraints | Inspect Pod requirements |
| Insufficient cpu | CPU requests exceed available capacity | Adjust requests or add capacity |
| Insufficient memory | Memory requests exceed available capacity | Adjust requests or add capacity |
| Untolerated taint | Missing toleration | Review taint and workload eligibility |
| Node affinity mismatch | Incorrect or missing node labels | Review labels and affinity rules |
| Pod anti-affinity mismatch | No suitable separate topology domain | Add capacity or review constraint |
| Topology spread failure | Placement violates skew requirements | Review domains and spread rules |
| Unbound PVC | Storage provisioning or binding problem | Inspect PVC and StorageClass |
| Node unschedulable | Node is cordoned | Review node maintenance status |
| Preemption not helpful | Eviction would not resolve the restriction | Fix the underlying constraint |

### Step 1: Identify Pending Pods

    kubectl get pods -A --field-selector=status.phase=Pending

### Step 2: Inspect the Pod

    kubectl describe pod POD_NAME -n NAMESPACE

Review:

- Events
- PodScheduled condition
- Node selectors
- Affinity
- Tolerations
- Resource requests
- Priority
- Volume requirements

### Step 3: Inspect node availability

    kubectl get nodes -o wide

    kubectl describe node minikube

### Step 4: Inspect node labels

    kubectl get nodes --show-labels

    kubectl get nodes -L workload

### Step 5: Inspect node taints

    kubectl get nodes \
      -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints'

### Step 6: Inspect resource usage

    kubectl top nodes

    kubectl top pods -A

Important:

The scheduler primarily evaluates resource requests
against node allocatable capacity and existing requests.

Low actual CPU utilization does not necessarily mean
a node has enough unallocated requested CPU capacity.

### Step 7: Inspect events

    kubectl get events -n scheduling-lab --sort-by=.lastTimestamp

### Step 8: Inspect scheduling configuration

    kubectl get pod POD_NAME -n NAMESPACE -o yaml

### Step 9: Inspect scheduler logs in Minikube

    kubectl get pods -n kube-system -l component=kube-scheduler

    kubectl logs -n kube-system \
      -l component=kube-scheduler --tail=100

Scheduler log access may differ in managed Kubernetes
services such as GKE, EKS and AKS.

## 14. Enterprise security considerations

### Dedicated security node pools

A security node pool may be configured with:

    Node label:
      workload=security

    Node taint:
      dedicated=security:NoSchedule

Authorized security workloads can use:

    Required node affinity:
      workload In [security]

    Matching toleration:
      dedicated=security:NoSchedule

Required affinity keeps the workload on matching nodes.

Taints discourage or prevent unrelated workloads
without matching tolerations from entering the node pool.

### Enforce placement policies

Users who can create Pods may also be able to specify
node selectors, tolerations and PriorityClasses.

Use admission policies to restrict unauthorized usage.

Possible controls:

- Kubernetes ValidatingAdmissionPolicy
- OPA Gatekeeper
- Kyverno
- Kubernetes RBAC
- ResourceQuota scoped to PriorityClass
- Cloud IAM controls

### Protect security-sensitive node labels

Use appropriately protected node labels with the
NodeRestriction admission plugin and Node authorizer.

Example:

    example.com.node-restriction.kubernetes.io/pci-dss=true

Verify that the relevant authorization and admission
controls are enabled in the cluster.

Do not assume ordinary custom node labels are protected
from modification by a compromised kubelet.

### Additional isolation controls

- NetworkPolicy
- Pod Security Standards
- Dedicated service accounts
- Least-privilege RBAC
- Workload identity
- Runtime security monitoring
- Container image scanning
- Seccomp and Linux capability restrictions
- Dedicated clusters where stronger isolation is required

Scheduling controls complement security controls.
They do not replace them.

## 15. Managed Kubernetes applications

### Google Kubernetes Engine

In GKE Standard, node pools can support:

- Dedicated workload placement
- GPU workloads
- Spot VM workloads
- Node labels and taints
- Regional and zonal workload distribution

GKE Autopilot manages more of the underlying
infrastructure and applies platform-specific
scheduling and isolation restrictions.

### Amazon EKS

EKS supports workload placement using:

- Managed node groups
- Self-managed nodes
- Node labels and taints
- Karpenter-managed capacity
- Availability zone distribution

### Azure AKS

AKS supports workload placement using:

- System node pools
- User node pools
- Dedicated GPU node pools
- Node labels and taints
- Availability zone distribution

Cloud-specific scheduling behavior should be validated
against the cluster operating mode and configuration.

## 16. Interview questions and answers

### Q1. What is kube-scheduler?

The Kubernetes control-plane component that selects
eligible nodes for unscheduled Pods.

### Q2. What is the difference between a node label
and a nodeSelector?

A node label describes a node.

A nodeSelector defines which node labels a Pod requires.

### Q3. What is the difference between NodeSelector
and node affinity?

NodeSelector supports simple exact label matching.

Node affinity supports advanced matching expressions,
mandatory requirements and preferences.

### Q4. Does changing a node label evict existing Pods?

No. NodeSelector and the affinity rules demonstrated
in this lab do not automatically evict running Pods
when labels change.

### Q5. What is the difference between taints
and tolerations?

Taints are configured on nodes to repel Pods.

Tolerations are configured on Pods to permit
scheduling or execution despite matching taints.

### Q6. Does a toleration guarantee node placement?

No. It permits placement but does not force it.

### Q7. What is the difference between NoSchedule
and NoExecute?

NoSchedule prevents new non-tolerating Pods from
being scheduled.

NoExecute also evicts existing non-tolerating Pods.

### Q8. How do you create a dedicated security node pool?

Use node labels, required node affinity, taints,
matching tolerations and admission policies.

### Q9. What is Pod anti-affinity?

A scheduling mechanism that separates matching
Pods across topology domains.

### Q10. Does Pod anti-affinity provide network isolation?

No. NetworkPolicy provides network traffic isolation.

### Q11. What is topology spread?

A scheduling mechanism that distributes matching
Pods across topology domains to control imbalance.

### Q12. What is maxSkew?

A parameter that controls the permitted imbalance
when scheduling matching Pods across topology domains.

### Q13. What is PriorityClass?

A cluster-scoped resource that defines the relative
scheduling priority of Pods.

### Q14. What is preemption?

Removing lower-priority Pods when necessary and
feasible to schedule a higher-priority Pod.

### Q15. Does a high-priority Pod always get scheduled?

No. Scheduling constraints and insufficient capacity
can still prevent placement.

### Q16. Can preemption resolve an untolerated taint?

No. Removing lower-priority Pods does not remove
the node's taint.

### Q17. What is the difference between scheduling
and scaling?

Scheduling determines where a Pod runs.

Scaling changes replica counts or allocated resources.

### Q18. How would you improve application availability
across multiple availability zones?

Use multiple replicas, topology spread constraints
or appropriate anti-affinity, sufficient capacity,
readiness probes, resilient dependencies and
PodDisruptionBudgets.

## 17. Lab files

| File | Purpose |
|---|---|
| node-selector.yaml | Matching nodeSelector |
| node-selector-failure.yaml | Nonmatching nodeSelector |
| node-affinity.yaml | Required node affinity |
| preferred-affinity.yaml | Preferred node affinity |
| no-toleration.yaml | Pod without custom toleration |
| toleration.yaml | Pod with matching toleration |
| pod-affinity.yaml | Pod co-location |
| pod-anti-affinity.yaml | Replica separation |
| topology-spread.yaml | Topology spread constraints |
| priority-class.yaml | High and low PriorityClasses |
| priority-pods.yaml | Pods with assigned priorities |
| README.md | Comprehensive documentation |

## 18. Validation and limitations

Verified:

- NodeSelector matching and mismatch behavior.
- Existing Pod continued running after node label change.
- Required node affinity.
- Preferred node affinity fallback.
- Taint-based scheduling rejection.
- Scheduling with a matching toleration.
- Successful scheduling after taint removal.
- Backend and cache Pods running together.
- Required anti-affinity resulting in one Pending replica.

Expected, pending final terminal verification:

- Topology spread: one Running and two Pending replicas.
- PriorityClass: high and low priority assignments.

Not tested:

- Actual preemption of lower-priority workloads.
- NoExecute eviction.
- Distribution across multiple physical worker nodes.
- Distribution across multiple availability zones.
- Enterprise admission-policy enforcement.

These limitations are intentional to protect the
existing ShopSphere workloads and conserve resources.

## 19. Lab cleanup

Delete the scheduling namespace:

    kubectl delete namespace scheduling-lab

Remove the custom node label:

    kubectl label node minikube workload-

Delete the cluster-scoped PriorityClasses:

    kubectl delete priorityclass lab-high-priority lab-low-priority

The temporary dedicated security taint was already
removed during the practical exercise.

Verify the remaining node taints:

    kubectl get nodes \
      -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints'

Verify ShopSphere:

    kubectl get pods -n shopsphere-dev

    kubectl get nodes

Deleting a namespace does not remove cluster-scoped
resources or node labels.

## 20. Key takeaways

- Node labels describe nodes.
- NodeSelector defines mandatory node label requirements.
- Node affinity provides advanced node placement.
- Taints repel Pods.
- Tolerations permit Pods to tolerate matching taints.
- Pod affinity places related Pods together.
- Pod anti-affinity separates matching Pods.
- Topology spread balances workload placement.
- PriorityClass establishes scheduling priority.
- Preemption can free resources for higher-priority Pods.
- Scheduling controls are not complete security boundaries.
- High availability requires resilient infrastructure,
  sufficient capacity and healthy application dependencies.


## 21. Final verification — December 7, 2026

Final terminal verification confirmed:

- Topology spread: 1 Running and 2 Pending replicas.
- High-priority Pod: priority 10000, Running.
- Low-priority Pod: priority 100, Running.
- High-priority preemption policy: Never.
- All seven practical exercises successfully verified.

This supersedes the pending verification status in Section 18.

Actual preemption and multi-node distribution remain untested.

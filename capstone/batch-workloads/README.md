# PLAT-122: Kubernetes Batch Workloads and Container Patterns

## 1. Overview

This lab covers Kubernetes workloads that perform one-time tasks,
scheduled tasks, application initialization, and supporting functions.

### Learning Objectives

- Understand Kubernetes Jobs and CronJobs.
- Configure batch workload retries and parallelism.
- Troubleshoot failed Jobs.
- Understand init containers and sidecar containers.
- Understand shared storage and networking within a pod.
- Apply production security best practices.

## 2. Kubernetes Workload Comparison

| Workload | Purpose | Example |
|---|---|---|
| Deployment | Continuously running application | Backend API |
| StatefulSet | Stateful application with stable identity | MySQL |
| DaemonSet | Run a pod on every eligible node | Security agent |
| Job | Execute a task until completion | Database migration |
| CronJob | Execute tasks on a schedule | Daily database backup |
| Init Container | Prepare an application before startup | Dependency check |
| Sidecar Container | Support a running application | Log collector |

---

## 3. Kubernetes Jobs

### Definition

A Job is a Kubernetes resource that creates one or more pods
to execute a task until the required number of successful
completions is achieved.

Unlike a Deployment, a Job is not intended to keep an
application running indefinitely.

### Real-World Use Cases

- Database migrations.
- Database backup and restoration.
- Batch data processing.
- Vulnerability scanning.
- Compliance report generation.
- Machine learning model training.
- Data migration.
- Automated application testing.
- Infrastructure cleanup.

### Job Architecture

    Job Controller
          |
          v
        Pod
          |
          v
    Execute Task
          |
          v
    Successful Completion

The Job controller monitors the execution of its pods and
creates replacement pods when necessary, subject to its
retry and completion settings.

### Important Configuration Parameters

| Parameter | Description |
|---|---|
| completions | Required number of successful completions |
| parallelism | Maximum desired number of concurrently active pods |
| backoffLimit | Number of retries allowed before Job failure |
| restartPolicy | Determines container restart behavior |
| activeDeadlineSeconds | Maximum duration allowed for the Job |
| ttlSecondsAfterFinished | Automatically cleans up finished Jobs |
| suspend | Temporarily suspends Job execution |

### Example

    completions: 5
    parallelism: 2
    backoffLimit: 3

This configuration requires five successful completions,
with up to two pods executing concurrently.

It does not create five separate Jobs.

### Restart Policies

Jobs support the following restart policies:

| Policy | Behavior |
|---|---|
| Never | Failed container is not restarted within the same pod |
| OnFailure | Kubelet can restart a failed container within the same pod |
| Always | Not supported for regular Job containers |

With restartPolicy: Never, the Job controller can create
replacement pods when existing pods fail.

### Lab 1: Successful Job

Manifest: job.yaml

    kubectl create namespace batch-lab

    kubectl apply -f capstone/batch-workloads/job.yaml

    kubectl get jobs -n batch-lab

    kubectl get pods -n batch-lab

    kubectl describe job data-processing -n batch-lab

    kubectl logs job/data-processing -n batch-lab

### Expected Result

    Job: Complete
    Completions: 1/1
    Pod Status: Completed
    Container Exit Code: 0

A container exits with code 0 when its process completes
successfully.

A completed Job does not need to keep its container running.

---

## 4. Kubernetes CronJobs

### Definition

A CronJob is a Kubernetes resource that creates Jobs
automatically according to a defined schedule.

### CronJob Architecture

    CronJob
       |
       | Scheduled execution
       v
      Job
       |
       v
      Pod
       |
       v
    Execute Task

The CronJob controller creates Jobs, and the Job controller
manages the pods that execute the task.

### Real-World Use Cases

- Daily database backups.
- Scheduled vulnerability scans.
- Periodic IAM permission audits.
- Service account key expiration checks.
- Certificate expiration monitoring.
- Compliance evidence collection.
- Temporary file cleanup.
- Log archival.
- Scheduled credential rotation.
- Backup validation.
- Periodic data synchronization.

### Cloud Security Example

A CronJob can execute a Python script every night to:

1. Authenticate to Google Cloud using Workload Identity.
2. Identify service account keys older than 90 days.
3. Generate a security report.
4. Send findings to a SIEM.
5. Create remediation tickets.

This avoids running a permanent application for a task
that only needs to execute periodically.

### Cron Schedule Format

    * * * * *
    | | | | |
    | | | | +-- Day of week (0-6, Sunday = 0)
    | | | +---- Month (1-12)
    | | +------ Day of month (1-31)
    | +-------- Hour (0-23)
    +---------- Minute (0-59)

### Common Cron Schedules

| Schedule | Meaning |
|---|---|
| */1 * * * * | Every minute |
| */5 * * * * | Every five minutes |
| 0 * * * * | Every hour |
| 0 2 * * * | Every day at 2 AM |
| 0 0 * * 0 | Every Sunday at midnight |
| 0 0 1 * * | First day of every month |
| 0 9 * * 1-5 | Weekdays at 9 AM |

### Important Configuration Parameters

| Parameter | Description |
|---|---|
| schedule | Defines when Jobs are created |
| timeZone | Time zone used for the schedule |
| concurrencyPolicy | Controls overlapping executions |
| suspend | Prevents future scheduled executions |
| successfulJobsHistoryLimit | Number of successful Jobs retained |
| failedJobsHistoryLimit | Number of failed Jobs retained |
| startingDeadlineSeconds | Maximum permitted delay for starting a missed execution |
| jobTemplate | Defines the Job created by the CronJob |

### Concurrency Policies

| Policy | Behavior |
|---|---|
| Allow | Allows multiple Jobs to run concurrently |
| Forbid | Skips a scheduled execution if an earlier Job is still running |
| Replace | Replaces the currently running Job with a new Job |

Concurrency policies apply to Jobs created by the same
CronJob, not to every Job in the namespace.

### Example

    schedule: "0 2 * * *"
    timeZone: "America/New_York"
    concurrencyPolicy: Forbid
    successfulJobsHistoryLimit: 3
    failedJobsHistoryLimit: 1

This configuration schedules a Job every day at 2 AM
Eastern Time and prevents overlapping executions.

It retains up to three successful Jobs and one failed Job.

### Lab 2: Scheduled Database Backup

Manifest: cronjob.yaml

    kubectl apply -f capstone/batch-workloads/cronjob.yaml

    kubectl get cronjobs -n batch-lab

    kubectl get jobs -n batch-lab

    kubectl get pods -n batch-lab

    kubectl describe cronjob database-backup -n batch-lab

The lab simulates a database backup every minute.

It does not perform an actual MySQL backup.

### Manually Trigger a CronJob

    kubectl create job manual-backup \
      --from=cronjob/database-backup \
      -n batch-lab

    kubectl logs job/manual-backup -n batch-lab

This creates a standalone Job using the CronJob template
without waiting for the next scheduled execution.

### Suspend a CronJob

    kubectl patch cronjob database-backup \
      -n batch-lab \
      --type=merge \
      -p '{"spec":{"suspend":true}}'

    kubectl get cronjobs -n batch-lab

Suspending a CronJob prevents future scheduled Jobs.

It does not terminate Jobs that are already running.

### Resume a CronJob

    kubectl patch cronjob database-backup \
      -n batch-lab \
      --type=merge \
      -p '{"spec":{"suspend":false}}'

Depending on the configuration, missed executions may
be scheduled after resuming the CronJob.

### Production Considerations

CronJobs do not guarantee exactly-once execution.

Applications should be idempotent, meaning that executing
the same task multiple times should not cause unintended
changes or duplicate results.

For example, a backup script should use unique backup
identifiers and verify whether a backup already exists.

---

## 5. Failed Jobs and Troubleshooting

### Lab 3: Simulated Database Authentication Failure

Manifest: failed-job.yaml

The container executes the following commands:

    echo "Starting database backup"
    echo "ERROR: Database authentication failed"
    exit 1

The Job is configured with:

    backoffLimit: 2
    restartPolicy: Never

### Observed Result

- Initial pod failed.
- Two replacement pods were created.
- All three pods terminated with errors.
- Individual container restart counts remained zero.
- Job eventually entered the Failed state.
- Job failure reason was BackoffLimitExceeded.

### Understanding Retry Behavior

    Initial Attempt
          |
        Failed
          |
       Retry 1
          |
        Failed
          |
       Retry 2
          |
        Failed
          |
    BackoffLimitExceeded

The retry limit is a configuration parameter.

BackoffLimitExceeded is a status reason indicating that
the Job exhausted its permitted retry attempts.

### Common Job Failures

| Failure | Possible Cause | Resolution |
|---|---|---|
| Error | Application exited unsuccessfully | Inspect application logs |
| BackoffLimitExceeded | Retry limit exhausted | Fix underlying failure |
| ImagePullBackOff | Invalid image or registry authentication | Verify image and registry credentials |
| OOMKilled | Container exceeded available memory | Review memory usage and limits |
| Pending | Insufficient resources or scheduling restrictions | Inspect pod events |
| CreateContainerConfigError | Missing Secret or ConfigMap | Verify configuration resources |
| DeadlineExceeded | Job exceeded its allowed execution time | Investigate task duration |
| Authentication failure | Invalid credentials or permissions | Validate credentials and IAM |
| Connection timeout | Network or dependency failure | Check connectivity and policies |

### Troubleshooting Commands

    kubectl get jobs -n batch-lab

    kubectl get pods -n batch-lab

    kubectl describe job failed-backup -n batch-lab

    kubectl get pods \
      -l job-name=failed-backup \
      -n batch-lab

    kubectl logs <failed-pod-name> -n batch-lab

    kubectl get events \
      -n batch-lab \
      --sort-by=.lastTimestamp

### Remediation Workflow

1. Identify the failed Job.
2. Identify the associated failed pods.
3. Review pod logs and events.
4. Determine the root cause.
5. Correct the configuration or application.
6. Create a new Job.
7. Verify successful completion.

A Job's pod template is generally immutable after creation.

If the application image, command or environment
configuration must change, creating a new Job is normally
required.

Increasing backoffLimit alone does not fix the underlying
application failure.

### Secure Database Credentials

Do not hardcode database passwords inside Job manifests.

Example of referencing an existing Kubernetes Secret:

    env:
      - name: DB_USERNAME
        valueFrom:
          secretKeyRef:
            name: database-credentials
            key: username
      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: database-credentials
            key: password

The Secret must exist in the same namespace.

For production workloads, consider external secret
management solutions such as HashiCorp Vault, AWS Secrets
Manager or Google Secret Manager.

---

## 6. Init Containers

### Definition

A regular init container is a container that runs and
completes successfully before the main application
containers start.

Init containers are optional.

They are defined under spec.initContainers in a pod
specification.

### Execution Order

    Pod Scheduled
          |
          v
    Init Container 1
          |
    Successful Completion
          |
          v
    Init Container 2
          |
    Successful Completion
          |
          v
    Main Application Starts

Regular init containers execute sequentially.

If an init container fails, subsequent init containers
and the main application cannot start until the required
initialization succeeds.

### Real-World Use Cases

- Verify database availability.
- Verify dependency connectivity.
- Download application configuration.
- Retrieve initialization files.
- Prepare shared directories.
- Generate configuration files.
- Perform prerequisite validation.
- Initialize application data.

Database migrations may also be performed using init
containers, but a dedicated Job is often safer when
multiple application replicas are involved.

### Lab 4: Dependency Initialization

Manifest: init-container.yaml

The init container checks whether an HTTP dependency
is available before allowing NGINX to start.

    until wget -T 3 -qO /dev/null http://dependency-service; do
      echo "Waiting for dependency service"
      sleep 5
    done

    echo "Dependency is available"

### Command Explanation

| Command | Purpose |
|---|---|
| until | Repeat until the command succeeds |
| wget | Send an HTTP request |
| -T 3 | Set a three-second network timeout |
| -q | Suppress normal output |
| -O /dev/null | Discard the response body |
| sleep 5 | Wait five seconds before retrying |

### Deploy the Application

    kubectl apply \
      -f capstone/batch-workloads/init-container.yaml

    kubectl get pods -n batch-lab -l app=init-demo

    kubectl logs deployment/init-demo \
      -c check-dependency \
      -n batch-lab

    kubectl describe pods \
      -n batch-lab \
      -l app=init-demo

### Observed Behavior Before Dependency Creation

| Observation | Explanation |
|---|---|
| Init:0/1 | Init container has not completed |
| Pending | Pod initialization is incomplete |
| Initialized: False | Initialization has not succeeded |
| PodInitializing | Main container is waiting |
| wget: bad address | Dependency Service DNS name cannot be resolved |
| Restart Count: 0 | Init container is still running its retry loop |

### Create the Missing Dependency

    kubectl create deployment dependency \
      --image=nginx:1.28 \
      -n batch-lab

    kubectl expose deployment dependency \
      --name=dependency-service \
      --port=80 \
      --target-port=80 \
      -n batch-lab

### Verify Recovery

    kubectl rollout status deployment/init-demo \
      -n batch-lab

    kubectl get pods -n batch-lab

    kubectl logs deployment/init-demo \
      -c check-dependency \
      -n batch-lab

### Observed Result

    Dependency is available

    READY   STATUS
    1/1     Running

The init container completed successfully, and NGINX
started without recreating the pod.

### Init Container Troubleshooting

| Status | Meaning |
|---|---|
| Init:0/1 | Zero of one init containers have completed |
| Init:1/2 | One of two init containers has completed |
| Init:Error | An init container terminated unsuccessfully |
| Init:CrashLoopBackOff | An init container repeatedly fails and restarts |
| PodInitializing | Application container is waiting for initialization |

### Troubleshooting Commands

    kubectl describe pod <pod-name> -n batch-lab

    kubectl logs <pod-name> \
      -c <init-container-name> \
      -n batch-lab

    kubectl logs <pod-name> \
      -c <init-container-name> \
      --previous \
      -n batch-lab

The --previous option retrieves logs from a previous
terminated container instance, if one exists.

### Production Considerations

An init container checks startup prerequisites.

It does not continuously monitor dependencies after the
application starts.

If a database becomes unavailable after initialization,
the application container may remain running while its
functionality is affected.

Production applications should also implement:

- Application-level connection retries.
- Appropriate readiness probes.
- Monitoring and alerting.
- Initialization timeout strategies.
- Dependency failure handling.

Running does not necessarily mean healthy.

---

## 7. Sidecar Containers

### Definition

A sidecar is a supporting container that runs alongside
the main application container within the same pod.

It provides additional functionality without requiring
that functionality to be built directly into the
application.

### Sidecar Architecture

    +--------------------------------------+
    | Kubernetes Pod                       |
    |                                      |
    |  Main Container    Sidecar Container |
    |  NGINX             Log Collector     |
    |       |                   |          |
    |       v                   v          |
    |       Shared emptyDir Volume         |
    |             access.log               |
    |                                      |
    |       Shared Network Namespace       |
    +--------------------------------------+

### Real-World Use Cases

| Use Case | Example |
|---|---|
| Log collection | Fluent Bit |
| Secret management | HashiCorp Vault Agent |
| Service mesh | Istio Envoy proxy |
| Database connectivity | Cloud SQL Auth Proxy |
| Monitoring | Application metrics collection |
| Security | Application network traffic inspection |
| Authentication | Authentication proxy |
| Encryption | TLS and mutual TLS proxy |

### Traditional Sidecars

Traditional sidecars are defined alongside the main
application under spec.containers.

    containers:
      - name: application
        image: nginx:1.28
      - name: log-collector
        image: busybox:1.36

Both containers can run concurrently.

Kubernetes does not guarantee their relative startup
order using this traditional configuration.

### Native Kubernetes Sidecars

Modern Kubernetes supports native sidecars defined
under spec.initContainers with a container-level
restartPolicy of Always.

    initContainers:
      - name: supporting-sidecar
        image: busybox:1.36
        restartPolicy: Always
        command: ["/bin/sh", "-c", "sleep infinity"]

Unlike regular init containers, native sidecars continue
running alongside the application.

They provide improved startup and shutdown lifecycle
management.

Native sidecars are stable starting with Kubernetes 1.33.

For Jobs, native sidecars do not prevent Job completion
after the main task finishes.

The native sidecar configuration was discussed but was
not deployed in this lab.

### Lab 5: NGINX and Log Collector

Manifest: sidecar.yaml

The pod contains two containers:

1. NGINX generates application access logs.
2. BusyBox reads the access logs from a shared volume.

### Deploy the Application

    kubectl apply \
      -f capstone/batch-workloads/sidecar.yaml

    kubectl rollout status deployment/sidecar-demo \
      -n batch-lab

    kubectl get pods -n batch-lab -l app=sidecar-demo

### Generate Application Traffic

    kubectl exec deployment/sidecar-demo \
      -n batch-lab \
      -c log-collector \
      -- wget -qO- http://localhost:80

### Verify Sidecar Logs

    kubectl logs deployment/sidecar-demo \
      -c log-collector \
      -n batch-lab

### Observed Result

    127.0.0.1 - - [04/Dec/2026:03:17:13 +0000]
    "GET / HTTP/1.1" 200 615 "-" "Wget" "-"

### Access Log Explanation

| Field | Meaning |
|---|---|
| 127.0.0.1 | Request originated from localhost |
| GET / | Request to the NGINX homepage |
| HTTP/1.1 | HTTP protocol version |
| 200 | Successful HTTP response |
| 615 | Response body size in bytes |
| Wget | HTTP client |

This confirms that the sidecar communicated with NGINX
and successfully read its access log.

---

## 8. Shared Networking Within a Pod

Containers within the same pod share:

- Network namespace.
- Pod IP address.
- Network interfaces.
- Port space.
- Localhost connectivity.

This allows one container to communicate with another
container using localhost.

### Example

    Main Application: localhost:8080
    Sidecar Proxy:   localhost:15001
    Metrics Agent:   localhost:9090

Containers within the same pod cannot normally bind
to the same IP address and port simultaneously.

Containers in different pods normally communicate using
pod IP addresses or Kubernetes Services.

A Kubernetes Service is not required for communication
between containers within the same pod.

---

## 9. Shared Storage and emptyDir

### Definition

An emptyDir is a temporary Kubernetes volume created
for a pod when it is assigned to a node.

Multiple containers within the same pod can mount
the same emptyDir volume.

### Configuration Example

    volumes:
      - name: shared-logs
        emptyDir: {}

The NGINX container mounts the volume at:

    /var/log/nginx

The log collector mounts the same volume at:

    /logs

Different mount paths can reference the same underlying
volume.

### Verify Shared Storage

    kubectl exec deployment/sidecar-demo \
      -c nginx \
      -n batch-lab \
      -- ls -l /var/log/nginx

    kubectl exec deployment/sidecar-demo \
      -c log-collector \
      -n batch-lab \
      -- ls -l /logs

### Observed Files

| File | NGINX | Sidecar |
|---|---|---|
| access.log | 83 bytes | 83 bytes |
| error.log | 844 bytes | 844 bytes |

The files are not being copied between containers.

Both containers access the same underlying files.

### Volume Lifecycle

| Scenario | emptyDir | PVC-backed Storage |
|---|---|---|
| Container restart | Data retained | Data retained |
| Pod deletion | Data lost | Normally retained |
| Pod replacement | New empty volume | Existing storage can be remounted |
| Shared by containers in a pod | Yes | Yes |
| Suitable for durable database data | No | Yes |

An emptyDir volume is tied to the lifecycle of the pod,
not the lifecycle of an individual container.

### Real-World Use Cases

- Temporary application files.
- Shared application logs.
- Temporary cache.
- Data exchange between containers.
- Configuration generated by init containers.
- Temporary processing workspace.

Do not use emptyDir for data that must survive pod
deletion or replacement.

---

## 10. Init Containers vs. Sidecar Containers

| Feature | Regular Init Container | Sidecar Container |
|---|---|---|
| Purpose | Prepare application | Support application |
| Execution | Before application startup | Alongside application |
| Lifecycle | Runs to completion | Typically runs continuously |
| Execution order | Sequential | Concurrent with application |
| Shares pod network | Yes | Yes |
| Can share volumes | Yes | Yes |
| Independent resource limits | Yes | Yes |
| Mandatory | No | No |
| Example | Dependency validation | Log collection |

### ShopSphere Example

The backend application could use:

- An init container to verify MySQL availability.
- A Vault Agent sidecar to retrieve and refresh secrets.
- An Envoy sidecar to provide service mesh functionality.
- A Job to execute database migrations.
- A CronJob to perform scheduled database backups.

These are potential architecture patterns, not changes
made to the existing ShopSphere application in this lab.

---

## 11. Production Security Best Practices

### Identity and Access Management

- Use dedicated Kubernetes ServiceAccounts.
- Apply least-privilege RBAC permissions.
- Disable automatic ServiceAccount token mounting when
  Kubernetes API access is not required.
- Use workload identity for cloud API authentication.
- Avoid long-lived cloud access keys.

Example:

    automountServiceAccountToken: false

Containers within a pod normally use the same pod-level
ServiceAccount identity. A sidecar is not automatically
a separate IAM security boundary.

### Container Security

- Use trusted container images.
- Scan images for vulnerabilities.
- Pin production images to approved versions or digests.
- Run containers as non-root where supported.
- Disable privilege escalation.
- Drop unnecessary Linux capabilities.
- Use RuntimeDefault seccomp profiles.
- Use read-only root filesystems where supported.

Example security context:

    securityContext:
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
          - ALL
      seccompProfile:
        type: RuntimeDefault

Validate image compatibility before applying these
settings. Some images require additional configuration
or writable volume mounts.

### Resource Management

Configure resource requests and limits independently
for each container.

    resources:
      requests:
        cpu: "50m"
        memory: "64Mi"
      limits:
        cpu: "200m"
        memory: "128Mi"

This prevents supporting containers from consuming
uncontrolled CPU and memory resources.

Also configure appropriate ephemeral storage limits
and emptyDir size limits.

### Storage Security

- Mount shared volumes as read-only for containers that
  only need to read data.
- Avoid storing unnecessary sensitive information.
- Implement log rotation.
- Limit temporary storage consumption.
- Use persistent storage for durable data.

Example:

    volumeMounts:
      - name: shared-logs
        mountPath: /logs
        readOnly: true

The lab sidecar currently uses touch to create the log
file. To use a read-only mount, remove that write
operation and wait for the application to create the file.

### Network Security

- Restrict pod ingress and egress using NetworkPolicies.
- Limit access to databases and external services.
- Restrict unnecessary outbound internet connectivity.
- Use encrypted communication where appropriate.

Standard Kubernetes NetworkPolicies operate at the pod
level. They do not normally isolate containers sharing
the same pod network namespace from each other.

### Job and CronJob Security

- Configure reasonable retry limits.
- Configure activeDeadlineSeconds where appropriate.
- Clean up completed Jobs.
- Prevent overlapping executions when necessary.
- Use idempotent application logic.
- Store credentials securely.
- Monitor failed and missed executions.
- Alert when scheduled security tasks fail.

### Logging and Monitoring

- Forward application logs to centralized logging.
- Monitor failed Jobs and CronJobs.
- Monitor pods stuck in initialization.
- Monitor sidecar resource consumption.
- Alert on repeated authentication failures.
- Avoid writing credentials or secrets to logs.

---

## 12. Troubleshooting Reference

| Symptom | Investigation | Common Cause |
|---|---|---|
| Job Failed | Job description and pod logs | Application failure |
| BackoffLimitExceeded | Failed pod logs | Retry limit exhausted |
| CronJob not executing | Schedule, time zone and suspend status | Incorrect configuration |
| CronJob executions overlap | concurrencyPolicy | Long-running task |
| Init:0/1 | Init container logs | Dependency unavailable |
| Init:CrashLoopBackOff | Current and previous logs | Initialization failure |
| PodInitializing | Init container status | Initialization incomplete |
| Pod Ready 1/2 | Container statuses and probes | One container not ready |
| Sidecar has no logs | Volume mounts and file permissions | Incorrect log path |
| Localhost connection refused | Application listening port | Application not listening |
| Shared files missing | Volume configuration | Incorrect volume mount |
| Temporary data lost | Pod lifecycle | Pod replacement |
| OOMKilled | Container memory usage | Memory limit exceeded |

### Essential Commands

    kubectl get jobs -n batch-lab

    kubectl get cronjobs -n batch-lab

    kubectl get pods -n batch-lab -o wide

    kubectl describe job <job-name> -n batch-lab

    kubectl describe cronjob <cronjob-name> -n batch-lab

    kubectl describe pod <pod-name> -n batch-lab

    kubectl logs <pod-name> -c <container-name> -n batch-lab

    kubectl logs <pod-name> -c <container-name> \
      --previous -n batch-lab

    kubectl exec -it <pod-name> \
      -c <container-name> -n batch-lab -- /bin/sh

    kubectl get events \
      -n batch-lab \
      --sort-by=.lastTimestamp

    kubectl top pods -n batch-lab --containers

The kubectl top command requires a functioning
Metrics Server.

---

## 13. Lab Validation Results

| Exercise | Result |
|---|---|
| Successful Job execution | Passed |
| Scheduled CronJob execution | Passed |
| Manual CronJob execution | Passed |
| Failed Job retry behavior | Passed |
| BackoffLimitExceeded | Verified |
| Init container dependency validation | Passed |
| Main application startup after initialization | Passed |
| Sidecar log collection | Passed |
| Shared volume access | Verified |
| Localhost communication | Verified |

### Outstanding Cluster Observation

Intermittent Unauthorized warnings were observed from
Kubernetes controllers during Job and CronJob creation.

Subsequent resource creation succeeded.

The underlying cause has not been established and
requires separate cluster-level investigation.

### Lab Limitations

- Database backups and authentication failures were simulated.
- The sidecar reads logs but does not forward them to a SIEM.
- Native sidecars were discussed but not deployed.
- Production hardening examples require image compatibility testing.
- The dependency Deployment and Service were created imperatively.

---

## 14. Lab Cleanup

Delete only the namespace dedicated to this lab.

    kubectl delete namespace batch-lab

Verify the existing ShopSphere application remains intact.

    kubectl get pods -n shopsphere-dev

    kubectl get nodes

Do not delete the shopsphere-dev namespace.

---

## 15. Key Takeaways

1. Jobs execute tasks until the required completions succeed.
2. CronJobs create Jobs according to a schedule.
3. Job retry behavior depends on backoffLimit and restartPolicy.
4. Suspending a CronJob does not stop existing Jobs.
5. Regular init containers execute sequentially.
6. Main containers cannot start until regular initialization succeeds.
7. Sidecars provide supporting application functionality.
8. Containers in the same pod share a network namespace.
9. Containers can mount the same volume at different paths.
10. emptyDir survives container restarts but not pod deletion.
11. Running containers are not necessarily healthy.
12. Production workloads require security, resource management,
    monitoring and reliable failure handling.


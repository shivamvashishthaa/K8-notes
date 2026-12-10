# Kubernetes Jobs & CronJobs

## 1. Why Deployments Are Not Suitable for One-Time Tasks

Ab tak humne Kubernetes ke ye controllers samjhe:

| Controller | Main responsibility |
|---|---|
| Deployment | Application ko continuously running rakhna |
| ReplicaSet | Required number of Pods maintain karna |
| DaemonSet | Har eligible Node par Pod ensure karna |
| Job | Task ko successfully complete karwana |
| CronJob | Schedule ke according Jobs create karna |

### Deployment ka actual purpose

Deployment ka primary goal **availability** hai.

Suppose ek Deployment mein humne `replicas: 1` define kiya hai.

Container successfully apna task complete karke exit ho jata hai, toh kya hoga?

1. Pod terminate ho jayega.
2. ReplicaSet observe karega ki desired Pod count 1 hai, lekin actual count 0 hai.
3. ReplicaSet replacement Pod create karega.
4. Naya Pod bhi wahi task execute karega.
5. Task finish hoga aur cycle dobara repeat hogi.

Yaani Deployment successfully completed task ko bhi failure of availability samajhkar replacement Pod create karega.

Ye web server ke liye correct behavior hai, lekin database migration, report generation ya backup jaise one-time tasks ke liye incorrect behavior hai.

### Demo: Bad Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bad-deployment

spec:
  replicas: 1

  selector:
    matchLabels:
      app: report-gen

  template:
    metadata:
      labels:
        app: report-gen

    spec:
      containers:
        - name: bad-report-container
          image: busybox:1.36

          command: ["sh", "-c", "echo testing && sleep 10"]
```

Apply:

```bash
kubectl apply -f bad-deployment.yaml
```

Pods watch karo:

```bash
kubectl get pods -w
```

`-w` ka matlab watch hai. Ye resource changes continuously display karta hai.

10 seconds ke baad container exit hoga aur Deployment replacement Pod create karega.

Cleanup:

```bash
kubectl delete -f bad-deployment.yaml
```

**Conclusion:** Deployment ko one-time task ke liye use nahi karna chahiye. Iske liye Kubernetes Job use hota hai.

---

## 2. What Is a Kubernetes Job?

Kubernetes Job ek controller hai jo ek task ko successfully complete karwane ke liye Pods create aur manage karta hai.

Job khud application code execute nahi karta. Job ek Pod create karta hai, aur us Pod ke andar container actual task perform karta hai.

Example use cases:

- Database migration
- Nightly report generation
- Data import/export
- One-time backup
- Image processing
- Payment reconciliation
- Batch processing

### Job ki hierarchy

```text
Job
 |
 +---- Pod
        |
        +---- Container
                |
                +---- Application / Command
```

Responsibilities:

| Resource | Responsibility |
|---|---|
| Job | Completion, failure tracking, retries |
| Pod | Container execution environment |
| Container | Actual application/task execute karta hai |

Kubernetes ka important design principle:

**Controller policy manage karta hai, Pod actual workload execute karta hai.**

### Job ka lifecycle

```text
Job Created
    |
    v
Pod Created
    |
    v
Container Executes
    |
    v
Exit Code?
    |
    +---- 0 ----> Job Complete
    |
    +---- Non-zero ----> Job Failure
                              |
                              v
                        Retry Decision
                              |
                    +---------+---------+
                    |                   |
                  Retry             Retry Limit
                    |                   |
                    v                   v
                 New Pod             Job Failed
```

Linux mein:

- Exit code `0` = successful execution.
- Non-zero exit code = unsuccessful execution.

Job successful completion record karta hai aur required completions achieve hone par naye Pods create karna band kar deta hai.

---

## 3. Job YAML — First Practical

Job resource `batch/v1` API group mein aata hai.

API version discover karne ke liye:

```bash
kubectl api-resources | grep -i job
```

### First Job Manifest

File: `job.yaml`

```yaml
apiVersion: batch/v1

kind: Job

metadata:
  name: hello-job

spec:
  template:
    metadata:
      labels:
        app: hello-job

    spec:
      restartPolicy: Never

      containers:
        - name: hello
          image: busybox:1.36

          command:
            - sh
            - -c
            - |
              echo "Starting the job"
              echo "Doing the work"
              sleep 10
              echo "Job is completed"
```

### YAML ko samjho

**1. API Version**

```yaml
apiVersion: batch/v1
```

Job batch processing resource hai, isliye `batch/v1` use hota hai.

Deployment ka API version `apps/v1` hota hai.

**2. Kind**

```yaml
kind: Job
```

Kubernetes ko batata hai ki Job resource create karna hai.

**3. Metadata**

```yaml
metadata:
  name: hello-job
```

Job ka naam define karta hai.

**4. Spec**

```yaml
spec:
  template:
```

Job ke andar Pod template define hota hai.

Job ko actual execution ke liye Pod create karna hota hai, isliye template required hai.

**5. Nested Pod Spec**

```yaml
template:
  spec:
```

Ye Pod ki specification hai, Job ki nahi.

**6. Restart Policy**

```yaml
restartPolicy: Never
```

Job Pods mein allowed restart policies:

- `Never`
- `OnFailure`

`Always` allowed nahi hai.

**7. Container**

```yaml
containers:
  - name: hello
    image: busybox:1.36
```

Container ka naam aur image define karta hai.

**8. Command**

```yaml
command:
  - sh
  - -c
  - |
    echo "Starting the job"
    sleep 10
    echo "Job is completed"
```

- `sh` shell start karta hai.
- `-c` shell ko provided command execute karne ke liye bolta hai.
- `|` YAML multiline command define karta hai.

### Apply and Verify

```bash
kubectl apply -f job.yaml
```

Jobs check:

```bash
kubectl get jobs
```

Pods check:

```bash
kubectl get pods
```

Job details:

```bash
kubectl describe job hello-job
```

Logs:

```bash
kubectl logs job/hello-job
```

Expected output:

```text
Starting the job
Doing the work
Job is completed
```

### Important: 1/1 and 0/1 ka meaning

Job output:

```text
NAME        COMPLETIONS
hello-job   1/1
```

Iska meaning hai one successful completion out of one required.

Pod output:

```text
NAME              READY   STATUS
hello-job-xxxxx   0/1     Completed
```

Yahan `0/1` ka matlab ek container mein se zero containers currently running/ready hain.

Lekin `Completed` status healthy expected end state hai.

**Running Deployment Pod aur Completed Job Pod ko same way interpret mat karna.**

---

## 4. Job Troubleshooting

Job troubleshoot karte waqt is sequence ko follow karo:

```text
Job
 |
 v
Pod
 |
 v
Container Logs
 |
 v
Events
```

Useful commands:

```bash
kubectl get jobs
kubectl describe job hello-job

kubectl get pods
kubectl describe pod <pod-name>

kubectl logs <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

Job-level status aur events se pata chalta hai:

- Job successful hua ya failed.
- Kitni completions hui.
- Kitni failures hui.
- Retry behavior kya raha.

Pod-level logs se pata chalta hai ki application ke andar kya hua.

---

## 5. Backoff Limit — Handling Failures

Production scenario:

Suppose database migration execute ho rahi hai, lekin database temporarily unavailable hai.

Container non-zero exit code ke saath fail ho gaya.

Ab Kubernetes ko decide karna hai:

- Retry karna chahiye?
- Kitni failures tolerate karni chahiye?
- Kab Job ko permanently failed mark karna chahiye?

Yahi responsibility `backoffLimit` ki hai.

### YAML Example

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: failed-job

spec:
  backoffLimit: 3

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: failing-container
          image: busybox:1.36

          command:
            - sh
            - -c
            - |
              echo "Starting task"
              echo "Something went wrong"
              exit 1
```

Apply:

```bash
kubectl apply -f failed-job.yaml
```

Watch:

```bash
kubectl get pods -w
```

Job status:

```bash
kubectl get jobs
```

Details:

```bash
kubectl describe job failed-job
```

### Backoff Limit ka meaning

```yaml
backoffLimit: 3
```

Job controller ko maximum tolerated failed Pod attempts ki limit batata hai.

Limit exceed hone par Job `Failed` condition mein chala jata hai.

**Important correction:** `backoffLimit: 3` ka matlab successful executions ki requirement 3 nahi hai. Ye failure/retry policy hai.

Default backoff limit normally `6` hota hai.

### Exponential Backoff

Kubernetes retries ke beech increasing delay apply karta hai.

Iska purpose hai repeatedly failing dependency ko continuously hammer hone se bachana.

Conceptually:

```text
Attempt 1 -> Failure
      |
      v
   Wait
      |
      v
Attempt 2 -> Failure
      |
      v
 Longer Wait
      |
      v
Attempt 3 -> Failure
      |
      v
 Job Failed (limit reached)
```

Actual retry timing Kubernetes implementation aur configuration par depend karti hai.

### Production Warning: Idempotency

Suppose database migration:

1. 100 records update kar chuki hai.
2. Process crash ho gaya.
3. Kubernetes retry karta hai.
4. Wahi 100 records dobara update ho sakte hain.

Result duplicate data ya inconsistent state ho sakta hai.

Kubernetes retry karega, lekin task retry-safe hai ya nahi, ye application developer ki responsibility hai.

Isliye batch tasks ko idempotent design karna important hai.

---

## 6. Completions — Total Successful Work

`completions` define karta hai ki Job ko kitni successful executions complete karni hain.

Example:

```yaml
spec:
  completions: 3
```

Meaning:

Job ko total 3 successful completions chahiye.

Ye 3 attempts ya 3 simultaneously running Pods ka meaning nahi hai.

### Example Manifest

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: completion-job

spec:
  completions: 3

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: completion-container
          image: busybox:1.36

          command:
            - sh
            - -c
            - |
              echo "Processing task"
              sleep 5
              echo "Task completed successfully"
```

Apply:

```bash
kubectl apply -f completion-job.yaml
```

Watch:

```bash
kubectl get jobs -w
```

Pods:

```bash
kubectl get pods -w
```

Expected final status:

```text
COMPLETIONS
3/3
```

Agar koi attempt fail hota hai toh successful completion achieve karne ke liye additional Pod attempts ki zarurat pad sakti hai.

### Remember

`completions` = Total successful work required.

---

## 7. Parallelism — Concurrent Work

Ab maan lo 6 successful tasks complete karne hain.

Lekin hum nahi chahte ki 6 Pods ek saath run karein.

Hum chahte hain maximum 2 Pods ek time par execute hon.

Iske liye `parallelism` use karte hain.

```yaml
spec:
  completions: 6
  parallelism: 2
```

### Difference

| Field | Meaning |
|---|---|
| completions | Total successful work kitna chahiye |
| parallelism | Ek time par kitna work execute ho sakta hai |

### Example Manifest

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: parallel-job

spec:
  completions: 6
  parallelism: 2

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: worker-container
          image: busybox:1.36

          command:
            - sh
            - -c
            - |
              echo "Worker started on $(hostname)"
              sleep 10
              echo "Worker completed on $(hostname)"
```

Apply:

```bash
kubectl apply -f parallel-job.yaml
```

Watch:

```bash
kubectl get pods -w
```

### Expected Behavior

```text
Time       Active Pods
----------------------
T1         Pod A, Pod B
T2         Pod C, Pod D
T3         Pod E, Pod F
```

Kubernetes maximum 2 active Pods maintain karne ki koshish karega jab tak 6 successful completions achieve nahi ho jati.

### Important Engineering Concept

Kubernetes decide karta hai kitne Pods run honge.

Lekin Kubernetes automatically decide nahi karta ki har Pod ko kaunsa business record process karna hai.

Agar 6 Pods same application code execute karte hain aur application mein work distribution nahi hai, toh duplicate processing ho sakti hai.

Work distribution ke liye application-level coordination chahiye.

Possible approaches:

- Database row claiming
- Queue-based distribution
- Partitioning
- Indexed Jobs

### Indexed Jobs

Job mein:

```yaml
spec:
  completions: 6
  parallelism: 2
  completionMode: Indexed
```

Indexed mode mein har completion ko unique index milta hai.

Application `JOB_COMPLETION_INDEX` environment variable ke through apna assigned index read kar sakti hai.

Example:

```yaml
containers:
  - name: worker
    image: busybox:1.36

    command:
      - sh
      - -c
      - |
        echo "Processing index: $JOB_COMPLETION_INDEX"
```

Isse application index ke basis par work divide kar sakti hai.

---

## 8. activeDeadlineSeconds — Maximum Runtime

Ek important problem:

Suppose Job ka container fail nahi ho raha aur success bhi nahi ho raha.

Woh indefinitely hang ho gaya.

`backoffLimit` is situation ko solve nahi karega, kyunki container failure report hi nahi kar raha.

Is problem ko control karne ke liye:

`activeDeadlineSeconds`

use hota hai.

### Example

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: deadline-job

spec:
  activeDeadlineSeconds: 20
  backoffLimit: 5

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: stuck-task
          image: busybox:1.36

          command:
            - sh
            - -c
            - |
              echo "Task started"
              sleep 300
              echo "Task completed"
```

Apply:

```bash
kubectl apply -f deadline-job.yaml
```

Watch:

```bash
kubectl get pods -w
```

Job details:

```bash
kubectl describe job deadline-job
```

Container 300 seconds sleep karna chahta hai, lekin Job ka active deadline 20 seconds hai.

Deadline exceed hone par Kubernetes Job ko failed mark karta hai aur associated running Pods terminate karne ki koshish karta hai.

### Backoff Limit vs Active Deadline

| Setting | Purpose |
|---|---|
| backoffLimit | Failed Pod attempts tolerate karna |
| activeDeadlineSeconds | Job ke total active runtime ki maximum limit |

Example:

- `backoffLimit: 5` = failure attempts ki limit.
- `activeDeadlineSeconds: 20` = Job ke liye maximum active duration 20 seconds.

**Production use:** Hung tasks ko indefinitely cluster resources consume karne se bachana.

---

## 9. ttlSecondsAfterFinished — Automatic Cleanup

Job complete ya fail hone ke baad Job object by default automatically disappear nahi hota.

Completed Jobs aur unke Pods cluster mein inspection ke liye available reh sakte hain.

Agar bahut saare Jobs create hote hain, toh old Job objects accumulate ho sakte hain.

Is problem ko solve karta hai:

`ttlSecondsAfterFinished`

### Example

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: ttl-job

spec:
  ttlSecondsAfterFinished: 30

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: quick-run
          image: busybox:1.36

          command:
            - sh
            - -c
            - |
              echo "Task started"
              sleep 5
              echo "Task completed"
```

Apply:

```bash
kubectl apply -f ttl-job.yaml
```

Check:

```bash
kubectl get jobs -w
```

Job complete hone ke approximately 30 seconds baad Kubernetes TTL controller Job aur uske dependent Pods ko delete kar sakta hai.

### Important

TTL countdown Job ke finish hone ke baad start hota hai, Job create hone ke baad nahi.

TTL cleanup asynchronous hota hai; exact second par deletion guarantee nahi hoti.

### activeDeadlineSeconds vs ttlSecondsAfterFinished

| Feature | activeDeadlineSeconds | ttlSecondsAfterFinished |
|---|---|---|
| Purpose | Maximum execution duration | Finished Job cleanup |
| Kab apply hota hai? | Job active hone par | Job finish hone ke baad |
| Protects against | Hung tasks | Old Job accumulation |
| Example | 20 seconds | 30 seconds |

Remember:

- Deadline = Task kitni der run kar sakta hai?
- TTL = Finish hone ke baad object kitni der retain karna hai?

---

## 10. Deployment vs DaemonSet vs Job vs CronJob

| Requirement | Controller |
|---|---|
| REST API continuously run karni hai | Deployment |
| Har eligible Node par logging agent run karna hai | DaemonSet |
| Database migration ek baar execute karni hai | Job |
| Har night backup execute karna hai | CronJob |
| 10,000 records process karne hain | Job with completions and parallelism |

Decision-making ke liye ye questions poochho:

1. Kya application continuously running rehni chahiye?
2. Kya har eligible Node par Pod chahiye?
3. Kya task ko successfully complete hona chahiye?
4. Kya task schedule ke according repeat hona chahiye?

In answers ke basis par correct controller select karo.

---

# PART 2 — CRONJOBS

## 11. What Is a Kubernetes CronJob?

CronJob ek Kubernetes controller hai jo defined schedule ke according Job objects create karta hai.

CronJob directly Pod create nahi karta.

Uski hierarchy:

```text
CronJob
   |
   v
  Job
   |
   v
  Pod
   |
   v
Container
   |
   v
Actual Task
```

Responsibilities:

| Resource | Responsibility |
|---|---|
| CronJob | Schedule maintain karna |
| Job | Task completion aur retry manage karna |
| Pod | Execution environment |
| Container | Actual task execute karna |

### Real-world examples

- Daily database backup
- Nightly sales report
- Old records cleanup
- Payment reconciliation
- Daily data synchronization
- Scheduled image processing

Simple definition:

**CronJob = Job + Schedule**

---

## 12. First CronJob Manifest

CronJob bhi `batch/v1` API group use karta hai.

Verify:

```bash
kubectl api-resources | grep -i cronjob
```

### Manifest

File: `cronjob.yaml`

```yaml
apiVersion: batch/v1

kind: CronJob

metadata:
  name: hello-cron

spec:
  schedule: "* * * * *"

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never

          containers:
            - name: hello-cron
              image: busybox:1.36

              command:
                - sh
                - -c
                - |
                  echo "CronJob started"
                  date
                  echo "Running task"
                  sleep 10
                  echo "Task completed"
```

### YAML Structure

**1. API Version**

```yaml
apiVersion: batch/v1
```

**2. Kind**

```yaml
kind: CronJob
```

**3. Metadata**

```yaml
metadata:
  name: hello-cron
```

**4. Schedule**

```yaml
schedule: "* * * * *"
```

Iska meaning hai har minute Job create karne ka schedule.

**5. Job Template**

```yaml
jobTemplate:
  spec:
```

CronJob ka direct responsibility Job create karna hai.

Isliye `jobTemplate` define hota hai.

**6. Pod Template**

```yaml
template:
  spec:
```

Job ke andar Pod template define hota hai.

**7. Container**

Container ke andar actual commands execute hoti hain.

### Apply

```bash
kubectl apply -f cronjob.yaml
```

Verify:

```bash
kubectl get cronjobs
```

Jobs:

```bash
kubectl get jobs
```

Pods:

```bash
kubectl get pods
```

Logs:

```bash
kubectl logs job/<generated-job-name>
```

### CronJob Troubleshooting Hierarchy

```text
CronJob
   |
   v
Job
   |
   v
Pod
   |
   v
Logs
```

- Schedule execute nahi ho raha? CronJob inspect karo.
- Job create ho raha hai lekin fail hai? Job inspect karo.
- Pod fail ho raha hai? Pod describe aur logs check karo.

---

## 13. Cron Expression Syntax

Cron expression mein generally five fields hoti hain:

```text
* * * * *
| | | | |
| | | | +---- Day of Week
| | | +------ Month
| | +-------- Day of Month
| +---------- Hour
+------------ Minute
```

| Field | Allowed values |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of Month | 1–31 |
| Month | 1–12 |
| Day of Week | 0–6 (Sunday–Saturday in standard cron notation) |

### Common Examples

| Cron expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour |
| `0 2 * * *` | Every day at 2 AM |
| `30 2 * * *` | Every day at 2:30 AM |
| `0 2 * * 1` | Every Monday at 2 AM |
| `0 0 1 * *` | Every month's first day at midnight |
| `0 9 * * 1-5` | Monday to Friday at 9 AM |

Cron expressions ko blindly memorize karne ki zarurat nahi hai. Requirement ko expression mein correctly translate karna important hai.

### Time Zone

Production mein time zone explicitly define karna better hai.

Example:

```yaml
spec:
  schedule: "0 2 * * *"
  timeZone: "Asia/Kolkata"
```

Iska meaning: har din India time ke according 2 AM.

`timeZone` field Kubernetes v1.27 se stable hai. Apne cluster version ko verify karna chahiye.

```bash
kubectl version
```

Agar timeZone explicitly define nahi hai, toh schedule controller manager ke local time zone ke according interpret hota hai.

**Production mistake:** India mein 2 AM backup chahiye, lekin cluster UTC mein configured hai. Agar time zone consider nahi kiya, backup wrong time par execute ho sakta hai.

---

## 14. concurrencyPolicy — Overlapping Jobs

Suppose:

- Backup har 1 hour mein schedule hai.
- Ek backup complete hone mein 90 minutes lagte hain.

Ab next schedule aane par previous Job abhi running hai.

Kubernetes ko decide karna hoga ki kya karna hai.

Is decision ko control karta hai:

`concurrencyPolicy`

Three possible values:

### A. Allow

```yaml
spec:
  concurrencyPolicy: Allow
```

New Job ko start hone deta hai, even if previous Job is still running.

Multiple Jobs concurrently execute ho sakte hain.

Ye default behavior hai.

Use case: Jab har execution independent ho aur overlap safe ho.

### B. Forbid

```yaml
spec:
  concurrencyPolicy: Forbid
```

Agar previous Job abhi active hai, toh next scheduled execution skip ho jayega.

Previous Job ko terminate nahi karta.

Use case: Database backup ya reconciliation task jahan overlapping executions harmful ho sakte hain.

### C. Replace

```yaml
spec:
  concurrencyPolicy: Replace
```

Previous active Job ko terminate karne ki koshish karta hai aur new scheduled Job create karta hai.

Use case: Jab latest execution important ho aur previous execution ko replace karna acceptable ho.

### Comparison

| Policy | Previous Job | New Schedule |
|---|---|---|
| Allow | Continue | New Job starts |
| Forbid | Continue | New execution skipped |
| Replace | Terminate | New Job starts |

### Important

`concurrencyPolicy` same CronJob ke Jobs ke overlap ko control karta hai. Ye different CronJobs ke beech global lock nahi hai.

Replace policy use karte waqt ensure karo ki task termination safely handle kar sakta ho.

---

## 15. startingDeadlineSeconds — Missed Schedule Handling

Ek useful production setting jo schedule reliability ke liye important hai:

```yaml
spec:
  startingDeadlineSeconds: 60
```

Suppose scheduled time par controller Job create nahi kar paya.

Agar missed schedule ko is deadline ke andar catch up kiya ja sakta hai, toh controller usse start karne ki koshish kar sakta hai.

Deadline exceed hone par missed execution skip ho sakti hai.

Ye `activeDeadlineSeconds` se different hai:

- `startingDeadlineSeconds` = Scheduled Job kitni der late start ho sakta hai?
- `activeDeadlineSeconds` = Start hone ke baad Job maximum kitni der active reh sakta hai?

---

## 16. Successful and Failed Job History Limits

CronJob agar har minute execute hota hai, toh months mein bahut saare Job objects create ho sakte hain.

History limits old Job objects ko clean karne mein help karti hain.

Example:

```yaml
spec:
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
```

Meaning:

- Maximum 3 successful Jobs retain karne hain.
- Maximum 1 failed Job retain karna hai.

Default values normally:

- Successful history: 3
- Failed history: 1

Ye Job history retention ko control karta hai, independent Job TTL cleanup ka replacement nahi hai.

---

## 17. Suspend — Temporarily Stop Scheduling

Maintenance window mein humein new scheduled Jobs create nahi karne.

Iske liye:

```yaml
spec:
  suspend: true
```

Meaning:

CronJob temporarily new scheduled executions suspend karega.

Resume:

```yaml
spec:
  suspend: false
```

### Important Difference

Suspend karne se already running Job automatically stop nahi hota.

Agar running Job bhi stop karna hai toh us Job ko separately handle/delete karna padega.

Suspended period ke missed schedules ko resume karne par catch-up karne ki koshish ho sakti hai, depending on starting deadline and missed-schedule rules. Isliye production maintenance mein is behavior ko plan karna zaroori hai.

---

## 18. Production-Ready CronJob Example

Daily sales report generate karne ka example:

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: daily-sales-report

spec:
  schedule: "0 2 * * *"
  timeZone: "Asia/Kolkata"

  concurrencyPolicy: Forbid

  startingDeadlineSeconds: 300

  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2

  jobTemplate:
    spec:
      backoffLimit: 3
      activeDeadlineSeconds: 900
      ttlSecondsAfterFinished: 3600

      template:
        spec:
          restartPolicy: Never

          containers:
            - name: sales-report
              image: busybox:1.36

              command:
                - sh
                - -c
                - |
                  echo "Generating daily sales report"
                  date
                  sleep 10
                  echo "Report generated successfully"
```

### Is configuration ka meaning

| Setting | Meaning |
|---|---|
| schedule | Daily 2 AM |
| timeZone | Asia/Kolkata |
| concurrencyPolicy | Previous Job active ho toh next skip |
| startingDeadlineSeconds | 300 seconds late-start window |
| successfulJobsHistoryLimit | 3 successful Jobs retain |
| failedJobsHistoryLimit | 2 failed Jobs retain |
| backoffLimit | Failure retry policy |
| activeDeadlineSeconds | Maximum 900 seconds active runtime |
| ttlSecondsAfterFinished | Finish ke 3600 seconds baad cleanup |

Note: Ye learning/demo configuration hai. Real production mein BusyBox ki jagah application ki versioned image, resource requests/limits, security settings aur proper monitoring configure karna chahiye.

---

## 19. Real-World Production Examples

### Example 1: E-commerce Daily Operations

Ek e-commerce application mein:

| Task | Kubernetes Resource |
|---|---|
| REST API | Deployment |
| Logging agent | DaemonSet |
| Daily sales report | CronJob |
| Old records cleanup | CronJob |
| One-time schema migration | Job |
| Payment reconciliation | Job/CronJob |

### Example 2: Image Processing

Suppose catalog import ke baad 10,000 product images resize karni hain.

```yaml
spec:
  completions: 10000
  parallelism: 20
```

Meaning:

- Total 10,000 successful work units.
- Maximum 20 active workers.

Application ko har worker ke liye unique work assignment manage karna hoga.

### Example 3: Database Migration

New application version deploy karne se pehle schema migration run karni hai.

Job use karenge.

Production concerns:

- Migration idempotent ho.
- Database connectivity verify ho.
- Retry safe ho.
- Active deadline configured ho.
- Migration complete hone ke baad application rollout proceed kare.
- Concurrent migrations prevent karne ke liye locking/coordination ho.

---

## 20. Common Mistakes

1. **One-time task ke liye Deployment use karna**

   Deployment completed container ke replacement Pods create karta rahega.

2. **Job mein restartPolicy galat define karna**

   Job Pod ke liye `Never` ya `OnFailure` allowed hai, `Always` nahi.

3. **Completions aur parallelism confuse karna**

   Completions total successful work hai; parallelism concurrent work hai.

4. **CronJob ko directly Pod creator samajhna**

   Correct hierarchy: CronJob → Job → Pod → Container.

5. **Concurrency policy ignore karna**

   Long-running scheduled tasks overlap karke database ya downstream services ko overload kar sakte hain.

6. **Backoff limit ko retry safety samajhna**

   Kubernetes retry karega, lekin application ka task idempotent hona chahiye.

7. **activeDeadlineSeconds configure na karna**

   Hung task unnecessarily resources occupy kar sakta hai.

8. **Unlimited Job history**

   History limits aur TTL policy use karo.

9. **Time zone ignore karna**

   Business schedule aur cluster time zone different ho sakte hain.

10. **CronJob ko exactly-once scheduler samajhna**

    CronJob scheduling approximate hoti hai. Rare conditions mein duplicate ya missed Job creation possible hai. Business processing ko idempotent design karo.

11. **Suspend ko running Job cancellation samajhna**

    Suspend future scheduling control karta hai; existing running Job ko automatically terminate nahi karta.

---

## 21. Troubleshooting Cheat Sheet

### CronJob check

```bash
kubectl get cronjobs
kubectl describe cronjob <cronjob-name>
```

### Jobs check

```bash
kubectl get jobs
kubectl describe job <job-name>
```

### Pods check

```bash
kubectl get pods
kubectl describe pod <pod-name>
```

### Logs check

```bash
kubectl logs <pod-name>
```

### Job ke through logs

```bash
kubectl logs job/<job-name>
```

### Events check

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

### YAML validate / inspect

```bash
kubectl get job <job-name> -o yaml
kubectl get cronjob <cronjob-name> -o yaml
```

### Cleanup

```bash
kubectl delete job <job-name>
kubectl delete cronjob <cronjob-name>
```

---

## 22. Interview Questions & Answers

**Q1. Why should we not use Deployment for one-time tasks?**

Deployment maintains the desired number of running Pods. If a container exits after completing a task, the Deployment's ReplicaSet creates a replacement Pod. Jobs are designed for completion-oriented workloads.

**Q2. What is the difference between Job and CronJob?**

A Job runs a task until its required successful completions are achieved. A CronJob creates Jobs according to a defined schedule.

**Q3. What is backoffLimit?**

It specifies the number of failed Pod attempts tolerated by a Job before it is marked as failed.

**Q4. What is the difference between completions and parallelism?**

Completions defines the total number of successful work units required. Parallelism defines the maximum number of Pods that can execute concurrently.

**Q5. Which restart policies are allowed for Job Pods?**

`Never` and `OnFailure`.

**Q6. What is activeDeadlineSeconds?**

It defines the maximum active duration of a Job. Once exceeded, Kubernetes marks the Job as failed and terminates its active Pods.

**Q7. What is ttlSecondsAfterFinished?**

It enables automatic cleanup of a finished Job and its dependent Pods after the specified duration.

**Q8. What is concurrencyPolicy?**

It controls how a CronJob handles a new scheduled execution while a previous Job is still active. Values are Allow, Forbid and Replace.

**Q9. Does suspend stop an already running Job?**

No. It suspends future scheduling. Existing Jobs continue unless separately stopped.

**Q10. How do you troubleshoot a CronJob?**

Inspect CronJob first, then its Jobs, then Pods, logs and events.

**Q11. Why is idempotency important for Jobs?**

A Job can retry after partial execution. Idempotency prevents duplicate side effects or inconsistent results when the same task executes again.

**Q12. What is the difference between activeDeadlineSeconds and startingDeadlineSeconds?**

`activeDeadlineSeconds` limits Job runtime after it starts. `startingDeadlineSeconds` controls how late a missed scheduled execution may still be started.

---

## 23. Practical Checklist

### Job

- [ ] Create a basic Job.
- [ ] Verify successful completion.
- [ ] Inspect Job and Pod logs.
- [ ] Create a failing Job.
- [ ] Understand backoffLimit.
- [ ] Configure completions.
- [ ] Configure parallelism.
- [ ] Understand Indexed Jobs.
- [ ] Test activeDeadlineSeconds.
- [ ] Test ttlSecondsAfterFinished.

### CronJob

- [ ] Create a CronJob.
- [ ] Observe generated Jobs.
- [ ] Observe generated Pods.
- [ ] Understand five-field Cron syntax.
- [ ] Configure Asia/Kolkata time zone.
- [ ] Understand Allow policy.
- [ ] Test Forbid policy.
- [ ] Understand Replace policy.
- [ ] Configure startingDeadlineSeconds.
- [ ] Configure history limits.
- [ ] Test suspend and resume.
- [ ] Inspect CronJob → Job → Pod hierarchy.

---

## 24. Final Mental Model

| Controller | Question it answers |
|---|---|
| Deployment | Is my application running? |
| ReplicaSet | Do I have the required number of Pods? |
| DaemonSet | Does every eligible Node have its required Pod? |
| Job | Has my task completed successfully? |
| CronJob | Is it time to create the next Job? |

Important terms:

- **Completions:** Total successful work required.
- **Parallelism:** Maximum concurrent work.
- **Backoff Limit:** Failed Pod attempts tolerated.
- **Active Deadline:** Maximum active Job duration.
- **TTL:** Cleanup delay after Job completion.
- **Concurrency Policy:** How overlapping scheduled Jobs are handled.
- **Suspend:** Pause future CronJob scheduling.
- **History Limits:** How many completed/failed Jobs to retain.

### Most Important Production Principle

Kubernetes controllers manage workload lifecycle, but application correctness is still our responsibility.

A production Job should be:

- Idempotent
- Retry-safe
- Observable
- Time-bounded
- Resource-aware
- Safe under concurrent execution

**Final takeaway: Controller ko workload ke lifecycle ke according choose karo, sirf YAML dekhkar nahi.**

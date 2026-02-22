# Kubernetes Beginner Learning Project

A hands-on project to learn Kubernetes from scratch. Work through each phase sequentially — each builds on the previous. Take your time and make sure you understand each concept before moving on.

## What is Kubernetes?

Kubernetes (K8s) is a container orchestration platform. It helps you:
- Run containers across multiple machines
- Automatically restart failed containers
- Scale your applications up and down
- Route network traffic to your containers

## Prerequisites

- Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Kubernetes) OR [minikube](https://minikube.sigs.k8s.io/)
- Install [kubectl](https://kubernetes.io/docs/tasks/tools/) - the command-line tool for Kubernetes
- Basic familiarity with the command line
- (Helpful) Understanding of what containers/Docker are

## Setup

**Option A: Docker Desktop (Recommended for beginners)**
1. Open Docker Desktop → Settings → Kubernetes → Enable Kubernetes
2. Wait for the green light indicating Kubernetes is running

**Option B: minikube**
```bash
minikube start
```

Verify your setup works:
```bash
kubectl cluster-info
kubectl get nodes
```

You should see your cluster information and at least one node in "Ready" state.

---

## Phase 0: Understanding the Basics

**Goal:** Learn the fundamental Kubernetes concepts and commands before deploying anything.

### Key Concepts

| Concept | What It Is | Real-World Analogy |
|---------|-----------|-------------------|
| **Pod** | The smallest deployable unit. Usually runs one container. | A single worker doing a job |
| **Deployment** | Manages Pods. Ensures the right number are running. | A manager who hires/fires workers to meet demand |
| **Service** | A stable network endpoint to access Pods | A reception desk that routes calls to available workers |
| **Namespace** | A way to organize resources (like folders) | Different departments in a company |

### Essential Commands to Learn First

```bash
# See what's running
kubectl get pods                    # List all pods
kubectl get deployments             # List all deployments
kubectl get services                # List all services
kubectl get all                     # List everything

# Get more details
kubectl describe pod <pod-name>     # Detailed info about a pod
kubectl logs <pod-name>             # See container logs

# The -n flag specifies namespace (default is "default")
kubectl get pods -n kube-system     # See system pods
```

### Practice Exercise

Run these commands to explore your fresh cluster:
```bash
kubectl get namespaces              # See all namespaces
kubectl get pods -n kube-system     # See the system components running
```

---

## Phase 1: Your First Deployment

**Goal:** Deploy a simple web application and access it.

### What You'll Learn
- How to create a Deployment
- How to create a Service to access your app
- How Pods and Deployments relate

### Tasks

**Step 1: Create your first Deployment**

Create a file called `my-first-app.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-world
spec:
  replicas: 2                      # Run 2 copies of our app
  selector:
    matchLabels:
      app: hello-world
  template:
    metadata:
      labels:
        app: hello-world
    spec:
      containers:
      - name: hello
        image: hashicorp/http-echo
        args:
        - "-text=Hello from Kubernetes!"
        ports:
        - containerPort: 5678
```

Apply it:
```bash
kubectl apply -f my-first-app.yaml
```

**Step 2: Watch your pods come up**
```bash
kubectl get pods -w                 # -w means "watch" - updates live
# Press Ctrl+C to stop watching
```

**Step 3: Create a Service to access your app**

Add to a new file `my-first-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-service
spec:
  type: NodePort                    # Makes it accessible from outside
  selector:
    app: hello-world                # Routes to pods with this label
  ports:
  - port: 80
    targetPort: 5678
```

Apply it:
```bash
kubectl apply -f my-first-service.yaml
```

**Step 4: Access your application**

For minikube:
```bash
minikube service hello-service
```

For Docker Desktop:
```bash
kubectl get service hello-service   # Note the NodePort (30000-32767 range)
# Access via http://localhost:<NodePort>
```

### Verification

- [ ] Run `kubectl get deployments` - you should see `hello-world` with 2/2 ready
- [ ] Run `kubectl get pods` - you should see 2 pods running
- [ ] Run `kubectl get services` - you should see `hello-service`
- [ ] Access your app in a browser and see "Hello from Kubernetes!"

### Experiment!

Try these to build understanding:
```bash
kubectl delete pod <one-of-your-pod-names>   # Watch a new one appear!
kubectl scale deployment hello-world --replicas=4   # Scale up
kubectl get pods                                      # See 4 pods now
```

---

## Phase 2: Configuration and Secrets

**Goal:** Learn how to configure applications and manage sensitive data.

### What You'll Learn
- ConfigMaps for non-sensitive configuration
- Secrets for sensitive data (passwords, API keys)
- Environment variables in containers

### Tasks

**Step 1: Create a ConfigMap**

ConfigMaps store configuration data:
```yaml
# config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: "blue"
  APP_MODE: "production"
```

**Step 2: Create a Secret**

Secrets store sensitive data (base64 encoded):
```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:                         # stringData auto-encodes to base64
  DB_PASSWORD: "mysecretpassword"
```

**Step 3: Use them in a Deployment**

Update your deployment to use these:
```yaml
spec:
  containers:
  - name: hello
    image: hashicorp/http-echo
    env:
    - name: APP_COLOR
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_COLOR
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: DB_PASSWORD
```

### Verification

```bash
kubectl exec -it <pod-name> -- sh
echo $APP_COLOR                     # Should print "blue"
echo $DB_PASSWORD                   # Should print "mysecretpassword"
exit
```

---

## Phase 3: Multi-Container Applications

**Goal:** Deploy a backend API that talks to a database.

### What You'll Learn
- How Services enable communication between apps
- Internal DNS in Kubernetes
- ClusterIP vs NodePort services

### Tasks

**Step 1: Create the namespace (if not already done)**
```bash
kubectl create namespace learning-app
```

**Step 2: Deploy Redis**

Create `redis-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: learning-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
```

**Step 3: Create Redis Service**

Create `redis-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: learning-app
spec:
  type: ClusterIP              # Internal only - no external access
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379
```

Apply both:
```bash
kubectl apply -f redis-deployment.yaml
kubectl apply -f redis-service.yaml
```

**Step 4: Create a Debug Pod to test connectivity**

Create `debug-pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-pod
  namespace: learning-app
spec:
  containers:
  - name: debug
    image: redis:7-alpine
    command: ["sleep", "3600"]
```

Apply it:
```bash
kubectl apply -f debug-pod.yaml
```

**Step 5: Test Internal DNS**

Exec into the debug pod:
```bash
kubectl exec -it debug-pod -n learning-app -- sh
```

Inside the pod, try these DNS formats:
```bash
# Ping using short name (same namespace)
ping -c 2 redis

# Ping using namespace-qualified name
ping -c 2 redis.learning-app

# Ping using full DNS name
ping -c 2 redis.learning-app.svc.cluster.local

# Connect to Redis and test it works
redis-cli -h redis ping              # Should return "PONG"
redis-cli -h redis set mykey "hello"
redis-cli -h redis get mykey         # Should return "hello"
exit
```

### Key Concept: Internal DNS

When you create a Service, Kubernetes automatically creates DNS entries:

| DNS Format | Example | When to Use |
|------------|---------|-------------|
| `<service>` | `redis` | Same namespace |
| `<service>.<namespace>` | `redis.learning-app` | Cross-namespace |
| `<service>.<namespace>.svc.cluster.local` | Full FQDN | Explicit/debugging |

### Verification

- [ ] Redis pod is Running: `kubectl get pods -n learning-app`
- [ ] Redis service exists with ClusterIP: `kubectl get svc -n learning-app`
- [ ] Debug pod can ping `redis` by name
- [ ] `redis-cli -h redis ping` returns "PONG"
- [ ] Can set and get values in Redis

### Cleanup (Optional)
```bash
kubectl delete pod debug-pod -n learning-app
```

---

## Phase 4: Health Checks (Probes)

**Goal:** Learn how Kubernetes monitors your application's health by adding probes to your Redis and learning-app deployments.

### What You'll Learn
- Liveness probes: Is my app alive? (restart if not)
- Readiness probes: Is my app ready to receive traffic? (don't send traffic if not)
- Startup probes: Has my app finished starting? (liveness/readiness don't run until this passes)

### Why This Matters
- Without probes, Kubernetes can't tell if your app is actually working
- A container can be "running" but the app inside could be stuck or crashed
- Readiness probes prevent traffic from being sent to unhealthy pods

### Probe Types

| Probe | Purpose | What Happens on Failure |
|-------|---------|-------------------------|
| **livenessProbe** | Is the container alive? | Container gets restarted |
| **readinessProbe** | Is it ready for traffic? | Removed from Service endpoints |
| **startupProbe** | Has it finished starting? | Liveness/readiness don't run until this passes |

### Probe Methods

| Method | Use Case | Example |
|--------|----------|---------|
| `httpGet` | Web apps with HTTP endpoints | `path: /health, port: 8080` |
| `tcpSocket` | Apps that listen on a port | `port: 6379` |
| `exec` | Run a command inside the container | `command: ["redis-cli", "ping"]` |

### Tasks

**Step 1: Add probes to Redis deployment**

Update `k8s/redis/redis-deployment.yaml` to add health probes:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:8-alpine
          ports:
            - containerPort: 6379
          # Health Probes
          livenessProbe:
            tcpSocket:
              port: 6379
            initialDelaySeconds: 5
            periodSeconds: 10
          readinessProbe:
            exec:
              command:
                - redis-cli
                - ping
            initialDelaySeconds: 5
            periodSeconds: 5
```

**Why these probes for Redis:**
- `livenessProbe` (tcpSocket): Checks if Redis port is accepting connections
- `readinessProbe` (exec): Runs `redis-cli ping` to verify Redis actually responds with "PONG"

Apply the changes:
```bash
kubectl delete deployment redis-deployment -n learning-app
kubectl apply -f k8s/redis/redis-deployment.yaml -n learning-app
```

**Step 2: Add probes to Learning-app deployment**

Update `k8s/learning-app-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: learning-app
  namespace: learning-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: learning-app
  template:
    metadata:
      labels:
        app: learning-app
    spec:
      containers:
      - name: httpecho
        image: hashicorp/http-echo
        env:
        - name: APP_COLOR
          valueFrom:
            configMapKeyRef:
              name: learning-app-config
              key: APP_COLOR
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: learning-app-secret
              key: DB_PASSWORD
        args:
        - "-text=Hello from the Learning k8s app! v2"
        ports:
        - containerPort: 5678
        # Health Probes
        livenessProbe:
          httpGet:
            path: /
            port: 5678
          initialDelaySeconds: 3
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 5678
          initialDelaySeconds: 3
          periodSeconds: 5
```

**Why these probes for http-echo:**
- Both use `httpGet` because http-echo responds with HTTP 200 OK on any path
- The app is simple and starts quickly, so short `initialDelaySeconds`

Apply the changes:
```bash
kubectl apply -f k8s/learning-app-deployment.yaml
```

### Probe Configuration Reference

| Setting | Meaning | Default |
|---------|---------|---------|
| `initialDelaySeconds` | Wait this long before first probe | 0 |
| `periodSeconds` | Run probe every N seconds | 10 |
| `timeoutSeconds` | Probe fails if no response in N seconds | 1 |
| `failureThreshold` | How many failures before taking action | 3 |
| `successThreshold` | How many successes to be considered healthy | 1 |

### Verification

Check that probes are configured:
```bash
# For Redis
kubectl describe pod -l app=redis -n learning-app | grep -A10 "Liveness\|Readiness"

# For learning-app
kubectl describe pod -l app=learning-app -n learning-app | grep -A10 "Liveness\|Readiness"
```

You should see output like:
```
Liveness:       tcp-socket :6379 delay=5s timeout=1s period=10s #success=1 #failure=3
Readiness:      exec [redis-cli ping] delay=5s timeout=1s period=5s #success=1 #failure=3
```

### Learning Experiments

**Experiment 1: Watch liveness restart a stuck container**

Make Redis unresponsive and watch the liveness probe restart it:
```bash
# In one terminal, watch the pods
watch kubectl get pods -n learning-app

# In another terminal, make Redis sleep (unresponsive)
kubectl exec -it <redis-pod-name> -n learning-app -- redis-cli DEBUG SLEEP 60

# Watch the pod restart count increase after ~30 seconds (3 failures × 10s period)
```

**Experiment 2: Watch readiness remove pod from endpoints**

```bash
# In one terminal, watch endpoints
kubectl get endpoints redis-service -n learning-app -w

# The endpoint should disappear when readiness fails, then reappear when healthy
```

**Experiment 3: Break the probes intentionally**

1. Change the Redis readiness probe to check wrong port: `port: 9999`
2. Apply and watch: `kubectl get pods -n learning-app -w`
3. Check events: `kubectl describe pod <pod-name> -n learning-app`
4. Notice the pod stays Running but isn't Ready (0/1)

### Checklist

- [ ] Redis deployment has livenessProbe (tcpSocket) and readinessProbe (exec)
- [ ] Learning-app deployment has livenessProbe and readinessProbe (httpGet)
- [ ] `kubectl describe pod` shows probe configuration
- [ ] Understand what happens when each probe type fails

---

## Phase 5: Resource Management

**Goal:** Learn how to allocate CPU and memory to your containers.

### What You'll Learn
- Resource requests: minimum resources guaranteed to your container
- Resource limits: maximum resources your container can use
- What happens when containers exceed their limits
- Why this matters for scheduling and cluster stability

### Key Concepts

**Requests vs Limits — the apartment analogy:**
- **Requests** = the minimum apartment size guaranteed to you in the lease. The scheduler uses this to decide which node (building) has enough room.
- **Limits** = the maximum space you're allowed to use. If you exceed it, you get evicted.

| | Requests | Limits |
|---|---------|--------|
| **Purpose** | Scheduling — where does this pod fit? | Protection — don't let one pod starve others |
| **CPU** | Guaranteed minimum CPU time | Throttled if exceeded (slowed down) |
| **Memory** | Guaranteed minimum memory | **OOMKilled** if exceeded (pod is killed!) |

**Important difference:** Exceeding CPU limits just slows you down. Exceeding memory limits **kills your container**.

### Understanding Resource Units

**CPU:**
| Value | Meaning | Analogy |
|-------|---------|---------|
| `1` | 1 full CPU core | 100% of one core |
| `500m` | 500 millicores = 0.5 CPU | Half a core |
| `100m` | 100 millicores = 0.1 CPU | 10% of a core |
| `250m` | 250 millicores = 0.25 CPU | Quarter of a core |

**Memory:**
| Value | Meaning |
|-------|---------|
| `64Mi` | 64 mebibytes (~67 MB) |
| `128Mi` | 128 mebibytes (~134 MB) |
| `1Gi` | 1 gibibyte (~1.07 GB) |

> `Mi` = mebibytes (base 2, what computers actually use). `M` = megabytes (base 10). Stick with `Mi` and `Gi`.

### Tasks

**Step 1: Add resources to Redis deployment**

Update `k8s/redis/redis-deployment.yaml` — add the `resources` block:
```yaml
      containers:
        - name: redis
          image: redis:8-alpine
          ports:
            - containerPort: 6379
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "200m"
```

Apply:
```bash
kubectl apply -f k8s/redis/redis-deployment.yaml -n learning-app
```

**Step 2: Add resources to learning-app deployment**

Update `k8s/learning-app-deployment.yaml` — add the `resources` block:
```yaml
      containers:
      - name: httpecho
        image: hashicorp/http-echo
        ports:
        - containerPort: 5678
        resources:
          requests:
            memory: "32Mi"
            cpu: "25m"
          limits:
            memory: "64Mi"
            cpu: "100m"
```

Apply:
```bash
kubectl apply -f k8s/learning-app-deployment.yaml
```

**Step 3: Enable metrics-server (needed for `kubectl top`)**

```bash
# minikube
minikube addons enable metrics-server

# Wait a minute for metrics to start collecting, then:
kubectl top pods -n learning-app
```

### Verification

```bash
# See resource requests/limits in pod spec
kubectl describe pod -l app=redis -n learning-app | grep -A6 "Limits\|Requests"

# See actual real-time usage (needs metrics-server)
kubectl top pods -n learning-app

# See node-level resource usage
kubectl top nodes
```

You should see output like:
```
NAME                          CPU(cores)   MEMORY(bytes)
redis-deployment-xxx          2m           7Mi
learning-app-xxx              1m           3Mi
```

### What Happens Without Resources?

| Scenario | What Goes Wrong |
|----------|----------------|
| No requests | Scheduler can overload a node — too many pods, everything is slow |
| No limits | One runaway pod can consume all memory and crash the entire node |
| Requests too high | Pods stay `Pending` — Kubernetes can't find a node with enough room |
| Limits too low | Pods get OOMKilled or CPU-throttled constantly |

### Learning Experiment: Trigger an OOMKill

> **Gotcha:** Setting the memory limit *too* low (e.g. `1Mi` or `2Mi`) will prevent the
> container from starting at all. The container sandbox itself needs memory to initialize,
> and Docker/minikube enforces a **minimum of 6MB**. If the limit is below that threshold
> you'll see `FailedCreatePodSandBox` with "container init was OOM-killed (memory limit
> too low?)" instead of the expected `OOMKilled` pod status. The pod will be stuck in
> `ContainerCreating` forever — it never reaches `CrashLoopBackOff`.

**Step 1: Set a limit that lets Redis start but not survive under load**

Use `20Mi` — enough for the Redis process to start, but not enough once you push data:
```yaml
          resources:
            requests:
              memory: "10Mi"
              cpu: "50m"
            limits:
              memory: "20Mi"   # Redis starts fine but OOMs when you fill it with data
              cpu: "200m"
```

Apply and wait for the pod to be `Running`:
```bash
kubectl apply -f k8s/redis/redis-deployment.yaml -n learning-app
kubectl get pods -n learning-app -w
```

**Step 2: Fill Redis with data until it OOMs**

Once the pod is Running, flood it with keys (~1 KB each):
```bash
kubectl exec -it <redis-pod-name> -n learning-app -- sh -c \
  'for i in $(seq 1 100000); do redis-cli SET "key$i" "$(head -c 1000 /dev/urandom | base64)"; done'
```

After ~15,000 keys Redis will exceed 20Mi and the kernel will kill it.

**Step 3: Observe the OOMKill**

Watch pods in another terminal:
```bash
kubectl get pods -n learning-app -w
```

You'll see:
```
redis-xxx   0/1   OOMKilled          0   45s
redis-xxx   0/1   CrashLoopBackOff   1   60s
```

Check the details:
```bash
kubectl describe pod -l app=redis -n learning-app | grep -A3 "Last State"
```

You should see `Reason: OOMKilled` and `Exit Code: 137` (128 + signal 9 = SIGKILL from the OOM killer).

**Don't forget to restore the proper limits afterward:**
```yaml
          resources:
            requests:
              memory: "64Mi"
              cpu: "50m"
            limits:
              memory: "128Mi"
              cpu: "200m"
```

### Checklist

- [ ] Redis deployment has resource requests and limits
- [ ] Learning-app deployment has resource requests and limits
- [ ] `kubectl describe pod` shows Limits and Requests sections
- [ ] `kubectl top pods -n learning-app` shows actual usage
- [ ] Understand the difference: CPU exceeded = throttled, Memory exceeded = killed

---

## Phase 6: Autoscaling (Optional - Intermediate)

**Goal:** Make your application scale automatically based on load.

### What You'll Learn
- HorizontalPodAutoscaler (HPA): automatically add/remove pod replicas
- How Kubernetes decides when to scale up or down
- The relationship between resource requests and autoscaling
- How to generate load and watch scaling in action

### Key Concept: How HPA Works

```
                  ┌─────────────────┐
                  │  metrics-server  │  ← collects CPU/memory from all pods
                  └────────┬────────┘
                           │
                  ┌────────▼────────┐
                  │       HPA       │  ← checks metrics every 15s (default)
                  └────────┬────────┘
                           │
            ┌──────────────┼──────────────┐
            ▼              ▼              ▼
    "CPU at 80%?"   "Above target?"  "Scale needed?"
            │              │              │
            └──────────────┼──────────────┘
                           ▼
                  Adjust replica count
                  on the Deployment
```

**The formula** (simplified):
```
desiredReplicas = currentReplicas × (currentCPU / targetCPU)
```

Example: 2 replicas at 80% CPU, target is 50%:
```
desiredReplicas = 2 × (80 / 50) = 3.2 → rounds up to 4
```

### Prerequisites

**1. metrics-server must be running** (you may have enabled this in Phase 5):
```bash
minikube addons enable metrics-server
```

**2. Your deployment MUST have resource requests defined.** HPA calculates percentage based on requests. Without requests, HPA can't compute utilization and will show `<unknown>`.

Verify your learning-app has requests:
```bash
kubectl describe deployment learning-app -n learning-app | grep -A4 "Requests"
```

If you see `cpu: "25m"` — you're good. If not, go back to Phase 5 and add them.

### Tasks

**Step 1: Create the HPA**

Create `k8s/learning-app-hpa.yaml`:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: learning-app-hpa
  namespace: learning-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: learning-app
  minReplicas: 2
  maxReplicas: 8
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50     # Scale up when average CPU > 50% of requests
```

Apply it:
```bash
kubectl apply -f k8s/learning-app-hpa.yaml
```

**Step 2: Verify HPA is working**

```bash
kubectl get hpa -n learning-app
```

You should see:
```
NAME               REFERENCE                TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
learning-app-hpa   Deployment/learning-app   4%/50%   2         8         2          30s
```

| Column | Meaning |
|--------|---------|
| `TARGETS` | `current% / target%` — current CPU usage vs your threshold |
| `MINPODS` | Never scale below this |
| `MAXPODS` | Never scale above this |
| `REPLICAS` | Current number of pods |

> If you see `<unknown>/50%` in TARGETS, wait 1-2 minutes for metrics-server to collect data. If it persists, your deployment is missing resource requests.

**Step 3: Generate load to trigger scale-up**

Open a **second terminal** and watch the HPA:
```bash
watch kubectl get hpa -n learning-app
```

Open a **third terminal** and watch pods:
```bash
kubectl get pods -n learning-app -w
```

In your **first terminal**, create a load-generator pod:
```bash
kubectl run load-generator -n learning-app --image=busybox --restart=Never -- \
  sh -c "while true; do wget -q -O- http://hello-service.learning-app.svc.cluster.local; done"
```

This pod continuously hits your learning-app service, driving up CPU usage.

**Step 4: Watch the scaling happen**

In your HPA watch terminal, you'll see TARGETS climb:
```
TARGETS   MINPODS   MAXPODS   REPLICAS
4%/50%    2         8         2          ← idle
32%/50%   2         8         2          ← load increasing
67%/50%   2         8         2          ← above target!
67%/50%   2         8         3          ← HPA scales up!
45%/50%   2         8         3          ← load spread across 3 pods
```

In your pods watch terminal:
```
learning-app-xxx   1/1   Running   0   5m
learning-app-xxx   1/1   Running   0   5m
learning-app-xxx   0/1   Pending   0   0s    ← new pod!
learning-app-xxx   1/1   Running   0   3s    ← ready
```

**Step 5: Stop the load and watch scale-down**

```bash
kubectl delete pod load-generator -n learning-app
```

Scale-down is **slow on purpose** (default cooldown: 5 minutes). This prevents flapping — rapidly scaling up and down. Be patient and keep watching.

After ~5 minutes:
```
TARGETS   MINPODS   MAXPODS   REPLICAS
0%/50%    2         8         3          ← load gone
0%/50%    2         8         2          ← scaled back to minimum
```

### HPA Configuration Reference

| Setting | Meaning | Default |
|---------|---------|---------|
| `minReplicas` | Floor — never go below this | 1 |
| `maxReplicas` | Ceiling — never go above this | (required) |
| `averageUtilization` | Target CPU % relative to requests | — |
| Scale-up cooldown | Wait before scaling up again | 0s (immediate) |
| Scale-down cooldown | Wait before scaling down | 5 minutes |

### Why Scale-Down Is Slow

HPA is **aggressive on scale-up** (respond to load fast) but **conservative on scale-down** (avoid flapping). You can customize this with the `behavior` field, but the defaults are sensible for most cases.

### Common HPA Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| `<unknown>/50%` in TARGETS | metrics-server not running or no resource requests | Enable metrics-server; add `resources.requests` to deployment |
| Never scales up | Target too high or load too low | Lower `averageUtilization` or generate more load |
| Scales up/down rapidly | Target too close to normal usage | Increase target % or add stabilization window |
| Stuck at maxReplicas | Sustained high load | Increase `maxReplicas` or optimize your app |

### Cleanup

```bash
# Remove load generator if still running
kubectl delete pod load-generator -n learning-app --ignore-not-found

# Keep HPA or remove it
kubectl delete -f k8s/learning-app-hpa.yaml   # optional
```

### Checklist

- [ ] HPA created: `kubectl get hpa -n learning-app` shows targets (not `<unknown>`)
- [ ] Generated load and saw replicas increase above minReplicas
- [ ] Stopped load and saw replicas decrease back to minReplicas (~5 min wait)
- [ ] Understand: HPA needs metrics-server + resource requests to work
- [ ] Understand: scale-up is fast, scale-down is intentionally slow

---

## Phase 7: Exposing Your App (Ingress)

**Goal:** Learn how to properly expose your application to the outside world using Ingress.

### What You'll Learn
- The difference between Service types (ClusterIP, NodePort, LoadBalancer, Ingress)
- Why Ingress is preferred for HTTP traffic
- How to set up an Ingress Controller
- Host-based and path-based routing
- How to debug Ingress issues

> **Heads up:** The Ingress API is **frozen** — it's stable and won't be removed, but Kubernetes is not adding new features to it. The Kubernetes project recommends [Gateway API](https://gateway-api.sigs.k8s.io/) for new projects. However, Ingress is still the right place to start learning: it's simpler, widely deployed, and covered by most tutorials and docs. Once you're comfortable with Ingress, Gateway API will be easy to pick up.

### Key Concept: How Traffic Reaches Your Pods

```
  Internet / Browser
         │
         ▼
┌─────────────────┐
│ Ingress Controller│  ← NGINX pod running in your cluster
│  (nginx pod)      │     Listens on ports 80/443
└────────┬─────────┘
         │ reads Ingress rules
         ▼
┌─────────────────┐
│  Ingress Rules   │  ← Your YAML: "hello.local → hello-service"
│                   │     "api.local → api-service"
└────────┬─────────┘
         │ routes to matching Service
         ▼
┌─────────────────┐
│    Service        │  ← ClusterIP service
└────────┬─────────┘
         │ load-balances across pods
         ▼
┌─────┐ ┌─────┐
│ Pod │ │ Pod │
└─────┘ └─────┘
```

**The Ingress Controller is just a pod** — it runs NGINX (or Traefik, HAProxy, etc.) and watches for Ingress resources. When you create an Ingress, the controller reads your rules and configures itself to route traffic accordingly.

> **Important limitation:** Ingress only handles **HTTP and HTTPS** traffic. If you need to expose TCP or UDP services (databases, gRPC, MQTT, etc.), use `NodePort` or `LoadBalancer` services instead.

### Service Types Comparison

| Type | Use Case | Access | Limitation |
|------|----------|--------|------------|
| `ClusterIP` | Internal only | Only within cluster | No external access |
| `NodePort` | Quick testing | `<NodeIP>:<30000-32767>` | Ugly ports, one service per port |
| `LoadBalancer` | Production (cloud) | External IP from cloud provider | Costs $$, one LB per service |
| **`Ingress`** | **Production (HTTP)** | **Domain-based routing** | **Needs an Ingress Controller** |

### Why Ingress Over NodePort?

You're currently using NodePort for `hello-service`. That works, but has problems:

| NodePort | Ingress |
|----------|---------|
| Random port like `:31245` | Standard ports `:80` / `:443` |
| One port per service | Multiple services on same port |
| No hostname routing | Route by hostname (`app.example.com`) |
| No path routing | Route by path (`/api`, `/web`) |
| No TLS termination | Built-in HTTPS support |

### Tasks

**Step 1: Enable the NGINX Ingress Controller**

```bash
# Enable on minikube
minikube addons enable ingress

# Wait for the controller to be ready (~1 minute)
kubectl get pods -n ingress-nginx -w
```

You should see:
```
NAME                                       READY   STATUS    RESTARTS   AGE
ingress-nginx-controller-xxx               1/1     Running   0          60s
```

> The Ingress Controller is itself a pod. It runs NGINX and watches for Ingress resources in all namespaces.

**Step 2: Create an Ingress for learning-app**

Create `k8s/learning-app-ingress.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: learning-app-ingress
  namespace: learning-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /   # Rewrites the path before forwarding
spec:
  ingressClassName: nginx                            # Which controller handles this Ingress
  rules:
  - host: learning.local                            # Hostname to match
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: hello-service                     # Your existing service
            port:
              number: 80
```

**What is `ingressClassName`?** A cluster can have multiple ingress controllers (NGINX, Traefik, HAProxy). This field tells Kubernetes which controller should handle this Ingress. Without it, only the controller marked as default will claim it — which happens to work on minikube, but will break in clusters with multiple controllers.

```bash
# See available IngressClasses
kubectl get ingressclass
```

Apply it:
```bash
kubectl apply -f k8s/learning-app-ingress.yaml
```

Verify the Ingress was created:
```bash
kubectl get ingress -n learning-app
```

You should see:
```
NAME                   CLASS   HOSTS            ADDRESS        PORTS   AGE
learning-app-ingress   nginx   learning.local   192.168.49.2   80      10s
```

**Step 3: Configure local DNS**

Your machine doesn't know that `learning.local` should point to your cluster. The IP to use depends on your minikube driver:

- **Docker driver** (with `minikube tunnel`): Use `127.0.0.1` — the tunnel exposes the Ingress on localhost
- **HyperKit / VirtualBox**: Use the minikube IP (`minikube ip`) — it's directly reachable

```bash
# Docker driver (recommended — used with minikube tunnel in Step 4)
sudo sh -c 'echo "127.0.0.1 learning.local" >> /etc/hosts'

# OR for HyperKit/VirtualBox:
# sudo sh -c 'echo "$(minikube ip) learning.local" >> /etc/hosts'

# Flush DNS cache so macOS picks up the change immediately
sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder

# Verify it was added
cat /etc/hosts | grep learning
```

**Step 4: Start minikube tunnel (Docker driver on macOS)**

If you're using minikube with the Docker driver, the minikube IP (`192.168.49.2`) lives inside Docker's virtual network and is not directly reachable from your Mac. You need to run `minikube tunnel` to create a route from your host into the cluster.

Open a **separate terminal** and run:
```bash
sudo minikube tunnel
```

Leave it running — it must stay active while you're testing Ingress access.

> **Why `sudo`?** The tunnel needs to bind to privileged ports (80/443). Without `sudo`, it starts successfully but silently fails to listen on those ports — your `curl` will get "Couldn't connect to server".

> **Note:** If you're using minikube with HyperKit or VirtualBox, the IP is usually reachable directly and you can skip this step.

> **Troubleshooting:** If things stop working after restarting the tunnel, flush the DNS cache:
> ```bash
> sudo dscacheutil -flushcache && sudo killall -HUP mDNSResponder
> ```

**Step 5: Test it**

```bash
# Using curl
curl http://learning.local

# You should see: Hello from the Learning k8s app! v2
```

Or open `http://learning.local` in your browser.

> **macOS note:** The first request may take ~5 seconds. The `.local` TLD triggers macOS's mDNS (Bonjour) lookup, which must time out before it falls back to `/etc/hosts`. This delay is normal.

**Step 6: Add path-based routing**

Deploy a second version of your app and route different paths to different services.

Create `k8s/learning-app-v2-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: learning-app-v2
  namespace: learning-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: learning-app-v2
  template:
    metadata:
      labels:
        app: learning-app-v2
    spec:
      containers:
      - name: httpecho
        image: hashicorp/http-echo
        args:
        - "-text=Hello from V2!"
        ports:
        - containerPort: 5678
```

Create `k8s/learning-app-v2-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-service-v2
  namespace: learning-app
spec:
  type: ClusterIP                  # Internal only — Ingress handles external access
  selector:
    app: learning-app-v2
  ports:
  - port: 80
    targetPort: 5678
```

Apply both:
```bash
kubectl apply -f k8s/learning-app-v2-deployment.yaml
kubectl apply -f k8s/learning-app-v2-service.yaml
```

Now update the Ingress to route by path:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: learning-app-ingress
  namespace: learning-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: learning.local
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: hello-service
            port:
              number: 80
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: hello-service-v2
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: hello-service          # Default fallback
            port:
              number: 80
```

Apply and test:
```bash
kubectl apply -f k8s/learning-app-ingress.yaml

curl http://learning.local/v1    # → Hello from the Learning k8s app! v2
curl http://learning.local/v2    # → Hello from V2!
curl http://learning.local/      # → Hello from the Learning k8s app! v2 (default)
```

**Step 7: Add host-based routing (virtual hosting)**

Path-based routing sends `/v1` and `/v2` to different services. Host-based routing sends entirely different hostnames to different services — like `learning.local` and `api.local`.

Update the Ingress to route by hostname:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: learning-app-ingress
  namespace: learning-app
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: learning.local                    # First hostname
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: hello-service
            port:
              number: 80
  - host: api.local                         # Second hostname → different service
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: hello-service-v2
            port:
              number: 80
```

Add the second hostname to `/etc/hosts`:
```bash
sudo sh -c 'echo "$(minikube ip) api.local" >> /etc/hosts'
```

Apply and test:
```bash
kubectl apply -f k8s/learning-app-ingress.yaml

curl http://learning.local    # → Hello from the Learning k8s app! v2
curl http://api.local         # → Hello from V2!
```

Same Ingress Controller, same port 80, but different hostnames reach different services. This is how real-world setups work — `app.example.com` and `api.example.com` can be routed by a single Ingress.

### Path Types Explained

| pathType | Matches | Example |
|----------|---------|---------|
| `Prefix` | URL starts with path | `/v1` matches `/v1`, `/v1/foo`, `/v1/foo/bar` |
| `Exact` | URL matches exactly | `/v1` matches only `/v1`, not `/v1/foo` |
| `ImplementationSpecific` | Controller decides | Varies by ingress controller |

### Default Backend (Fallback)

What happens when a request doesn't match any rule? By default, the NGINX controller returns a 404. You can set a **default backend** to catch all unmatched traffic:

```yaml
spec:
  ingressClassName: nginx
  defaultBackend:                          # Catch-all for unmatched requests
    service:
      name: hello-service
      port:
        number: 80
  rules:
  - host: learning.local
    http:
      paths:
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: hello-service-v2
            port:
              number: 80
```

With this config: `learning.local/v2` goes to `hello-service-v2`, and **everything else** (any host, any path) falls back to `hello-service`.

### Common Ingress Annotations (NGINX)

```yaml
annotations:
  # Rewrite URL path before forwarding to backend
  nginx.ingress.kubernetes.io/rewrite-target: /

  # Redirect HTTP to HTTPS
  nginx.ingress.kubernetes.io/ssl-redirect: "false"   # "true" in production

  # Set proxy timeouts
  nginx.ingress.kubernetes.io/proxy-read-timeout: "60"

  # Enable CORS
  nginx.ingress.kubernetes.io/enable-cors: "true"
```

> Annotations are controller-specific. These work with the NGINX ingress controller. Traefik, HAProxy, etc. have different annotations.

### Debugging Ingress Issues

| Problem | How to Debug |
|---------|-------------|
| `curl: Could not resolve host` | Check `/etc/hosts` has the right IP: `cat /etc/hosts \| grep learning` |
| 404 Not Found | Check Ingress rules: `kubectl describe ingress -n learning-app` |
| 502 Bad Gateway | Something else on your machine may be occupying port 80 (e.g. Homebrew NGINX). Check with `sudo lsof -i :80` and stop the conflicting process (`brew services stop nginx`) |
| 503 Service Unavailable | Backend service has no ready pods: `kubectl get endpoints -n learning-app` |
| Connection refused / Couldn't connect | Ingress controller not running (`kubectl get pods -n ingress-nginx`), OR `minikube tunnel` needs `sudo` to bind privileged ports — run `sudo minikube tunnel` |
| Wrong content returned | Check path order — more specific paths (`/v2`) should come before catch-all (`/`) |

**Useful debugging commands:**
```bash
# Check Ingress details and events
kubectl describe ingress learning-app-ingress -n learning-app

# Check if the Ingress controller sees your rules
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=20

# Check endpoints (are pods actually behind the service?)
kubectl get endpoints hello-service -n learning-app

# Verify the Ingress controller's external address
kubectl get svc -n ingress-nginx
```

### Cleanup (Optional)

```bash
# Remove v2 deployment and service
kubectl delete -f k8s/learning-app-v2-deployment.yaml
kubectl delete -f k8s/learning-app-v2-service.yaml

# Remove Ingress
kubectl delete -f k8s/learning-app-ingress.yaml

# Remove /etc/hosts entries
sudo sed -i '' '/learning.local/d' /etc/hosts
sudo sed -i '' '/api.local/d' /etc/hosts
```

### Checklist

- [ ] Ingress controller running: `kubectl get pods -n ingress-nginx`
- [ ] Ingress resource created: `kubectl get ingress -n learning-app`
- [ ] `/etc/hosts` configured with minikube IP
- [ ] `curl http://learning.local` returns your app response
- [ ] Path-based routing works: `/v1` and `/v2` go to different services
- [ ] Host-based routing works: `learning.local` and `api.local` go to different services
- [ ] Understand what `defaultBackend` does (fallback for unmatched requests)
- [ ] Understand the flow: Browser → Ingress Controller → Ingress Rules → Service → Pod
- [ ] Understand: Ingress handles HTTP/HTTPS only — use NodePort/LoadBalancer for TCP/UDP
- [ ] Know how to check ingress controller logs for debugging

---

## Phase 8: Troubleshooting (Essential Skills!)

**Goal:** Learn how to debug when things go wrong — this is the most important skill!

### The Debugging Process

When something isn't working, follow this order:

1. **Check pod status:** `kubectl get pods`
2. **Check events:** `kubectl describe pod <pod-name>`
3. **Check logs:** `kubectl logs <pod-name>`
4. **Check inside the container:** `kubectl exec -it <pod-name> -- sh`

### Common Problems and Solutions

| Symptom | Likely Cause | How to Debug |
|---------|--------------|--------------|
| `Pending` | No node has enough resources | `kubectl describe pod` - check Events |
| `ImagePullBackOff` | Image doesn't exist or auth issue | Check image name spelling, check registry access |
| `CrashLoopBackOff` | App keeps crashing | `kubectl logs <pod> --previous` |
| `Running` but not working | App issue, not K8s | Check logs, exec into pod |

### Practice Exercises

Try breaking things on purpose to learn how to fix them:

**Exercise 1: Image Pull Error**
```yaml
# Use a non-existent image
image: nginx:doesnotexist
```
Debug: `kubectl describe pod <name>` → Look at Events section

**Exercise 2: Crash Loop**
```yaml
# Use a command that fails
command: ["exit", "1"]
```
Debug: `kubectl logs <name> --previous`

**Exercise 3: Wrong Port**
```yaml
# Service pointing to wrong port
targetPort: 9999  # App is on 8080
```
Debug: `kubectl exec -it <pod> -- curl localhost:8080`

### Essential Debugging Commands

```bash
# Status overview
kubectl get pods                          # Quick status
kubectl get pods -o wide                  # More details (node, IP)

# Deep dive into a pod
kubectl describe pod <pod-name>           # Events, status, config
kubectl logs <pod-name>                   # Current container logs
kubectl logs <pod-name> --previous        # Previous container logs (after crash)
kubectl logs <pod-name> -f                # Follow logs live

# Get inside a container
kubectl exec -it <pod-name> -- sh         # Open shell in container
kubectl exec -it <pod-name> -- bash       # If bash is available

# Forward a port for local testing
kubectl port-forward <pod-name> 8080:80   # Access pod on localhost:8080

# See recent events
kubectl get events --sort-by='.lastTimestamp'
```

---

## Phase 9: Monitoring

**Goal:** Understand how to observe what's happening inside your cluster — from built-in CLI tools to a full Prometheus + Grafana monitoring stack.

### Why Monitoring Matters

Without monitoring, you're flying blind:
- A pod might be silently restarting every 10 minutes
- Memory could be slowly leaking until your node runs out
- Your app could be responding, but taking 5 seconds per request
- One deployment might be consuming 90% of node resources, starving others

In production, monitoring is not optional — it's how you know something is wrong *before* users complain.

### The Three Pillars of Observability

| Pillar | What It Tells You | Kubernetes Tools |
|--------|-------------------|------------------|
| **Metrics** | Numbers over time (CPU, memory, request count, latency) | metrics-server, Prometheus |
| **Logs** | What happened inside a container | `kubectl logs`, Loki, EFK stack |
| **Traces** | The path of a single request across services | Jaeger, Zipkin, OpenTelemetry |

This phase focuses on **metrics** — the foundation. Logs you already know from Phase 8 (`kubectl logs`). Tracing is a more advanced topic for when you have multiple services talking to each other.

### What You'll Learn
- Built-in monitoring with `kubectl top` and the Kubernetes Dashboard
- How Prometheus collects and stores metrics
- How Grafana visualizes those metrics
- What metrics matter and how to read them
- How alerting works at a high level

### Level 1: Built-in Tools (No Install Required)

These tools come with Kubernetes or minikube and are your first line of insight.

**kubectl top — real-time resource usage**

You enabled `metrics-server` in Phase 5. This is what powers `kubectl top`:

```bash
# Pod-level CPU and memory usage
kubectl top pods -n learning-app

# Node-level usage (how full is your machine?)
kubectl top nodes

# Sort by CPU or memory to find resource-hungry pods
kubectl top pods -n learning-app --sort-by=cpu
kubectl top pods -n learning-app --sort-by=memory
```

Example output:
```
NAME                            CPU(cores)   MEMORY(bytes)
learning-app-6d5f7b8c4-abc12   2m           12Mi
learning-app-6d5f7b8c4-def34   1m           11Mi
redis-deployment-7f9a8b-gh56    3m           8Mi
```

**How to read this:**
- `2m` CPU = 2 millicores = 0.2% of one core (very low — your app is idle)
- `12Mi` memory = 12 mebibytes used
- Compare these to your `requests` and `limits` from Phase 5 to see how close you are

**Kubernetes Dashboard — visual cluster overview**

```bash
# minikube has a built-in dashboard
minikube dashboard
```

This opens a web UI where you can:
- See all workloads, pods, services, and their status
- View resource usage graphs
- Read logs directly in the browser
- Edit resources (be careful!)

> The Dashboard is great for learning and exploration. In production, teams typically use Grafana instead because it supports custom dashboards, alerting, and multiple data sources.

### Level 2: Prometheus + Grafana (The Industry Standard)

This is the monitoring stack used by most Kubernetes teams in production. It's more complex to set up, but enormously more powerful.

**How it fits together:**

```
┌─────────────────────────────────────────────────┐
│                  Your Cluster                    │
│                                                  │
│  ┌──────────┐   scrapes    ┌──────────────────┐ │
│  │  Your    │ ◄──────────  │   Prometheus     │ │
│  │  Pods    │   /metrics   │  (collects &     │ │
│  └──────────┘              │   stores data)   │ │
│                            └────────┬─────────┘ │
│  ┌──────────┐                       │            │
│  │  Node    │ ◄── scrapes           │ queries    │
│  │ Exporter │     node metrics      │            │
│  └──────────┘                       ▼            │
│                            ┌──────────────────┐ │
│  ┌──────────┐              │    Grafana       │ │
│  │  kube-   │ ◄── scrapes  │  (dashboards &   │ │
│  │  state-  │     K8s API  │   alerting)      │ │
│  │  metrics │     objects   └──────────────────┘ │
│  └──────────┘                                    │
└─────────────────────────────────────────────────┘
```

| Component | Role | Analogy |
|-----------|------|---------|
| **Prometheus** | Scrapes and stores time-series metrics | A diligent data collector that visits every pod every 15s and writes down the numbers |
| **Grafana** | Visualizes metrics as dashboards and sends alerts | The TV screen in the ops room showing charts and graphs |
| **Node Exporter** | Exposes host-level metrics (CPU, disk, network) | A sensor on each machine reporting hardware stats |
| **kube-state-metrics** | Exposes Kubernetes object states (pod phase, deployment replicas) | A reporter that reads the K8s API and publishes what it finds |
| **Alertmanager** | Routes and deduplicates alerts (email, Slack, PagerDuty) | The pager system that wakes you up when something is wrong |

### Tasks

**Step 1: Install Helm (Kubernetes package manager)**

Helm lets you install complex applications (like the entire Prometheus stack) with a single command.

```bash
# macOS
brew install helm

# Verify
helm version
```

> **What is Helm?** Think of it as `apt-get` or `brew` for Kubernetes. Instead of writing 20+ YAML files for Prometheus, Grafana, Node Exporter, etc., Helm packages them all together in a "chart" that you install in one command.

**Step 2: Install the kube-prometheus-stack**

This Helm chart installs Prometheus, Grafana, Alertmanager, Node Exporter, and kube-state-metrics — everything you need.

```bash
# Add the Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install into a dedicated namespace
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

# Wait for everything to come up (~2-3 minutes)
kubectl get pods -n monitoring -w
```

When all pods show `Running` and `1/1` (or `2/2`) Ready:
```
NAME                                                     READY   STATUS    RESTARTS   AGE
alertmanager-monitoring-kube-prometheus-alertmanager-0    2/2     Running   0          2m
monitoring-grafana-xxx                                   3/3     Running   0          2m
monitoring-kube-prometheus-operator-xxx                  1/1     Running   0          2m
monitoring-kube-state-metrics-xxx                        1/1     Running   0          2m
monitoring-prometheus-node-exporter-xxx                  1/1     Running   0          2m
prometheus-monitoring-kube-prometheus-prometheus-0        2/2     Running   0          2m
```

> That's ~6 pods created by a single `helm install`. Each one has a specific job. Don't worry about memorizing them all — focus on Prometheus and Grafana.

**Step 3: Access Grafana**

```bash
# Forward Grafana's port to your machine
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

Open http://localhost:3000 in your browser.

Credentials:
- **Username:** `admin`
- **Password:** Retrieve from the Kubernetes secret:
  ```bash
  kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d
  ```

> Leave the `port-forward` running in a dedicated terminal. It must stay active while you use Grafana.

**Step 4: Explore the pre-built dashboards**

The kube-prometheus-stack comes with many dashboards out of the box. Navigate to:

**Dashboards → Browse** (or the hamburger menu → Dashboards)

Key dashboards to explore:

| Dashboard | What It Shows |
|-----------|---------------|
| **Kubernetes / Compute Resources / Namespace (Pods)** | CPU and memory usage per pod in a namespace |
| **Kubernetes / Compute Resources / Node (Pods)** | Resource usage per node |
| **Kubernetes / Compute Resources / Pod** | Deep dive into a single pod |
| **Kubernetes / Networking / Namespace (Pods)** | Network traffic per pod (may show no data on minikube — see note below) |
| **Node Exporter / Nodes** | Host-level metrics (disk, CPU, network) |

Try this: Open the **Namespace (Pods)** dashboard and select your `learning-app` namespace from the dropdown. You'll see CPU and memory usage for all your pods over time.

> **minikube note:** The Networking dashboards may show no data. Network metrics depend on kernel-level network accounting that isn't fully available with the Docker driver. This is a local environment limitation — in a real cluster (EKS, GKE, AKS) these dashboards work. Focus on the CPU/memory dashboards for learning.

**Step 5: Access Prometheus directly (optional)**

Grafana queries Prometheus under the hood. You can also query Prometheus directly to understand the raw data:

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Open http://localhost:9090. Try these queries in the expression box:

```promql
# Total CPU usage per pod in your namespace
sum(rate(container_cpu_usage_seconds_total{namespace="learning-app"}[5m])) by (pod)

# Memory usage per pod in bytes
container_memory_working_set_bytes{namespace="learning-app", container!=""}

# Number of pod restarts
kube_pod_container_status_restarts_total{namespace="learning-app"}

# Check if pods are ready
kube_pod_status_ready{namespace="learning-app", condition="true"}
```

> **PromQL** (Prometheus Query Language) is powerful but has a learning curve. You don't need to master it now — the pre-built Grafana dashboards handle most use cases. Just know it exists for when you need custom queries.

**Step 6: Generate load and watch the dashboards**

This is where monitoring becomes real. Create load and watch the metrics change in Grafana in real time.

Terminal 1 — keep Grafana port-forward running:
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

Terminal 2 — generate load:
```bash
kubectl run load-generator -n learning-app --image=busybox --restart=Never -- \
  sh -c "while true; do wget -q -O- http://hello-service.learning-app.svc.cluster.local; done"
```

Terminal 3 — watch with kubectl for comparison:
```bash
watch kubectl top pods -n learning-app
```

Now open Grafana → **Kubernetes / Compute Resources / Namespace (Pods)** → select `learning-app`.

You should see:
- CPU usage graphs climbing for your learning-app pods
- Memory staying relatively flat (http-echo is stateless)
- If you have HPA from Phase 6, you might see new pods appear

Stop the load after a few minutes:
```bash
kubectl delete pod load-generator -n learning-app --ignore-not-found
```

### Key Metrics to Understand

These are the metrics that matter most for a Kubernetes operator:

**Pod-level metrics:**

| Metric | What It Means | Warning Sign |
|--------|---------------|-------------|
| CPU usage vs request | How much CPU you're actually using vs what you asked for | Consistently near limits = being throttled |
| Memory usage vs limit | How much memory you're using vs your ceiling | Trending upward = possible memory leak |
| Restart count | How many times the container has restarted | Any restarts = something is crashing |
| Pod status | Running / Pending / Failed / Unknown | Anything not Running needs investigation |

**Node-level metrics:**

| Metric | What It Means | Warning Sign |
|--------|---------------|-------------|
| CPU utilization | How busy the node is | Sustained >80% = might need more nodes |
| Memory utilization | How full the node's RAM is | >90% = risk of OOM kills and evictions |
| Disk usage | How full the node's disk is | >85% = image pulls and logs will fail |
| Pod count | How many pods are on this node | Near the limit (default 110) = new pods will be Pending |

**Cluster-level metrics:**

| Metric | What It Means | Warning Sign |
|--------|---------------|-------------|
| Total pods vs capacity | Are you running out of room? | If pods stay Pending, the cluster is full |
| Failed pods | Pods that aren't recovering | Any nonzero count needs investigation |
| API server latency | How fast the K8s API responds | High latency = control plane under stress |

### How Prometheus Scraping Works

Prometheus uses a **pull model**: it visits each target's `/metrics` endpoint on a schedule (default every 15-30 seconds) and collects whatever metrics are exposed there.

```
Every 15s:
  Prometheus → GET http://pod-ip:port/metrics → stores the response

The /metrics endpoint returns text like:
  # HELP container_cpu_usage_seconds_total Cumulative cpu time consumed
  # TYPE container_cpu_usage_seconds_total counter
  container_cpu_usage_seconds_total{pod="redis-xxx"} 45.23
  container_cpu_usage_seconds_total{pod="learning-app-xxx"} 12.87
```

This means:
- **Your apps don't need to push metrics** — Prometheus comes to them
- If you want your own app to be monitored, it needs to expose a `/metrics` endpoint in Prometheus format
- For standard Kubernetes components, this is already done for you

### Alerting (Conceptual Overview)

The kube-prometheus-stack comes with pre-configured alerts. You can view them in Prometheus:

```bash
# Access Alertmanager
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-alertmanager 9093:9093
```

Open http://localhost:9093 to see the Alertmanager UI.

Some alerts that are pre-configured:

| Alert | Fires When |
|-------|-----------|
| `KubePodCrashLooping` | A pod has restarted more than 5 times in the last hour |
| `KubePodNotReady` | A pod has been in a non-Ready state for 15 minutes |
| `KubeDeploymentReplicasMismatch` | A deployment doesn't have the expected number of replicas |
| `NodeFilesystemSpaceFillingUp` | Node disk is predicted to fill up within 24 hours |
| `CPUThrottlingHigh` | A container is being CPU-throttled more than 25% of the time |

In production, you'd connect Alertmanager to Slack, email, or PagerDuty so that alerts reach a human. For learning, just knowing these alerts exist and where to find them is enough.

### Verification

```bash
# All monitoring pods are running
kubectl get pods -n monitoring

# Prometheus is collecting metrics (should return metric names)
kubectl exec -n monitoring prometheus-monitoring-kube-prometheus-prometheus-0 -- \
  wget -qO- http://localhost:9090/api/v1/label/__name__/values 2>/dev/null | head -c 200

# Grafana is accessible
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
# Open http://localhost:3000 — you should see dashboards

# kubectl top still works (metrics-server is separate from Prometheus)
kubectl top pods -n learning-app
kubectl top nodes
```

### Common Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| Pods stuck in `Pending` | Not enough resources on minikube for the monitoring stack | Increase minikube resources: `minikube start --cpus=4 --memory=8192` |
| Grafana shows "No data" | Prometheus hasn't scraped yet, or wrong namespace selected | Wait 1-2 minutes; check the namespace dropdown in the dashboard |
| `kubectl top` works but Grafana doesn't | metrics-server and Prometheus are separate systems | Check Prometheus pods: `kubectl get pods -n monitoring` |
| Port-forward keeps dying | Terminal closed or minikube restarted | Re-run the `kubectl port-forward` command |
| Alertmanager shows lots of firing alerts | Default alert rules may not suit a learning cluster | This is normal — you can ignore or silence them |

### Cleanup

The monitoring stack uses significant resources (~1.5 GB RAM). Remove it when you're done:

```bash
# Remove the entire monitoring stack
helm uninstall monitoring -n monitoring

# Remove the namespace
kubectl delete namespace monitoring

# Verify
kubectl get pods -n monitoring   # Should return "No resources found"
```

### Checklist

- [ ] `kubectl top pods` and `kubectl top nodes` show real-time usage
- [ ] Explored the Kubernetes Dashboard (`minikube dashboard`)
- [ ] Installed kube-prometheus-stack via Helm
- [ ] Accessed Grafana and logged in
- [ ] Found and explored the "Namespace (Pods)" dashboard for `learning-app`
- [ ] Generated load and saw CPU metrics change in real time on the Grafana dashboard
- [ ] Queried Prometheus directly with at least one PromQL query
- [ ] Understand the pull model: Prometheus scrapes `/metrics` endpoints
- [ ] Know the difference: metrics-server (built-in, powers `kubectl top`) vs Prometheus (full monitoring)
- [ ] Understand what Alertmanager does (routes alerts to humans)
- [ ] Know the key metrics: CPU usage, memory usage, restart count, pod status

---

## Progress Checklist

Check off each item as you understand it:

### Core Concepts
- [ ] I can explain what a Pod is
- [ ] I understand why we use Deployments instead of creating Pods directly
- [ ] I know the difference between ClusterIP and NodePort Services
- [ ] I can access my application from outside the cluster

### Configuration
- [ ] I can create and use ConfigMaps
- [ ] I can create and use Secrets
- [ ] I understand how to inject config as environment variables

### Operations
- [ ] I can check pod status with `kubectl get pods`
- [ ] I can view logs with `kubectl logs`
- [ ] I can debug issues using `kubectl describe`
- [ ] I can exec into a running container

### Health & Resources
- [ ] I understand liveness vs readiness probes
- [ ] I can set resource requests and limits
- [ ] I know what happens when a probe fails

### Monitoring
- [ ] I can check real-time resource usage with `kubectl top`
- [ ] I understand the Prometheus + Grafana stack and what each component does
- [ ] I can install a monitoring stack with Helm
- [ ] I can read Grafana dashboards to identify resource issues
- [ ] I know the key metrics to watch (CPU, memory, restarts, pod status)

---

## Common Mistakes to Avoid

1. **Forgetting labels/selectors** - Services find Pods via labels. Make sure they match!
2. **Wrong port numbers** - containerPort, port, targetPort, nodePort — know which is which
3. **Not checking events** - `kubectl describe` shows events at the bottom. Always check them!
4. **Ignoring resource limits** - Your pod might get killed (OOMKilled) if it exceeds memory limit
5. **Not using namespaces** - Organize your resources, especially in shared clusters
6. **Not knowing which `apiVersion` to use** - Use `kubectl api-resources` to see every resource and its API version. Use `kubectl explain <resource>` for details. Core resources (Pod, Service, ConfigMap) use `v1`. Others have a group prefix like `apps/v1` or `autoscaling/v2`.

---

## Next Steps After Completing This

**Beginner Next Steps:**
- Deploy a real application you've built
- Try deploying a database (start with Redis, then PostgreSQL)
- Learn about Persistent Volumes for data storage

**Intermediate Next Steps:**
- Learn Helm (package manager for Kubernetes)
- Try StatefulSets (for databases)
- Explore NetworkPolicies (firewall rules)

**Advanced Next Steps:**
- Set up a CI/CD pipeline that deploys to Kubernetes
- Try a managed Kubernetes service (EKS, GKE, AKS)
- Explore service meshes (Istio, Linkerd)
- Study for CKA certification

---

## Resources

**For Beginners:**
- [Kubernetes Basics Tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) - Official interactive tutorial
- [Play with Kubernetes](https://labs.play-with-k8s.com/) - Free browser-based environment
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

**Documentation:**
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [minikube Documentation](https://minikube.sigs.k8s.io/docs/)

**Video Learning:**
- Search "Kubernetes for beginners" on YouTube (Nana, TechWorld is excellent)
- KodeKloud has good hands-on courses

**Certification Path:**
- [CKA Curriculum](https://github.com/cncf/curriculum) - Certified Kubernetes Administrator
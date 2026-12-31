# Kubernetes Fundamentals

This section covers the fundamental concepts of Kubernetes, including its architecture, core components, Pods, Deployments, ReplicaSets, and basic kubectl commands.

The objective is to understand how Kubernetes manages containerized applications and maintains the desired state of workloads inside a cluster.

## 1. Kubernetes and kubectl

Kubernetes is a container orchestration platform used to deploy, manage, scale, and monitor containerized applications.

It automates several tasks, such as application deployment, workload scheduling, scaling, and recovery when containers fail.

**kubectl** is the command-line tool used to communicate with the Kubernetes API Server and manage Kubernetes resources.

### Common kubectl Commands

| Command | Purpose |
|---|---|
| `kubectl config get-contexts` | Lists available Kubernetes contexts. |
| `kubectl config use-context cluster-2` | Switches to another context. |
| `kubectl get pods` | Lists Pods in the current namespace. |
| `kubectl get pods -A` | Lists Pods across all namespaces. |
| `kubectl explain pods` | Displays documentation about Pod resources and fields. |
| `kubectl get pods --show-labels` | Displays Pods along with their labels. |
| `kubectl get all` | Displays common resource types in the current namespace. |
| `kubectl rollout history deployment/frontend` | Displays Deployment revision history. |
| `kubectl scale rs/foo --replicas=3` | Scales a ReplicaSet to three replicas. |
| `kubectl scale deployment nginx-deploy --replicas=5` | Scales a Deployment to five replicas. |

### Generating YAML Using kubectl

Instead of manually writing YAML from scratch, kubectl can generate a resource specification.

Generate a Pod YAML:

```bash
kubectl run nginx --image=nginx \
  --dry-run=client -o yaml > pod.yaml
```

Generate a Deployment YAML:

```bash
kubectl create deployment nginx-deploy \
  --image=nginx --replicas=3 \
  --dry-run=client -o yaml > deploy.yaml
```

**Understanding the flags:**

- `--dry-run=client`: Generates the resource locally without creating it in the cluster.
- `-o yaml`: Displays the resource specification in YAML format.
- `>`: Redirects the generated output into a file.

---

## 2. Containers vs Virtual Machines

Both containers and Virtual Machines (VMs) are used to run applications in isolated environments, but they work differently.

### Virtual Machines

A Virtual Machine runs its own Guest Operating System on top of a hypervisor.

Each VM has its own operating system, libraries, dependencies, and application.

### Containers

Containers share the host operating system kernel while maintaining isolated application environments.

They package the application along with its required libraries and dependencies.

### Key Differences

| Feature | Virtual Machines | Containers |
|---|---|---|
| Operating System | Each VM has its own Guest OS. | Share the host OS kernel. |
| Virtualization | Hardware-level virtualization. | OS-level virtualization. |
| Resource Usage | Generally higher. | Generally lower. |
| Startup Time | Usually slower. | Usually faster. |
| Isolation | Separate guest OS environments. | Process and resource isolation. |

**Key takeaway:** Containers are lightweight and efficient for deploying applications, while VMs provide separate operating system environments.

---

## 3. Kubernetes Architecture

A Kubernetes cluster consists of two main types of nodes:

1. Control Plane
2. Worker Nodes

The Control Plane manages the cluster, while Worker Nodes run the actual application workloads inside Pods.

### 3.1 Control Plane Components

The Control Plane is responsible for managing the overall state of the Kubernetes cluster.

#### API Server (kube-apiserver)

The API Server is the main communication point of a Kubernetes cluster.

All requests from kubectl and other Kubernetes components go through the API Server.

It authenticates, authorizes, validates, and processes API requests.

#### Scheduler (kube-scheduler)

The Scheduler decides which Worker Node should run a newly created Pod.

It considers available resources and scheduling requirements, such as CPU, memory, node selectors, affinity, and taints and tolerations.

**Example:** When a new Pod is created, the Scheduler selects a suitable Worker Node based on the Pod's requirements and the cluster's available resources.

#### Controller Manager (kube-controller-manager)

The Controller Manager runs controllers that continuously compare the actual cluster state with the desired state.

If something changes unexpectedly, the relevant controller works to bring the cluster back to its desired state.

**Example:** If a Deployment requires three replicas but only two Pods exist, the Deployment controller works to create another Pod.

#### etcd

etcd is a distributed key-value store used by Kubernetes as its backing datastore.

It stores important cluster information, including resource configurations, metadata, and the desired state of Kubernetes objects.

**Key takeaway:** etcd stores cluster state, while the API Server provides the interface through which Kubernetes components access it.

### 3.2 Worker Node Components

Worker Nodes are responsible for running application workloads.

#### Kubelet

Kubelet is an agent running on each Worker Node.

It communicates with the API Server, monitors Pods assigned to its node, and makes sure the containers are running according to their specifications.

#### Kube-Proxy

Kube-Proxy is responsible for implementing Kubernetes Service networking on nodes.

It monitors Service and endpoint information and configures network rules to route traffic towards the appropriate backend Pods.

**Example:** When a request is sent to a Kubernetes Service, kube-proxy's networking rules help direct the traffic to one of the available backend Pods.

### Architecture Summary

| Component | Main Responsibility |
|---|---|
| API Server | Handles Kubernetes API requests. |
| Scheduler | Selects Worker Nodes for Pods. |
| Controller Manager | Maintains the desired cluster state. |
| etcd | Stores Kubernetes cluster data. |
| Kubelet | Manages Pods on Worker Nodes. |
| Kube-Proxy | Implements Service networking. |

---

## 4. Pod Creation Lifecycle

A Pod is the smallest deployable unit in Kubernetes.

It represents one or more containers that share network resources and can share storage volumes.

When a Pod is created, several Kubernetes components work together to make sure it runs successfully.

### Pod Creation Process

**Step 1: User executes a kubectl command**

```bash
kubectl run nginx --image=nginx
```

The kubectl client sends a request to the Kubernetes API Server.

**Step 2: API Server processes the request**

The API Server performs authentication, authorization, admission control, and validation.

**Step 3: Pod information is stored in etcd**

After the request is accepted, the Pod object is stored in etcd.

At this point, the Pod exists as a Kubernetes object, but it may not yet be running.

**Step 4: Scheduler selects a Worker Node**

The Scheduler identifies the unscheduled Pod and selects a suitable node based on resource requirements and scheduling constraints.

**Step 5: Kubelet receives the assignment**

The Kubelet on the selected Worker Node detects the Pod assignment through the API Server.

**Step 6: Container Runtime starts the container**

Kubelet communicates with the container runtime through the Container Runtime Interface (CRI).

The runtime pulls the required image if necessary and creates and starts the container.

**Step 7: Pod status is updated**

Kubelet monitors the Pod and reports its status to the API Server.

You can check the Pod using:

```bash
kubectl get pods
```

---

## 5. Imperative vs Declarative Approach

Kubernetes resources can be created and managed using two common approaches.

### Imperative Approach

In the imperative approach, we directly execute commands to tell Kubernetes what action to perform.

Example:

```bash
kubectl run nginx --image=nginx
```

This command directly creates a Pod named nginx.

### Declarative Approach

In the declarative approach, we define the desired state of a Kubernetes resource in a YAML or JSON file.

Kubernetes then works to maintain that desired state.

Example:

```bash
kubectl apply -f pod.yaml
```

### Comparison

| Imperative | Declarative |
|---|---|
| Uses direct commands. | Uses YAML or JSON configuration files. |
| Specifies the action to perform. | Specifies the desired state. |
| Useful for quick operations. | Useful for repeatable resource management. |

**Important YAML considerations:**

- YAML indentation must be correct.
- YAML field names are case-sensitive.
- Parent and child fields must follow the correct hierarchy.
- Spaces are used for indentation; avoid using tabs.

---

## 6. Understanding Kubernetes YAML Structure

A Kubernetes YAML manifest describes the resource we want to create and its desired configuration.

Most Kubernetes resource manifests contain four important fields:

| Field | Purpose |
|---|---|
| `apiVersion` | Defines the Kubernetes API version used by the resource. |
| `kind` | Specifies the resource type, such as Pod or Deployment. |
| `metadata` | Contains resource information such as name, labels, and namespace. |
| `spec` | Defines the desired configuration of the resource. |

### Example Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment
  labels:
    app: nginx

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:1.27

          ports:
            - containerPort: 80

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"

            limits:
              cpu: "500m"
              memory: "256Mi"
```

### Understanding the Deployment YAML

- `apiVersion: apps/v1`: API version used for Deployments.
- `kind: Deployment`: Defines the resource type.
- `metadata.name`: Name of the Deployment.
- `metadata.labels`: Labels used to organize and identify resources.
- `spec.replicas`: Desired number of Pods.
- `spec.selector`: Identifies the Pods managed by the Deployment.
- `template`: Defines the blueprint used to create Pods.
- `containers`: Defines the containers running inside each Pod.
- `image`: Container image used to create the container.
- `containerPort`: Documents the port exposed by the container.
- `resources.requests`: CPU and memory requested for scheduling.
- `resources.limits`: Maximum CPU and memory allowed for the container.

**Important:** The Deployment selector must match the labels defined in the Pod template.

---

## 7. Understanding Labels

Labels are key-value pairs attached to Kubernetes resources.

They help organize resources and allow Kubernetes objects to identify and select other resources.

Example:

```yaml
metadata:
  labels:
    app: nginx
    environment: staging
```

Here:

- `app` is a label key.
- `nginx` is its value.
- `environment` is another label key.
- `staging` is its value.

Labels are particularly important when Deployments and Services need to select specific Pods.

---

## 8. ReplicaSets and Deployments

### ReplicaSet

A ReplicaSet ensures that a specified number of identical Pods are running at any given time.

If a Pod is deleted or fails, the ReplicaSet creates another Pod to maintain the desired replica count.

### Deployment

A Deployment manages application workloads and provides declarative updates to Pods.

It manages ReplicaSets and supports features such as scaling, rolling updates, and rollbacks.

**Example:**

If a Deployment is configured with three replicas, it maintains three desired Pods through its ReplicaSet.

### Relationship between Deployment, ReplicaSet, and Pods

```text
Deployment
    |
    v
ReplicaSet
    |
    +----------+
    |    |     |
   Pod  Pod   Pod
```

A Deployment manages ReplicaSets, and ReplicaSets maintain the required number of Pods.

### ReplicationController

ReplicationController is an older Kubernetes workload API that ensures a specified number of Pod replicas are running.

It has largely been superseded by ReplicaSets and Deployments.

---

## References and Learning Resources

- [Kubernetes Official Documentation](https://kubernetes.io/docs/concepts/)
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [CKA Official Curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md)
- [40 Days of Kubernetes – Piyush Sachdeva](https://www.youtube.com/playlist?list=PLl4APkPHzsUUOkOv3i62UidrLmSB8DcGC)

---

*These notes are part of my hands-on Kubernetes and Certified Kubernetes Administrator (CKA) learning journey.*
# Kubernetes Network Security: NetworkPolicy Workshop

A hands-on Docker Desktop Kubernetes lab demonstrating how to restrict incoming traffic to a PostgreSQL pod. The goal is to allow the backend test client to connect to the database while blocking the frontend test client.

## Lab architecture

All workloads are deployed in the `production` namespace:

| Workload | Kubernetes resource | Label | Purpose |
|---|---|---|---|
| PostgreSQL | Deployment and `postgres-service` Service | `tier: database` | Database target, TCP port `5432` |
| Backend client | Deployment | `tier: backend` | Allowed database client |
| Frontend client | Deployment | `tier: frontend` | Client that should be blocked |

The clients use the Netshoot image so that `nc` (netcat) is available for connectivity tests.

The workshop compares traffic before and after applying `04-network-policy.yaml`:

| Test | Before the policy* | After the policy is enforced |
|---|---|---|
| Backend → PostgreSQL | Expected to connect | Allowed |
| Frontend → PostgreSQL | Expected to connect | Blocked |

\*Assumes no other policies or cluster controls already restrict this traffic.

## Requirements

- Docker Desktop installed and running, with Kubernetes enabled and fully started.
- `kubectl` available in PowerShell.
- Visual Studio Code is optional; it can be used to view the YAML files while following the workshop.

Check the current Kubernetes context and cluster before applying resources:

```powershell
kubectl config current-context
kubectl config get-contexts
kubectl get nodes -o wide
kubectl get namespaces
```

The current context should be `docker-desktop`. If it is listed but is not current, select it:

```powershell
kubectl config use-context docker-desktop
kubectl cluster-info
kubectl get nodes
```

Do not continue unless these commands show that `kubectl` is connected to the intended Docker Desktop cluster. If a `production` namespace already exists, inspect it before reusing or deleting it; it may contain resources unrelated to this lab.

## Run the workshop

Run these commands from the repository directory. The order is intentional: create the namespace and workloads, test the unrestricted baseline, then apply the policy.

### 1. Create the namespace

```powershell
kubectl apply -f .\01-namespace.yaml
kubectl get namespace production
```

The namespace groups the resources used by this lab.

### 2. Deploy PostgreSQL and its Service

```powershell
kubectl apply -f .\02-database.yaml
kubectl rollout status deployment/postgres -n production --timeout=180s
kubectl get deployments,pods,services -n production
```

The manifest creates one PostgreSQL 16 pod and a cluster-internal `ClusterIP` Service named `postgres-service` on port `5432`. Wait for the pod to be ready before proceeding.

### 3. Deploy the frontend and backend test clients

```powershell
kubectl apply -f .\03-test-clients.yaml
kubectl rollout status deployment/backend-client -n production --timeout=180s
kubectl rollout status deployment/frontend-client -n production --timeout=180s
kubectl get pods -n production --show-labels
```

Confirm that the PostgreSQL, backend, and frontend pods are running and ready. Their labels must include `tier=database`, `tier=backend`, and `tier=frontend`, respectively.

### 4. Test the baseline before the policy

Run the same connection test from each client:

```powershell
kubectl exec -n production deployment/backend-client -- nc -vz -w 3 postgres-service 5432
kubectl exec -n production deployment/frontend-client -- nc -vz -w 3 postgres-service 5432
```

If there are no other restrictions and the cluster allows pod networking, both commands should report a successful connection. This baseline gives you a before-and-after comparison.

### 5. Apply the database ingress policy

```powershell
kubectl apply -f .\04-network-policy.yaml
kubectl get networkpolicy -n production
kubectl describe networkpolicy restrict-database-access -n production
```

The policy selects destination pods labeled `tier=database` in the `production` namespace. It enables ingress isolation for those pods and allows incoming TCP traffic on port `5432` from pods labeled `tier=backend` in the same namespace. It does not configure egress rules.

### 6. Repeat the connectivity tests

```powershell
kubectl exec -n production deployment/backend-client -- nc -vz -w 3 postgres-service 5432
kubectl exec -n production deployment/frontend-client -- nc -vz -w 3 postgres-service 5432
```

When NetworkPolicy enforcement is active, the backend test should succeed and the frontend test should fail or time out. The `-v` option prints connection details, `-z` checks the port without sending application data, and `-w 3` sets a short timeout.

## Docker Desktop enforcement note

Kubernetes accepting a NetworkPolicy does not prove that traffic is being filtered. Enforcement depends on the cluster's network plugin. Verify the behavior using the connectivity tests above:

- If the frontend test fails while the backend succeeds, the observed behavior matches the workshop.
- If the frontend test succeeds, do not claim that the policy is working. Check that the selected pod labels and namespace are correct, inspect other policies that select the database, and verify that the cluster's network plugin enforces NetworkPolicies.

NetworkPolicies are additive: another applicable policy can allow traffic that this policy does not allow. A NetworkPolicy is also not a replacement for database authentication, authorization, or encryption.

## About `05-database-egress.yaml`

The repository also contains `05-database-egress.yaml`, which creates a separate egress policy selecting the database pod and allowing no egress destinations. **Do not apply it when following this workshop.** The workshop demonstrates ingress control only and does not restrict database egress. Applying the additional manifest changes the lab's scope and can block database-initiated outbound traffic, including DNS lookups.

## Troubleshooting

- **A pod is not ready:** Check `kubectl get pods -n production` and `kubectl describe pod <pod-name> -n production`. Image downloads or startup may take time.
- **A test fails before applying the policy:** Check pod readiness, service endpoints, and whether other cluster policies or controls already restrict traffic.
- **The frontend still connects after applying the policy:** Verify labels and namespace, inspect all NetworkPolicies selecting the database pod, and confirm the network plugin enforces NetworkPolicies.
- **Both clients fail after applying the policy:** Confirm the backend pod has `tier=backend` and that the policy allows TCP port `5432`.
- **Policy appears missing:** Run `kubectl get networkpolicy -n production` and verify that `04-network-policy.yaml` was applied to the `production` namespace.

## Clean up

All workshop resources are in the `production` namespace. Deleting it removes the namespace and its namespaced resources:

```powershell
kubectl delete namespace production
kubectl get namespace production
```

The second command should report that the namespace was not found after deletion completes. This does not remove the Docker Desktop Kubernetes cluster or cached Docker images.

## Demo credentials

The PostgreSQL manifest sets the demo password to `demo-password`. This is for a local workshop only; do not use hard-coded demo credentials in a real application or shared cluster.

# Voting App on Kubernetes

I deployed [Docker’s Example Voting App](https://github.com/dockersamples/example-voting-app) on a local **kind** cluster. This repository contains my Kubernetes manifests, deployment steps and [troubleshooting notes](TROUBLESHOOTING.md). The application images come from Docker Samples.

Changing a vote exercised both frontends, the queue, the worker and the database. Testing through Ingress exposed a Socket.IO problem that I could not reproduce with a port-forward to a single Result pod.

## Architecture

```mermaid
flowchart TD
    Browser["Browser"] --> Edge["NGINX Ingress"]
    Edge -->|"vote.voting.test"| Vote["vote-svc · 2 Vote pods"]
    Edge -->|"result.voting.test"| Result["result-svc · 2 Result pods"]
    Vote -->|"Enqueue"| Redis["redis · Redis queue"]
    Redis -->|"Votes pulled by worker"| Worker["Worker · 1 pod"]
    Worker -->|"Write or update"| DB["db · PostgreSQL"]
    Result -->|"Read totals"| DB
    DB --- PVC["postgres-pvc · 1 GiB"]
```

The arrows show the application flow. The worker initiates both of its connections and needs no inbound Service.

| Workload | Replicas | ClusterIP Service | Purpose |
| --- | ---: | --- | --- |
| Vote | 2 | `vote-svc:80` | Accept a choice and enqueue it |
| Redis | 1 | `redis:6379` | Hold pending votes in memory |
| Worker | 1 | — | Consume votes and update a row per voter |
| PostgreSQL | 1 | `db:5432` | Store votes on a persistent volume |
| Result | 2 | `result-svc:80` | Read totals and update the browser through Socket.IO |

## Run locally

Use a disposable cluster with Docker, [kind](https://kind.sigs.k8s.io/) and a compatible `kubectl`. Run from the repository root. The original lab used kind v0.30.0 and Kubernetes v1.34.0. The sample image tags can change.

### 1. Select the cluster

For a fresh lab, run the first command once. Skip it if the cluster already exists.

```bash
kind create cluster --name voting-cluster
```

```bash
kubectl config use-context kind-voting-cluster
kubectl get nodes
kubectl get storageclass standard
kubectl apply -f namespace.yaml
```

Check that the node is Ready and the `standard` StorageClass exists.

### 2. Prepare the local Secret

The original [worker](https://github.com/dockersamples/example-voting-app/blob/main/worker/Program.cs) uses a fixed database credential. For this isolated demo, match the local password to the one used by the sample client in `OpenDbConnection`. Verify the [Result client](https://github.com/dockersamples/example-voting-app/blob/main/result/server.js) uses the same credential. Never reuse a personal or production password.

```bash
git check-ignore -v secret.yaml
(umask 077 && cp -n secret.example.yaml secret.yaml)
nano secret.yaml
```

Replace the password placeholder locally. If you already have a working `secret.yaml`, keep it. The example is a template. **Apply the files by name** so that the example cannot overwrite the live Secret.

### 3. Deploy the workloads

```bash
kubectl apply -f configmap.yaml -f secret.yaml
kubectl apply -f postgres-pvc.yaml
kubectl apply -f redis-svc.yaml -f postgres-svc.yaml
kubectl apply -f redis.yaml -f postgres.yaml

kubectl rollout status -n voting-app deployment/redis-deployment --timeout=180s
kubectl rollout status -n voting-app deployment/db-deployment --timeout=180s
kubectl exec -n voting-app deployment/db-deployment -- pg_isready -U postgres -d postgres

kubectl apply -f worker.yaml
kubectl rollout status -n voting-app deployment/worker-deployment --timeout=180s
kubectl logs -n voting-app deployment/worker-deployment --tail=12

kubectl apply -f vote-svc.yaml -f result-svc.yaml
kubectl apply -f vote.yaml -f result.yaml
kubectl rollout status -n voting-app deployment/vote-deployment --timeout=180s
kubectl rollout status -n voting-app deployment/result-deployment --timeout=180s
kubectl get deployment,pods,service,pvc -n voting-app
```

Expect five Deployments, seven ready pods, four ClusterIP Services and a bound `postgres-pvc`. The claim can stay Pending until the database pod is scheduled. A worker that keeps printing `Waiting for db` needs [a connection check](TROUBLESHOOTING.md#worker-keeps-printing-waiting-for-db).

### 4. Open the application

**Quick test.** Run each command in its own terminal and keep both running.

```bash
kubectl port-forward -n voting-app service/vote-svc 8080:80
```

```bash
kubectl port-forward -n voting-app service/result-svc 8081:80
```

Open [Vote](http://localhost:8080/) and [Result](http://localhost:8081/). Each port-forward selects one pod. Use the next route to exercise session affinity across replicas.

**Original Ingress lab.** The lab used the community `ingress-nginx` controller v1.15.1. [Kubernetes retired this controller in March 2026](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/). Keep the exercise local. For a new shared environment, choose a maintained controller and recheck its session affinity settings.

On the original lab cluster with the controller already installed, check that the `nginx` class uses `k8s.io/ingress-nginx`. Add this line once to the hosts file on the machine running the browser.

```text
127.0.0.1 vote.voting.test result.voting.test
```

```bash
kubectl get ingressclass nginx
kubectl apply -f ingress.yaml
kubectl get ingress -n voting-app
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8082:80
```

Open [Vote through Ingress](http://vote.voting.test:8082/) and [Result through Ingress](http://result.voting.test:8082/). Keep the forwarding terminal open. The host name selects the backend, so browsing to the bare port will not select either route.

## Verify the behavior

1. Vote in one browser window. Keep Result open in a second window.
2. Change your choice in the original Vote window. Watch Result update without refreshing.
3. Compare the worker events with the stored rows. The same browser should update its existing vote when the voter cookie is preserved.

```bash
kubectl logs -n voting-app deployment/worker-deployment --tail=12
kubectl exec -n voting-app deployment/db-deployment -- \
  psql -U postgres -d postgres -c 'SELECT id, vote FROM votes ORDER BY id'
```

**Persistence test.** This deliberately interrupts the single database instance. Use only the disposable lab. Stop voting, record the query above, then compare it with the query below after the restart.

```bash
kubectl get pods -n voting-app -l app=db
kubectl rollout restart -n voting-app deployment/db-deployment
kubectl rollout status -n voting-app deployment/db-deployment --timeout=180s
kubectl get pods -n voting-app -l app=db
kubectl get pvc -n voting-app postgres-pvc
kubectl exec -n voting-app deployment/db-deployment -- pg_isready -U postgres -d postgres
kubectl exec -n voting-app deployment/db-deployment -- \
  psql -U postgres -d postgres -c 'SELECT id, vote FROM votes ORDER BY id'
```

Wait for PostgreSQL to accept connections before comparing rows. In the recorded run, the database pod name changed and the same voter ID and choice remained. The 1 GiB local volume protects against pod replacement. Deleting the claim, node or cluster can destroy this data.

## Design decisions and limits

- The sample clients expect the Service names `redis` and `db`. Vote reads `OPTION_A` and `OPTION_B` from `voting-config`. Its Redis host is fixed in the image. Injecting host variables alone cannot change that code.
- Separate hosts preserve root-relative assets and the `/socket.io/` path. The original exercise proposed `/vote` and `/result` on a single host. The working lab uses host-based routing and cookie affinity.
- The web probes check HTTP responses on `/`. Checking live updates separately caught a failure that an HTTP health check could miss.
- PostgreSQL runs as one replica in a Deployment with a PVC. Redis is ephemeral. A database restart can also interrupt the worker and Result. This setup has no high-availability or zero-downtime guarantee.

For a shared deployment, first externalize the database credentials in all clients, use a maintained ingress implementation and test reconnect behavior.

## Stop the demo

Press Ctrl+C in each forwarding terminal. This leaves the cluster and database in place. Remove the temporary hosts entry if you added it. Deleting this local cluster also removes its local storage.

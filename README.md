# Voting App on Kubernetes

Visitors choose between two options and watch the totals update live. A visitor who changes their vote in the same browser still counts once.

I deployed the existing images from [Docker’s Example Voting App](https://github.com/dockersamples/example-voting-app) on a local **kind** cluster. I wrote the Kubernetes manifests, configured routing and storage, and traced votes from the browser to PostgreSQL.

[Run locally](#run-locally) · [Verify a vote](#verify-the-behavior) · [Test Ingress](#test-ingress) · [Troubleshooting](TROUBLESHOOTING.md)

## What I verified

| Test | Observed result |
| --- | --- |
| Changed my vote in the same browser | The worker processed multiple events. PostgreSQL kept one row for my voter ID with the latest choice. |
| Replaced the PostgreSQL pod | The pod name changed. The voter ID and choice stayed the same on the 1 GiB persistent volume. |
| Tested live results through Ingress | After an Ingress update, results refreshed automatically with two Result replicas running. |

The lab ran **5 Deployments, 7 ready pods and 4 ClusterIP Services** in the [`voting-app` namespace](namespace.yaml).

## How a vote travels

```mermaid
flowchart TD
    Browser["Browser"] --> Ingress["NGINX Ingress"]
    Ingress -->|"vote.voting.test"| Vote["Vote · 2 pods"]
    Ingress -->|"result.voting.test"| Result["Result · 2 pods"]
    Vote -->|"Queue vote"| Redis["Redis"]
    Redis -->|"Worker pulls vote"| Worker["Worker"]
    Worker -->|"Insert or update"| DB["PostgreSQL"]
    Result -->|"Read totals"| DB
    DB --- Volume["postgres-pvc · 1 GiB"]
```

The [worker](worker.yaml) connects to [Redis](redis.yaml) and PostgreSQL, so it needs no inbound Service. Result reads totals from PostgreSQL and sends updates to the browser over Socket.IO.

## Deployment decisions

| Decision | Reason |
| --- | --- |
| [Two Ingress hosts](ingress.yaml) | The brief asked for `/vote` and `/result` on one host. After `/vote` returned 404, I gave each app its own host at `/` to preserve asset URLs and `/socket.io/`. This changes the two requested URLs. |
| [Redis](redis-svc.yaml) and [database](postgres-svc.yaml) Service names | The clients look up `redis` and `db`. The worker kept logging `Waiting for db` until I resolved both [DNS and authentication failures](TROUBLESHOOTING.md#worker-keeps-printing-waiting-for-db). |
| [ConfigMap](configmap.yaml) and [Secret template](secret.example.yaml) | Vote reads its labels at startup, so I rolled out the pods after a label change. PostgreSQL gets its initial credentials from a local Secret. |
| [Vote](vote.yaml) and [Result](result.yaml) probes | Readiness and liveness check HTTP responses on `/`. The [Socket.IO issue](TROUBLESHOOTING.md#results-page-is-blank-with-two-replicas) showed why I also needed a browser test. |
| [Persistent storage](postgres-pvc.yaml) | A new [PostgreSQL pod](postgres.yaml) mounts the same volume as its predecessor. Redis holds pending votes in memory. |

## Run locally

Use Docker, Git, [kind](https://kind.sigs.k8s.io/) and `kubectl`. Run these commands from the repository root. The lab used Kubernetes v1.34.0. Image tags can change between runs.

<details>
<summary><strong>Set up kind, prepare the Secret and deploy the workloads</strong></summary>

### 1. Select the lab cluster

Create the cluster once. Skip this command if `voting-cluster` already exists.

```bash
kind create cluster --name voting-cluster
```

```bash
kubectl config use-context kind-voting-cluster
kubectl get nodes
kubectl get storageclass standard
```

Continue when the context is `kind-voting-cluster`, the node is Ready and the `standard` StorageClass exists.

### 2. Create the local Secret

Check that Git ignores `secret.yaml`. Keep your existing file if you already configured it.

```bash
git check-ignore -v secret.yaml
(umask 077 && cp -n secret.example.yaml secret.yaml)
nano secret.yaml
```

The lab uses `postgres` for the database and role. Replace the password placeholder locally with the demo value expected by the [sample worker’s connection string](https://github.com/dockersamples/example-voting-app/blob/main/worker/Program.cs). A different password can leave the worker waiting even when PostgreSQL accepts connections.

Keep the demo credential isolated to this lab. Commit only the template. Apply files by name to avoid applying the template over your working Secret.

### 3. Deploy the application

```bash
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml -f secret.yaml -f postgres-pvc.yaml
kubectl apply -f redis-svc.yaml -f postgres-svc.yaml
kubectl apply -f redis.yaml -f postgres.yaml
kubectl rollout status -n voting-app deployment/redis-deployment --timeout=180s
kubectl rollout status -n voting-app deployment/db-deployment --timeout=180s
kubectl apply -f worker.yaml
kubectl apply -f vote-svc.yaml -f result-svc.yaml
kubectl apply -f vote.yaml -f result.yaml
kubectl rollout status -n voting-app deployment/worker-deployment --timeout=180s
kubectl rollout status -n voting-app deployment/vote-deployment --timeout=180s
kubectl rollout status -n voting-app deployment/result-deployment --timeout=180s
kubectl get deployments,pods,svc,pvc -n voting-app
kubectl logs -n voting-app deployment/worker-deployment --tail=10
```

Expect two ready replicas each for Vote and Result, one each for Worker, Redis and PostgreSQL, and a Bound `postgres-pvc`. Look for `Connected to db` in the worker logs. A successful rollout alone cannot confirm that the worker can write votes.

</details>

### Open both pages

Forward [vote-svc](vote-svc.yaml) and [result-svc](result-svc.yaml) in **separate terminals**. Keep both commands running.

```bash
kubectl port-forward -n voting-app service/vote-svc 8080:80
```

```bash
kubectl port-forward -n voting-app service/result-svc 8081:80
```

Open [Vote](http://localhost:8080/) and [Result](http://localhost:8081/). This route selects one pod per Service and bypasses Ingress.

## Verify the behavior

Cast a vote, then run the checks below in another terminal. Change your vote in the same browser and repeat. Watch the live totals and compare the database rows.

```bash
kubectl logs -n voting-app deployment/worker-deployment --tail=10
kubectl exec -n voting-app deployment/db-deployment -- \
  psql -U postgres -d postgres -c 'SELECT id, vote FROM votes ORDER BY id'
```

With the voter cookie intact, the same ID should now have the new choice.

<details>
<summary><strong>Test persistence by replacing the database pod</strong> · interrupts the local database</summary>

Use a disposable lab. Stop voting and record the query result above. Restart the database Deployment while keeping the claim in place.

```bash
kubectl get pods -n voting-app -l app=db
kubectl rollout restart -n voting-app deployment/db-deployment
kubectl rollout status -n voting-app deployment/db-deployment --timeout=180s
kubectl get pods -n voting-app -l app=db
kubectl get pvc -n voting-app postgres-pvc
kubectl exec -n voting-app deployment/db-deployment -- pg_isready -U postgres -d postgres
```

Once the database accepts connections, repeat the SQL query. Confirm a different pod name, the same bound volume and the same vote. The worker and Result may [restart during the outage](TROUBLESHOOTING.md#result-restarts-during-a-database-rollout). Check a fresh vote after recovery.

</details>

## Test Ingress

This optional path reproduces the original lab on a cluster with the community `ingress-nginx` controller already installed. [Kubernetes retired this controller in March 2026](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/). For a fresh lab, the port-forward steps above work without it.

<details>
<summary><strong>Reproduce the host-based routing test</strong></summary>

Check that the `nginx` class points to `k8s.io/ingress-nginx`.

```bash
kubectl get ingressclass nginx
```

Add this entry once to the hosts file on the browser machine.

```text
127.0.0.1 vote.voting.test result.voting.test
```

```bash
kubectl apply -f ingress.yaml
kubectl describe ingress voting-ingress -n voting-app
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8082:80
```

Open [Vote through Ingress](http://vote.voting.test:8082/) and [Result through Ingress](http://result.voting.test:8082/). Change a vote. Confirm that the totals update without a manual refresh. If polling requests return HTTP 400, inspect [session routing](TROUBLESHOOTING.md#results-page-is-blank-with-two-replicas).

</details>

## Lab limits and cleanup

PostgreSQL has a single replica. The local volume survived a pod replacement, but deleting the claim, node or cluster can destroy its data. The sample clients also have fixed connection settings. A shared deployment would need configurable credentials, a maintained ingress controller and tested database recovery.

Press Ctrl+C in the forwarding terminals and remove any temporary hosts entry. This leaves the cluster and its data in place.

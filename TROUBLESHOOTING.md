# Troubleshooting the voting lab

These notes pair symptoms from the local run with the checks that separated possible causes. Use the `kind-voting-cluster` context and the `voting-app` namespace. Keep credentials, session identifiers and raw terminal logs out of public reports.

## Results page is blank with two replicas

**Observed.** The page opened through a direct port-forward. Through Ingress, the browser showed HTTP 400 responses on Socket.IO polling requests and failed WebSocket upgrades. Receiving the initial HTML did not establish that live updates worked.

**Check.** In the browser’s Network panel, filter by `socket.io`. Compare the direct Result port-forward with the Ingress host. Inspect the active backends and affinity settings.

```bash
kubectl get pods -n voting-app -l app=result
kubectl get endpointslices -n voting-app -l kubernetes.io/service-name=result-svc
kubectl describe ingress voting-ingress -n voting-app
```

**Why it happened.** A [Socket.IO polling session](https://socket.io/docs/v4/using-multiple-nodes/) spans multiple HTTP requests. A second pod may receive a session ID that only the first pod knows. The symptom and the replica test support this diagnosis. The lab did not record a per-request upstream trace.

**What worked.** I reduced Result to one replica to isolate the issue, set cookie affinity on the shared Ingress and restored two replicas. In a fresh browser session, changing a vote updated the results without a refresh. Affinity keeps a session on one backend while it is available. It does not replicate session state.

## Worker keeps printing Waiting for db

The worker reported the same message for two separate failures. Checking just the pod status hid the difference.

| Observation | What it established | Action |
| --- | --- | --- |
| `db` returned `NXDOMAIN` while `db-svc` resolved | The hostname expected by the worker was missing | Match the sample’s Service names, `db` and `redis` |
| PostgreSQL returned a password authentication error | The connection reached the server, but login failed | Align the isolated lab credentials with the sample client |
| Worker logged a processed vote and SQL returned the row | The application completed a write | Change the vote and compare the row again |

```bash
kubectl get svc -n voting-app
kubectl run dns-check -n voting-app --image=busybox:1.36 --restart=Never --rm -i \
  -- sh -c 'nslookup db && nslookup redis'
kubectl run db-check -n voting-app --image=postgres:15-alpine --restart=Never --rm -it \
  -- psql -W -h db -U postgres -d postgres -c 'SELECT 1'
```

Enter the lab password at the prompt. A successful `pg_isready` check alone does not test the password. On an initialized PostgreSQL volume, updating a Kubernetes Secret alone does not change the database role’s password. Preserve the volume and coordinate any credential change with the clients.

## PostgreSQL container fails before startup

**Observed.** The image pulled successfully, but the container stayed in `CreateContainerError`. Pod events contained `string field contains invalid UTF-8`.

```bash
kubectl describe pod -n voting-app -l app=db
kubectl describe secret db-secret -n voting-app
```

**Cause and fix.** Three Secret values decoded to invalid UTF-8. They had been supplied as plain strings under `data`. I used quoted strings under `stringData` in the local Secret and recreated the affected container. A ConfigMap uses `data` for plain strings. Avoid printing a Secret as YAML during a recorded session.

## The web page loads without styles

A request to `/vote` initially returned 404. Rewriting the path to `/` made the page reachable, but assets were still requested separately. Inspect the paths, status and content type of JavaScript and CSS responses. An HTML document returned with status 200 is still the wrong response for a stylesheet.

The final Ingress gives each application its own host and preserves paths from `/`. With the controller forwarded to port 8082, check the two routes without changing local DNS.

```bash
curl -fsSI -H 'Host: vote.voting.test' http://127.0.0.1:8082/
curl -fsSI -H 'Host: result.voting.test' http://127.0.0.1:8082/
```

Finish in the browser by checking styling, voting and live results.

## Vote still shows the previous choices

The application reads the two choice labels at startup. Editing a local ConfigMap file alone leaves the cluster unchanged. A running process also retains its original environment.

```bash
kubectl apply -f configmap.yaml
kubectl rollout restart -n voting-app deployment/vote-deployment
kubectl rollout status -n voting-app deployment/vote-deployment --timeout=180s
kubectl exec -n voting-app deployment/vote-deployment -- printenv OPTION_A OPTION_B
```

Compare the output with the page after the rollout finishes. In the lab, changing the labels worked. The change only affects components that read those variables.

## Result restarts during a database rollout

The previous Result container exited with code 1. Its logs showed PostgreSQL error `57P01` and an unhandled client error as the database connection closed. That evidence explains the inspected Result crash. The worker also restarted, but its previous logs were not captured.

```bash
kubectl get pods -n voting-app
kubectl logs -n voting-app -l app=result --previous --prefix --tail=50
kubectl logs -n voting-app deployment/worker-deployment --previous --tail=50
```

Previous logs exist only while a pod retains its previous container. After recovery, cast a fresh vote and confirm the browser changes. A durable application fix would handle disconnects and retry safely.

## PostgreSQL claim stays Pending

```bash
kubectl get storageclass
kubectl describe pvc postgres-pvc -n voting-app
kubectl get pods -n voting-app -l app=db
```

The lab’s `standard` StorageClass uses `WaitForFirstConsumer`. The claim bound after the database pod requested it. If it remains Pending, inspect the claim and pod events for provisioning or scheduling errors. Keep the claim in place. Its reclaim policy is `Delete`.

Return to the [deployment and persistence test](README.md#verify-the-behavior).

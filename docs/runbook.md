# Observability Runbook

Quick reference for investigating alerts and incidents.

---

## PodCrashLooping

```bash
# Which pod is crashing?
kubectl get pods -A | grep -v Running

# Why is it crashing?
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE --previous

# Common causes:
# - OOMKilled → increase memory limits
# - CrashLoopBackOff → check app startup errors in logs
# - ImagePullBackOff → check ECR credentials / image tag
```

---

## NodeHighCPU

```bash
# Which node?
kubectl top nodes

# Which pods are consuming CPU on that node?
kubectl top pods -A --sort-by=cpu | head -20

# Cordon node to stop new pods scheduling there
kubectl cordon NODE_NAME
```

---

## NodeDiskRunningFull

```bash
# Check disk usage per node
kubectl debug node/NODE_NAME -it --image=busybox -- df -h

# Find large files (exec into a pod on that node)
du -sh /var/log/containers/* | sort -rh | head -20

# Force log rotation
kubectl exec -n kube-system $(kubectl get pods -n kube-system -l k8s-app=fluentd -o name | head -1) -- logrotate -f /etc/logrotate.conf
```

---

## ErrorRateTooHigh

```bash
# Check which service is returning 5xx
# In Grafana → Golden Signals dashboard → filter by namespace

# Check recent logs for errors
kubectl logs -l app=YOUR_APP -n NAMESPACE --since=10m | grep ERROR

# Roll back if recent deploy caused it
argocd app rollback APP_NAME
```

---

## Silencing an Alert (planned maintenance)

```bash
# Via Alertmanager UI (port-forward first)
kubectl port-forward svc/prometheus-stack-alertmanager 9093:9093 -n monitoring

# Or via amtool CLI
amtool silence add \
  alertname="NodeHighCPU" \
  --duration=2h \
  --comment="Planned maintenance window"
```

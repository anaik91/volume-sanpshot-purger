
# Kubernetes VolumeSnapshot Purger CronJob
This repository contains a Kubernetes CronJob designed to automatically purge old VolumeSnapshot objects based on a configurable retention period. This helps manage storage costs and API clutter by cleaning up backups that are no longer needed.

## Overview
In a Kubernetes environment where VolumeSnapshots are used for backups, they can accumulate quickly. Without a cleanup strategy, this can lead to:
Exceeding storage quotas on your storage backend.
A cluttered Kubernetes API, making it difficult to manage snapshots manually.
Increased costs.
This CronJob runs on a defined schedule, lists all VolumeSnapshots in a specified scope (single namespace or cluster-wide), and deletes any that are older than a set retention period.

## Features
* Automated Cleanup: Runs automatically on a cron schedule.
* Configurable Retention: Easily set the number of days to keep snapshots.
* Namespace-Scoped or Cluster-Wide: Can be configured to operate within a single namespace (for security) or across all namespaces (for centralized management).
* RBAC Secured: Follows the principle of least privilege by using a dedicated ServiceAccount with minimal, specific permissions.
* Lightweight: Uses a standard bitnami/kubectl container image with a robust shell script.

## Prerequisites
* A running Kubernetes cluster.
* kubectl installed on your local machine to apply the manifests.
* The Volume Snapshot CRDs and Controller must be installed in your cluster. You can verify this by checking for the volumesnapshots.snapshot.storage.k8s.io CRD:
    ```bash
    kubectl get crd volumesnapshots.snapshot.storage.k8s.io
    ```
* Permissions to create ServiceAccount, Role, RoleBinding, and CronJob resources in the target namespace.

## Deployment & Configuration
This guide focuses on the recommended single-namespace deployment.
1. Choose and Customize the Manifest
The primary manifest is snapshot-purger-namespaced.yaml.
Before deploying, you must customize the following values:

* `RETENTION_DAYS`: In the env section of the CronJob, set the value to the number of days you wish to retain snapshots.
* `schedule`: (Optional) In the spec section of the CronJob, change the cron schedule to suit your needs. You can use crontab.guru to help build a valid schedule string.

2. Apply the Manifest
Once customized, apply the manifest to your cluster:

``` bash
kubectl apply -f backup_retention_policy.yaml
```
This will create the ServiceAccount, Role, RoleBinding, and CronJob in the specified namespace.

## Verification and Testing

### Check Resource Creation
Verify that all resources were created successfully in your target namespace:

```bash
kubectl get cronjob,role,rolebinding,serviceaccount -n apigee
```

### Manually Trigger for Testing
Instead of waiting for the schedule, you can create a one-off Job from the CronJob template to test it immediately.
```bash
kubectl create job manual-purge-test --from=cronjob/cassandra-snapshot-purger -n apigee
```

### Check the Logs
Find the pod created by the manual job and inspect its logs to see what it did.
```bash
# 1. Find the pod name (it will start with 'manual-purge-test-')
kubectl get pods -n apigee | grep manual-purge-test

# 2. View the logs of that pod
kubectl logs <pod-name-from-above> -n apigee
```

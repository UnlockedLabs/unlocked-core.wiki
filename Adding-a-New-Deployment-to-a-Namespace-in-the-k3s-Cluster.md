# Adding a New Deployment to a Namespace in the k3s Cluster

This page is a step-by-step guide for **standing up a new environment** as its own namespace inside the k3s staging cluster. Follow this process whenever you need to add a new deployment (e.g. `trial`, `preview`) alongside the existing ones.

> The commands below use **`trial`** as the example namespace and reuse **`preview`** / **`demo`** as sources. Substitute your own environment names throughout.

---

## Table of Contents

- [Purpose](#purpose)
- [Steps Overview](#steps-overview)
- [Step 1: Create the Deployment Chart](#step-1-create-the-deployment-chart)
- [Step 2: Set Up Folders on the EC2 Node](#step-2-set-up-folders-on-the-ec2-node)
- [Step 3: Copy the Database](#step-3-copy-the-database)
- [Step 4: Create, Sync, and Mount the S3 Bucket](#step-4-create-sync-and-mount-the-s3-bucket)
- [Step 5: Configure the ECR Secret Refresh (crontab)](#step-5-configure-the-ecr-secret-refresh-crontab)
- [Step 6: Reuse Shared Secrets](#step-6-reuse-shared-secrets)
- [Step 7: Create the Namespace](#step-7-create-the-namespace)
- [Step 8: Install with Helm](#step-8-install-with-helm)
- [Step 9: Run the SQL Script](#step-9-run-the-sql-script)
- [Step 10: Validation](#step-10-validation)

---

## Purpose

- **Add a New Environment:** Deploy a fresh copy of UnlockEdv2 into its own namespace.
- **Isolate by Namespace:** Keep the new environment scoped and separate from existing deployments.
- **Reuse the Existing Pattern:** Base the new chart, folders, database, and buckets on an existing environment rather than building from scratch.

---

## Steps Overview

1. Create the deployment chart/scripts, using an existing environment as reference.
2. Set up the required folders on the EC2 node (see `values.yaml`).
3. Copy the database from an existing environment.
4. Create the S3 bucket, sync contents, add the new mount to `mounts3.sh`, and restart the mount.
5. Add the ECR secret refresh to crontab.
6. Reuse the existing shared secrets.
7. Create the namespace for the new environment.
8. Install the chart with Helm into the new namespace.
9. Run the environment's SQL script.

---

## Step 1: Create the Deployment Chart

Create the chart and deployment files for the new environment, using an existing environment's chart as a reference. Copy an existing environment directory and adjust namespace, hostnames, bucket names, and folder paths for the new one.

---

## Step 2: Set Up Folders on the EC2 Node

The chart expects certain hostPath directories to already exist on the node. Check `values.yaml` for the full list of paths, then create them on the EC2 instance before installing.

---

## Step 3: Copy the Database

Copy the data directory from a source environment to the new one:

```bash
sudo cp -a demo preview
```

> Replace `demo` (source) and `preview` (destination) with the appropriate environments.

---

## Step 4: Create, Sync, and Mount the S3 Bucket

Create the new bucket and sync the source environment's contents into it:

```bash
aws s3 sync s3://unlockedv2-preview s3://unlockedv2-trial
```

Before restarting the mount, add the new folder to `/usr/bin/mounts3.sh` so it gets mounted. Inspect the current script and add an entry for the new environment, following the same pattern as the existing ones:

```bash
cat /usr/bin/mounts3.sh        # review existing mount entries
sudo vi /usr/bin/mounts3.sh    # add the entry for the new environment
```

With the new mount entry in place, restart the mount:

```bash
sudo systemctl restart mounts3
```

---

## Step 5: Configure the ECR Secret Refresh (crontab)

ECR login tokens expire (~12h), so the `ecr-secret` for the namespace must be refreshed on a schedule. Edit the crontab:

```bash
crontab -e
```

Add an entry that deletes and recreates the pull secret for the new namespace (use full paths to `kubectl` and `aws` in the actual crontab line):

```bash
kubectl delete secret ecr-secret --ignore-not-found -n trial && \
kubectl create secret docker-registry ecr-secret \
  --docker-username=AWS \
  --docker-email=none \
  --docker-password=$(aws ecr get-login-password --region us-west-2) \
  --docker-server=239442854891.dkr.ecr.us-west-2.amazonaws.com \
  --namespace=trial
```

---

## Step 6: Reuse Shared Secrets

The new environment reuses the existing **`v2-secrets`** that are already present in the cluster — no new secret creation required for these.

---

## Step 7: Create the Namespace

Create the namespace for the new environment before installing the chart:

```bash
kubectl create namespace trial
```

---

## Step 8: Install with Helm

From the directory containing `Chart.yaml` and `values.yaml`, install the chart into the new namespace:

```bash
helm install unlockedv2 . -n trial
```

---

## Step 9: Run the SQL Script

Run the environment's SQL script against the new database to finish initializing it (the `trial` script in this example).

---

## Step 10: Validation

After the install completes, confirm the environment is healthy:

1. Check that pods are running:
   ```bash
   kubectl -n trial get pods
   ```
2. Confirm PVCs are bound and the ingress exists:
   ```bash
   kubectl -n trial get pvc
   kubectl -n trial get ingress
   ```
3. Verify the app responds and behaves as expected in the new environment.

---

**Success:** The new environment is now running in its own namespace, with its own database, S3 bucket, and refreshed ECR pull secret.
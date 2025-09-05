# Updating Kiwix URL in a Running Deployment

This page provides a step-by-step guide for updating the Kiwix server URL in the `unlockedv2` deployment. You should follow these instructions when the Kiwix URL changes, making sure both the environment configuration and database references remain in sync.

---

## Table of Contents

- [Purpose](#purpose)  
- [Steps Overview](#steps-overview)  
- [Step 1: Update Deployment Environment Variable](#step-1-update-deployment-environment-variable)  
- [Step 2: Update Kiwix URL in Database](#step-2-update-kiwix-url-in-database)  
- [Step 3: Run Scraper Cron Job](#step-3-run-scraper-cron-job)  
- [Validation](#validation)  

---

## Purpose

- **Keep Deployment in Sync:** Make sure the application points to the correct Kiwix URL.  
- **Database Consistency:** Update the `open_content_providers` table so scheduled cron jobs continue working.  
- **Immediate Sync:** Run the `tasks.scrape_kiwix` cron job to apply the new URL immediately.  

---

## Steps Overview

1. Update the Kiwix URL in the deployment environment variable.  
2. Update the Kiwix URL in the database.  
3. Run the cron job `tasks.scrape_kiwix` to refresh content.  

---

## Step 1: Update Deployment Environment Variable

Update the deployment to use the new Kiwix URL:

```
kubectl set env deployment server KIWIX_SERVER_URL=<kiwix_url>
```

If you encounter image pull errors, refresh the ECR secret and restart the deployment:

```
kubectl delete secret --ignore-not-found ecr-secret
kubectl create secret docker-registry ecr-secret --docker-username=AWS --docker-email=none --docker-password=$(aws ecr get-login-password)   --docker-server=239442854891.dkr.ecr.us-west-2.amazonaws.com
```

Then restart the deployment:

```
kubectl rollout restart deployment server
```

---

## Step 2: Update Kiwix URL in Database

Update the database so the cron job uses the new URL.

Log onto the postgres pod:

```
kubectl exec -it <postgres_pod> -- sh
```

Open the psql shell and run the update query:

```
update open_content_providers set url = '<new_kiwix_url>' where id = <provider_id>;
```

Retrieve the cron job ID:

```
SELECT * FROM cron_jobs;
```

---

## Step 3: Run Scraper Cron Job

Use `nats-box` to manually trigger the `tasks.scrape_kiwix` job.

Start a temporary `nats-box` pod:

```
kubectl run nats-box --rm -it --image=natsio/nats-box:latest --command -- /bin/sh
```

Inside the pod, publish the job message:

```
nats pub --server=nats://nats:4222 --user=unlocked --password=dev tasks.scrape_kiwix '{"job_id":"<cron_job_id>", "open_content_provider_id":<provider_id>}'
```

---

## Validation
If all steps complete successfully, the deployment should now be using the updated Kiwix URL.
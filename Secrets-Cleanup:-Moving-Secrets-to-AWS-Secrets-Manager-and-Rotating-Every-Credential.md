# Secrets Cleanup: Moving Secrets to AWS Secrets Manager and Rotating Every Credential

This page documents **how we removed every password from git, moved them into AWS Secrets Manager, and rotated them** across all 8 sites (EN-170, EN-171, epic EN-165). It is also the reference for working with secrets and databases from now on.

> **Never put a secret value in git, Jira, Slack, chat or this wiki.** A value that ends up anywhere else counts as leaked and must be rotated.

---

## Table of Contents

- [Purpose](#purpose)
- [How Secrets Work Now](#how-secrets-work-now)
- [Steps Overview](#steps-overview)
- [Step 1: Give Each EC2 Instance Its Own IAM Role](#step-1-give-each-ec2-instance-its-own-iam-role)
- [Step 2: Start a Session and Load the Helpers](#step-2-start-a-session-and-load-the-helpers)
- [Step 3: Change the Sandbox Charts](#step-3-change-the-sandbox-charts)
- [Step 4: Rotate a Sandbox Namespace](#step-4-rotate-a-sandbox-namespace)
- [Step 5: Change the Prod Charts](#step-5-change-the-prod-charts)
- [Step 6: Rotate a Prod Site](#step-6-rotate-a-prod-site)
- [Step 7: Validation](#step-7-validation)
- [Accessing the Databases](#accessing-the-databases)
- [Day-to-Day Secret Tasks](#day-to-day-secret-tasks)
- [Issues Found and Lessons Learned](#issues-found-and-lessons-learned)
- [Open Follow-ups](#open-follow-ups)

---

## Purpose

- **Remove secrets from git:** `production_scripts` and `sandbox_env_scripts` had plaintext passwords, DSNs, Kratos secrets and cookies committed.
- **Rotate everything:** every committed value got a new one, so the old values in git history are useless.
- **Isolate sites:** each site has its own passwords and can only read its own secrets. Before this, the Kratos secrets were the same at all 8 sites and all instances shared one IAM role.

| Site | Type | Region | Namespace | Helm release | Rotated |
| --- | --- | --- | --- | --- | --- |
| staging | sandbox | us-west-2 | staging | unlockedv2 | 2026-10-06 |
| demo | sandbox | us-west-2 | demo | unlockedv2 | 2026-10-06 |
| preview | sandbox | us-west-2 | preview | unlockedv2 | 2026-10-07 |
| trial | sandbox | us-west-2 | trial | unlockedv2 | 2026-10-07 |
| mocode | prod | us-east-2 | default | unlockedv2 | 2026-10-07 |
| alaska | prod | us-west-2 | default | unlockedv2 | 2026-10-07 |
| stlouis | prod | us-east-2 | default | unlockedv2 | 2026-10-07 |
| maine | prod | us-east-1 | default | maine-beta | 2026-10-07 |

---

## How Secrets Work Now

```
  Git (Helm charts)          AWS Secrets Manager (us-west-2)        k3s cluster
  ─────────────────          ───────────────────────────────        ─────────────────────────────
  secretKeyRef only   ──►    unlocked/<site>/app            ──►     k8s Secret core-secrets   ──► pods
  (no values)                ├─ core-secrets   (group)   sm2k8s     k8s Secret kratos-secrets ──► kratos
                             ├─ kratos-secrets            (ESO       k8s Secret ...
                             └─ ...                        later)
```

- **AWS Secrets Manager holds the master copy.** Each site has **one** secret, `unlocked/<site>/app`. Shared values live in `unlocked/shared/app`.
- **The secret is a JSON object of groups.** Each group name is a k8s Secret name, and its keys are that Secret's keys exactly.
- **k3s has its own copy** as normal k8s Secrets. `sm2k8s` copies a group in by hand today; External Secrets Operator will do it automatically (EN-172).
- **Pods never call Secrets Manager.** If AWS is unreachable, running sites keep working. A change in Secrets Manager does nothing until it is copied into k3s and the pods restart.
- **Region:** every secret lives in **us-west-2**, account `239442854891`, whatever region the site runs in.
- **Cost:** $0.40 per secret per month, about $3.60/month for all 9.

**Sandbox groups** (`unlocked/staging/app`, `/demo/app`, `/preview/app`, `/trial/app`):

| Group = k8s Secret | Keys | Used by |
| --- | --- | --- |
| `core-secrets` | `APP_KEY`, `DB_PASSWORD`, `NATS_PASSWORD`, `ORY_TOKEN`, `KOLIBRI_DB_PASSWORD` | server, provider-service, postgres, nats, kolibri |
| `kratos-secrets` | `DSN`, `SECRETS_COOKIE`, `SECRETS_CIPHER` | kratos, kratos-migrate |
| `hydra-secrets` | `DSN`, `SECRETS_SYSTEM`, `OIDC_SUBJECT_IDENTIFIERS_PAIRWISE_SALT` | hydra, hydra-migrate |
| `kolibri-secrets` | `CLIENT_SECRET`, `options.ini` | kolibri |
| `tutor-db` | `DATABASE_URL` | tutor-service (staging and demo only) |
| `postgres-roles` | `UNLOCKED`, `KRATOS`, `HYDRA`, `KETO`, `KOLIBRI`, `TUTOR` | Record only, never copied to k8s |

**Prod groups** (`unlocked/mocode/app`, `/alaska/app`, `/stlouis/app`, `/maine/app`):

| Group = k8s Secret | Keys | Used by |
| --- | --- | --- |
| `server-dsn` | `SERVER_DSN` | server, provider-service |
| `kratos-dsn` | `KRATOS_DSN` | kratos, kratos-migrate |
| `hydra-token` | `HYDRA_TOKEN` | server (no Hydra runs in prod) |
| `core-secrets` | `NATS_PASSWORD` | nats, server, provider-service |
| `kratos-secrets` | `SECRETS_COOKIE`, `SECRETS_CIPHER` | kratos |

**Shared:** `unlocked/shared/app`, group `ytdlp-cookies`, key `cookies.txt`. It becomes the `ytdlp-cookies` k8s Secret on every site. All sites use Alaska's YouTube cookies.

**Prod has no `APP_KEY`.** It only encrypts stored LMS keys, and nothing relies on it in prod today.

---

## Steps Overview

1. Give each EC2 instance its own IAM role that can only reach its own secrets.
2. Start an SSM session on the node and paste the helper functions.
3. Change the sandbox charts so every password comes from a k8s Secret.
4. Rotate each sandbox namespace: new values into Secrets Manager, new DB passwords, new k8s Secrets, `helm upgrade`.
5. Change the prod charts the same way, and turn on NATS auth.
6. Rotate each prod site in a short maintenance window.
7. Validate each site.

---

## Step 1: Give Each EC2 Instance Its Own IAM Role

All instances used to share one role, `ec2_ssm_role`. Each instance now has its own role with the same permissions plus its own secrets. Do this in the AWS console with your own login.

| Instance | Role | Secrets it can use |
| --- | --- | --- |
| sandbox (all 4 namespaces) | `unlocked-node-sandbox-role` | `unlocked/{staging,preview,trial,demo}/*`, read `unlocked/shared/*` |
| alaska | `unlocked-node-alaska-role` | `unlocked/alaska/*`, read and write `unlocked/shared/*` |
| mocode | `unlocked-node-mocode-role` | `unlocked/mocode/*`, read `unlocked/shared/*` |
| stlouis | `unlocked-node-stlouis-role` | `unlocked/stlouis/*`, read `unlocked/shared/*` |
| maine | `unlocked-node-maine-role` | `unlocked/maine/*`, read `unlocked/shared/*` |

1. **Base policy (once):** IAM → Policies → Create policy → JSON. Paste the merged inline statements from `ec2_ssm_role` and name it `unlocked-node-base`.
2. **Create the role:** IAM → Roles → Create role → Trusted entity *AWS service*, use case **EC2**. Attach `unlocked-node-base` and every AWS-managed policy `ec2_ssm_role` had, including **`AmazonSSMManagedInstanceCore`** (without it you lose SSM access). Name it `unlocked-node-<site>-role`.
3. **Add the secrets policy** as an inline policy. Keep the region **us-west-2** even for sites in us-east:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "RotateOwnSecrets",
         "Effect": "Allow",
         "Action": ["secretsmanager:CreateSecret", "secretsmanager:PutSecretValue",
                    "secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
         "Resource": "arn:aws:secretsmanager:us-west-2:239442854891:secret:unlocked/<site>/*"
       },
       {
         "Sid": "ReadSharedSecrets",
         "Effect": "Allow",
         "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
         "Resource": "arn:aws:secretsmanager:us-west-2:239442854891:secret:unlocked/shared/*"
       }
     ]
   }
   ```

   - Sandbox lists the four namespace paths instead of one site.
   - Only Alaska's role also has `unlocked/shared/*` in the write statement.
   - The trailing `*` is required: Secrets Manager adds a random suffix to every ARN.
4. **Switch the instance:** EC2 → Instances → *instance* → Actions → Security → **Modify IAM role** → pick the role → Update. No reboot, no downtime.
5. **Check on the node:** `aws sts get-caller-identity --query Arn --output text` ends in `assumed-role/unlocked-node-<site>-role/i-...`. SSM still connects, pods still pull images.

**Rollback:** Modify IAM role back to `ec2_ssm_role`. It works from the console even if SSM is broken.

---

## Step 2: Start a Session and Load the Helpers

All secret work runs **on the site's EC2 instance**, in an SSM session, as root, in bash.

1. Connect: `aws ssm start-session --target <instance-id>` (add `--region us-east-2` or `--region us-east-1` for those sites).
2. Run `sudo -i` **on its own line.** Pasted together with the block below, it opens a new shell and the rest of the paste is lost.
3. Make sure `jq` exists: `command -v jq || apt-get install -y jq`.
4. Paste this block. These are **shell functions, not installed commands**, so paste them again in every new session.

```bash
unset HISTFILE                                   # nothing from this session goes to ~/.bash_history
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml      # so kubectl and helm find the cluster
export AWS_REGION=us-west-2                      # all secrets live in us-west-2

# Write a JSON secret from stdin. Creates it the first time, adds a new version after that.
sm-put() {   # usage: <json> | sm-put <site> app
  local id="unlocked/$1/$2"
  if aws secretsmanager describe-secret --secret-id "$id" </dev/null >/dev/null 2>&1; then
    aws secretsmanager put-secret-value --secret-id "$id" --secret-string file:///dev/stdin >/dev/null
  else
    aws secretsmanager create-secret --name "$id" --secret-string file:///dev/stdin >/dev/null
  fi && echo "saved $id"
}

# Print a site's whole JSON.
sm-get() {   # usage: sm-get <site>
  aws secretsmanager get-secret-value --secret-id "unlocked/$1/app" --query SecretString --output text
}

# Change one key. The value comes from $NEW, never the command line. ADD=1 to add a new key.
sm-set() {   # usage: export NEW=...; sm-set <site> <group> <KEY>
  [ -n "$NEW" ] || { echo "export NEW first"; return 1; }
  local cur; cur=$(sm-get "$1") || return 1
  if [ -z "$ADD" ] && ! jq -e --arg g "$2" --arg k "$3" '.[$g] | has($k)' <<<"$cur" >/dev/null 2>&1; then
    echo "no key $3 in group $2 of $1 (ADD=1 to create it)"; return 1
  fi
  jq --arg g "$2" --arg k "$3" '.[$g][$k] = env.NEW' <<<"$cur" | sm-put "$1" app
}

# Copy one group into the k8s Secret of the same name.
sm2k8s() {   # usage: sm2k8s <site> <group> <namespace>
  sm-get "$1" | jq -e --arg g "$2" --arg ns "$3" \
    '.[$g] // error("no group \($g)") | {apiVersion:"v1",kind:"Secret",type:"Opaque",metadata:{name:$g,namespace:$ns},stringData:.}' \
  | kubectl apply --server-side --force-conflicts -f -
}

# Sandbox: run SQL from stdin as the postgres superuser inside the namespace's Postgres pod.
sandbox-psql() {   # usage: <sql> | sandbox-psql <namespace> <db>
  kubectl exec -i -n "$1" deploy/postgres -- psql -v ON_ERROR_STOP=1 -U unlocked -d "$2"
}

# Prod: run SQL from stdin with the DSN from a k8s Secret, in a throwaway pod.
dsn-psql() {   # usage: <sql> | dsn-psql <namespace> <secret> <key>
  local spec
  spec=$(printf '{"spec":{"containers":[{"name":"pg","image":"postgres:16","stdin":true,"stdinOnce":true,"command":["sh","-c","exec psql -v ON_ERROR_STOP=1 $%s"],"envFrom":[{"secretRef":{"name":"%s"}}]}]}}' "$3" "$2")
  kubectl run pg-rotate -n "$1" --rm -i --quiet --restart=Never --image=postgres:16 --overrides="$spec"
}

# Prod: interactive psql with the DSN from a k8s Secret. You never see the password.
db-shell() {   # usage: db-shell <namespace> [secret] [key]
  local secret=${2:-server-dsn} key=${3:-SERVER_DSN} spec
  spec=$(printf '{"spec":{"containers":[{"name":"pg","image":"postgres:16","stdin":true,"tty":true,"command":["sh","-c","exec psql $%s"],"envFrom":[{"secretRef":{"name":"%s"}}]}]}}' "$key" "$secret")
  kubectl run pg-shell -n "$1" --rm -it --restart=Never --image=postgres:16 --overrides="$spec"
}
```

5. Check them: `type sm-put sm-get sm-set sm2k8s sandbox-psql dsn-psql db-shell`. Each should say "is a function".
6. Set the site and **check both are set**. An empty `SITE` makes the helpers fail with `AccessDenied ... unlocked//app`:

   ```bash
   NS=<namespace>; SITE=<site>
   echo "NS=$NS SITE=$SITE"
   ```

When you're done, `exit` twice so the values leave memory.

---

## Step 3: Change the Sandbox Charts

Each namespace's chart in `sandbox_env_scripts/<ns>/templates/` was edited in place. The charts differ, so changes are made per chart, never copied between them.

| File | Change |
| --- | --- |
| `server-deployment.yaml` | `APP_KEY`, `DB_PASSWORD`, `NATS_PASSWORD`, `ORY_TOKEN` from `core-secrets`; `YOUTUBE_API_KEY` removed (no code reads it) |
| `provider-service-deployment.yaml` | `APP_KEY`, `DB_PASSWORD`, `NATS_PASSWORD`, `KOLIBRI_DB_PASSWORD` from `core-secrets`; cookies volume becomes Secret `ytdlp-cookies` |
| `postgres-deployment.yaml` | `POSTGRES_PASSWORD` from `core-secrets/DB_PASSWORD` |
| `nats-config.yaml`, `nats-deployment.yaml` | `password: $NATS_PASSWORD`; env from `core-secrets` |
| `kratos-config.yaml` | `dsn` and `secrets:` removed; `leak_sensitive_values: false` |
| `kratos-deployment.yaml`, `kratos-migration-job.yaml` | `DSN`, `SECRETS_COOKIE`, `SECRETS_CIPHER` from `kratos-secrets` |
| `hydra-config.yaml` | `secrets.system` and the pairwise salt removed; `leak_sensitive_values: false` |
| `hydra-deployment.yaml`, `hydra-migration-job.yaml` | `DSN`, `SECRETS_SYSTEM`, `OIDC_SUBJECT_IDENTIFIERS_PAIRWISE_SALT` from `hydra-secrets` |
| `kolibri-deployment.yaml` | `CLIENT_SECRET` from `kolibri-secrets`; `options.ini` mounted from `kolibri-secrets`; `KOLIBRI_DATABASE_PASSWORD` from `core-secrets` (the image bakes in an old value) |
| `postgres-init-configMap.yml` | passwords replaced with a placeholder pointing to group `postgres-roles` |
| `v2-shared-secrets.yaml`, `kolibri-config.yaml`, `ytdlp-cookies-config.yaml` | deleted |

Check the chart renders with `helm template unlockedv2 <ns>`, commit it, then pull it onto the sandbox node.

---

## Step 4: Rotate a Sandbox Namespace

Sandbox is **one k3s cluster** on one EC2 instance. Each namespace runs its own Postgres pod. Order: staging, demo, preview, trial. About an hour each, with about 15 minutes of downtime; everyone gets logged out.

### 4a. Prep (the site stays up)

Start a session (Step 2) with `NS=<namespace>; SITE=$NS`.

1. **`APP_KEY` check.** If rows come back, collect those LMS keys from the LMS admin first; they get re-entered after the cutover.

   ```bash
   echo "SELECT id, name, type FROM provider_platforms WHERE access_key IS NOT NULL AND access_key <> '' AND deleted_at IS NULL;" | sandbox-psql $NS unlocked
   ```

2. **Back up** the namespace. Keep the passphrase in your password manager:

   ```bash
   mkdir -p /root/secrets-backup && chmod 700 /root/secrets-backup
   kubectl get secret,cm -n $NS -o yaml | openssl enc -aes-256-cbc -pbkdf2 -out /root/secrets-backup/$NS-$(date +%F).yaml.enc
   ```

3. **Generate and save the new values.** This reads the old Kolibri `options.ini` and the Hydra salt while they still exist; `helm upgrade` removes them.

   ```bash
   KOLIBRI_CLIENT_ID=$(kubectl get deploy kolibri -n $NS -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="CLIENT_ID")].value}')
   export OIDC_SUBJECT_IDENTIFIERS_PAIRWISE_SALT=$(kubectl get cm hydra-config -n $NS -o json | jq -r '.data["hydra.yml"]' | sed -nE 's/^[[:space:]]*salt:[[:space:]]*([^[:space:]]+).*/\1/p')

   for v in APP_KEY DB_PASSWORD NATS_PASSWORD ORY_TOKEN KRATOS_DB HYDRA_DB KETO_DB KOLIBRI_DB TUTOR_DB \
            SECRETS_COOKIE SECRETS_SYSTEM KOLIBRI_CLIENT_SECRET; do
     export "$v=$(openssl rand -hex 32)"
   done
   export SECRETS_CIPHER=$(openssl rand -hex 16)    # Kratos rejects a cipher over 32 characters
   export NATS_PASSWORD="n$NATS_PASSWORD"           # the letter stops NATS reading it as a number
   export KOLIBRI_DB_PASSWORD="$KOLIBRI_DB"

   export OPTIONS_INI=$(kubectl get cm kolibri-config -n $NS -o json | jq -r '.data["options.ini"]
       | sub("CLIENT_SECRET=.*"; "CLIENT_SECRET=" + env.KOLIBRI_CLIENT_SECRET)
       | sub("DATABASE_PASSWORD = .*"; "DATABASE_PASSWORD = " + env.KOLIBRI_DB_PASSWORD)')

   jq -n --arg ns "$NS" '{
     "core-secrets":    {APP_KEY:env.APP_KEY, DB_PASSWORD:env.DB_PASSWORD, NATS_PASSWORD:env.NATS_PASSWORD,
                         ORY_TOKEN:env.ORY_TOKEN, KOLIBRI_DB_PASSWORD:env.KOLIBRI_DB_PASSWORD},
     "kratos-secrets":  {DSN:"postgres://kratos:\(env.KRATOS_DB)@postgres:5432/kratos?sslmode=prefer&max_conns=20&max_idle_conns=4",
                         SECRETS_COOKIE:env.SECRETS_COOKIE, SECRETS_CIPHER:env.SECRETS_CIPHER},
     "hydra-secrets":   {DSN:"postgres://hydra:\(env.HYDRA_DB)@postgres:5432/hydra?sslmode=prefer&max_conns=20&max_idle_conns=4",
                         SECRETS_SYSTEM:env.SECRETS_SYSTEM, OIDC_SUBJECT_IDENTIFIERS_PAIRWISE_SALT:env.OIDC_SUBJECT_IDENTIFIERS_PAIRWISE_SALT},
     "kolibri-secrets": {CLIENT_SECRET:env.KOLIBRI_CLIENT_SECRET, "options.ini":env.OPTIONS_INI},
     "postgres-roles":  {UNLOCKED:env.DB_PASSWORD, KRATOS:env.KRATOS_DB, HYDRA:env.HYDRA_DB, KETO:env.KETO_DB,
                         KOLIBRI:env.KOLIBRI_DB, TUTOR:env.TUTOR_DB}
   } + (if $ns == "staging" or $ns == "demo"
        then {"tutor-db": {DATABASE_URL:"postgres://tutor:\(env.TUTOR_DB)@postgres:5432/unlocked"}}
        else {} end)' | sm-put $SITE app

   sm-get $SITE | jq -c keys            # 5 groups, or 6 with tutor-db
   sm2k8s shared ytdlp-cookies $NS
   ```

   Before saving, check that `[ -n "$OIDC_SUBJECT_IDENTIFIERS_PAIRWISE_SALT" ] && echo ok` prints `ok` and that `grep -c '^CLIENT_SECRET=' <<<"$OPTIONS_INI"` prints `1`.

### 4b. Cutover (about 15 minutes down)

```bash
# 1. Stop the apps (tutor-service: staging and demo only)
kubectl scale deploy server provider-service kolibri -n $NS --replicas=0
kubectl scale deploy tutor-service -n $NS --replicas=0

# 2. New DB role passwords
printf "ALTER ROLE unlocked PASSWORD '%s';\nALTER ROLE kratos PASSWORD '%s';\nALTER ROLE hydra PASSWORD '%s';\nALTER ROLE keto PASSWORD '%s';\nALTER ROLE kolibri PASSWORD '%s';\n" \
    "$DB_PASSWORD" "$KRATOS_DB" "$HYDRA_DB" "$KETO_DB" "$KOLIBRI_DB" | sandbox-psql $NS unlocked
printf "ALTER ROLE tutor PASSWORD '%s';\n" "$TUTOR_DB" | sandbox-psql $NS unlocked   # staging and demo only

# 3. Kolibri's OAuth client: new secret in Hydra and in UnlockEd's copy
kubectl port-forward -n $NS svc/hydra 4445:4445 >/dev/null & PF=$!; sleep 3
printf '[{"op":"replace","path":"/client_secret","value":"%s"}]' "$KOLIBRI_CLIENT_SECRET" \
| curl -sf -X PATCH -H 'Content-Type: application/json' --data-binary @- "http://localhost:4445/admin/clients/$KOLIBRI_CLIENT_ID" | jq .client_id
printf "UPDATE oidc_clients SET client_secret = '%s' WHERE client_id = '%s';\n" "$KOLIBRI_CLIENT_SECRET" "$KOLIBRI_CLIENT_ID" | sandbox-psql $NS unlocked
kill $PF

# 4. Hydra's signing keys are encrypted with the old system secret; Hydra makes new ones on start
echo 'DELETE FROM hydra_jwk;' | sandbox-psql $NS hydra

# 5. Load the new k8s Secrets
for g in core-secrets kratos-secrets hydra-secrets kolibri-secrets; do sm2k8s $SITE $g $NS; done
sm2k8s $SITE tutor-db $NS   # staging and demo only

# 6. Deploy and start
kubectl delete job kratos-migrate hydra-migrate -n $NS --ignore-not-found
helm upgrade unlockedv2 <path-to-sandbox_env_scripts>/$NS -n $NS
kubectl scale deploy server provider-service kolibri -n $NS --replicas=1
kubectl scale deploy tutor-service -n $NS --replicas=1   # staging and demo only
```

Then run the checks in Step 7. On demo, delete the hand-made `v2-shared-secrets` Secret; helm doesn't own it.

---

## Step 5: Change the Prod Charts

Prod already used k8s Secrets for the DSNs, so the change is smaller. Each site's chart in `production_scripts/<site>/templates/` was edited in place.

| File | Change |
| --- | --- |
| `kratos-config.yaml` | the `dsn:` line (it held the RDS password) and the `secrets:` block removed; `leak_sensitive_values: false` |
| `kratos-deployment.yaml` | `SECRETS_COOKIE`, `SECRETS_CIPHER` added from `kratos-secrets` (`DSN` already came from `kratos-dsn`) |
| `nats-config.yaml` | **auth turned on**: `authorization { user: unlocked, password: $NATS_PASSWORD }`. Prod NATS accepted anyone before. |
| `nats-deployment.yaml` (a StatefulSet) | `NATS_PASSWORD` env from `core-secrets` |
| `server-deployment.yaml` | `NATS_PASSWORD` from `core-secrets` |
| `provider-service-deployment.yaml` | `NATS_PASSWORD` from `core-secrets`; `KOLIBRI_DB_PASSWORD` removed (prod has no Kolibri); cookies volume becomes Secret `ytdlp-cookies` |
| `ytdlp-cookies-config.yaml` | deleted |

Check with `helm template <release> <site>`, commit, and pull onto the site's node. **Don't run `helm upgrade` outside the window.** The chart needs `core-secrets`, `kratos-secrets` and `ytdlp-cookies`, which only exist after Step 6a; deployed early, pods sit in `CreateContainerConfigError`.

---

## Step 6: Rotate a Prod Site

Each prod state is its own EC2 instance running single-node k3s, with its database on **RDS**. Order: mocode, alaska, stlouis, maine. About 10–15 minutes of downtime each; everyone gets logged out.

| Site | RDS instance | App DB user | Helm release |
| --- | --- | --- | --- |
| mocode | `unlockedv2-mocode-encrypted-backup` (us-east-2) | `unlockedv2` (RDS master user) | `unlockedv2` |
| alaska | `alaska-encrypted-backup` (us-west-2) | `unlockedv2` (RDS master user) | `unlockedv2` |
| stlouis | `unlockedv2-stlouis-encrypted-backup` (us-east-2) | `unlockedv2` (RDS master user) | `unlockedv2` |
| maine | `encrypted-backup` (us-east-1) | `unlocked` | `maine-beta` |

All prod sites use namespace `default`. Kratos uses its own `kratos` user on the same RDS instance. Every RDS master password is **self-managed** (no Secrets Manager ARN), and `log_statement` is the engine default (`none`), so the new passwords are not logged.

### 6a. Pre-checks and prep (the site stays up)

Start a session (Step 2), then:

```bash
kubectl get deploy -A | grep -w server                   # namespace: default
NS=default; SITE=<site>; echo "NS=$NS SITE=$SITE"
helm list -n $NS                                         # release name
aws sts get-caller-identity --query Arn --output text    # ends in unlocked-node-<site>-role/i-...

# Back up
mkdir -p /root/secrets-backup && chmod 700 /root/secrets-backup
kubectl get secret,cm -n $NS -o yaml | openssl enc -aes-256-cbc -pbkdf2 -out /root/secrets-backup/$NS-$(date +%F).yaml.enc

# Current DSNs, passwords masked. Both must start with postgres://
for s in "server-dsn SERVER_DSN" "kratos-dsn KRATOS_DSN"; do set -- $s
  kubectl get secret $1 -n $NS -o jsonpath="{.data.$2}" | base64 -d | sed -E 's#:[^:@]+@#:****@#'; echo
done

# Stored Kratos OIDC credentials. 0 means the cipher can be swapped outright (it was 0 everywhere)
echo "SELECT count(*) FROM identity_credentials c JOIN identity_credential_types t ON t.id = c.identity_credential_type_id WHERE t.name = 'oidc';" | dsn-psql $NS kratos-dsn KRATOS_DSN
```

In the RDS console, confirm the master credentials are self-managed (no ARN under the master username).

Generate the new values. Only the password inside each DSN changes:

```bash
export NEW_APP_DB=$(openssl rand -hex 32) NEW_KRATOS_DB=$(openssl rand -hex 32)
re='^(postgres(ql)?://[^:]+:)[^@]*@(.*)$'
OLD=$(kubectl get secret server-dsn -n $NS -o jsonpath='{.data.SERVER_DSN}' | base64 -d)
[[ $OLD =~ $re ]] && export SERVER_DSN="${BASH_REMATCH[1]}${NEW_APP_DB}@${BASH_REMATCH[3]}"
OLD=$(kubectl get secret kratos-dsn -n $NS -o jsonpath='{.data.KRATOS_DSN}' | base64 -d)
[[ $OLD =~ $re ]] && export KRATOS_DSN="${BASH_REMATCH[1]}${NEW_KRATOS_DB}@${BASH_REMATCH[3]}"
unset OLD
for v in NATS_PASSWORD SECRETS_COOKIE HYDRA_TOKEN; do export "$v=$(openssl rand -hex 32)"; done
export SECRETS_CIPHER=$(openssl rand -hex 16)
export NATS_PASSWORD="n$NATS_PASSWORD"

echo "$SERVER_DSN" | sed -E 's#:[^:@]+@#:****@#'; echo "$KRATOS_DSN" | sed -E 's#:[^:@]+@#:****@#'
```

Both masked lines must match the current DSNs above. If either is blank, stop. Then save them and create the cookies Secret:

```bash
jq -n '{
  "server-dsn":     {SERVER_DSN:env.SERVER_DSN},
  "kratos-dsn":     {KRATOS_DSN:env.KRATOS_DSN},
  "hydra-token":    {HYDRA_TOKEN:env.HYDRA_TOKEN},
  "core-secrets":   {NATS_PASSWORD:env.NATS_PASSWORD},
  "kratos-secrets": {SECRETS_COOKIE:env.SECRETS_COOKIE, SECRETS_CIPHER:env.SECRETS_CIPHER}
}' | sm-put $SITE app
sm-get $SITE | jq -c keys            # 5 groups
sm2k8s shared ytdlp-cookies $NS
```

**Keep the session open.** The window needs these variables.

### 6b. The window

```bash
# 1. Stop the apps
kubectl scale deploy server provider-service -n $NS --replicas=0

# 2. New DB passwords. Each user changes its own, using the OLD DSNs still in k8s. Each prints ALTER ROLE.
printf "ALTER ROLE CURRENT_USER PASSWORD '%s';\n" "$NEW_APP_DB"    | dsn-psql $NS server-dsn SERVER_DSN
printf "ALTER ROLE CURRENT_USER PASSWORD '%s';\n" "$NEW_KRATOS_DB" | dsn-psql $NS kratos-dsn KRATOS_DSN

# 3. Load the new k8s Secrets
for g in server-dsn kratos-dsn hydra-token core-secrets kratos-secrets; do sm2k8s $SITE $g $NS; done

# 4. Deploy and start
kubectl delete job kratos-migrate -n $NS --ignore-not-found
helm upgrade <release> <path-to-production_scripts>/<site> -n $NS
kubectl scale deploy server provider-service -n $NS --replicas=1
```

- If an `ALTER ROLE` errors, stop before step 3.
- **Rollback:** `helm rollback <release> -n $NS`. The old chart works with the new passwords, because the DSNs live in k8s Secrets that helm doesn't own.
- Where the app user is the RDS master user (mocode, alaska, stlouis), this changes the **master password**. Update anything else that logs in as `unlockedv2`, such as Grafana's datasource (Step 7).

---

## Step 7: Validation

After each site:

1. Pods are running, with no restarts:
   ```bash
   kubectl get pods -n $NS
   ```
2. Kratos (and Hydra in sandbox) start without DSN or secret errors:
   ```bash
   kubectl logs deploy/kratos -n $NS --tail=30
   ```
3. NATS auth works. The server logs nothing when it connects and crashes if NATS rejects it, so no restarts means connected. Provider-service logs it:
   ```bash
   kubectl logs deploy/provider-service -n $NS | grep -i nats    # Connected to NATS at nats://nats:4222
   ```
4. Log in as an admin and as a resident.
5. A YouTube video downloads in Open Content.
6. Sandbox: Kolibri opens from UnlockEd and SSO works; the tutor answers on staging and demo.
7. Prod with Grafana: in Grafana → Connections → Data sources → PostgreSQL, click **Reset** on the password field, paste the new `unlockedv2` password, then **Save & test**. Without Reset, Grafana keeps the old one.
8. Prod with Grafana: `kubectl get endpoints metrics-grafana -n $NS` shows an IP (see Issues).
9. `exit` twice to end the session.

---

## Accessing the Databases

Passwords live only in Secrets Manager and in k8s Secrets. The safest way in never shows you the password.

| Where | Database | Fastest way in | Password needed? |
| --- | --- | --- | --- |
| Sandbox (staging, demo, preview, trial) | Postgres pod in each namespace | `kubectl exec` into the pod | No |
| Prod (mocode, alaska, stlouis, maine) | RDS | `db-shell` from the node | No |
| Either, from your laptop | Postgres or RDS | Tunnel + GUI client | Yes, from Secrets Manager |

### Sandbox: the Postgres pod

Connections from inside the Postgres pod are trusted. On the sandbox node, as root:

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl exec -it -n <ns> deploy/postgres -- psql -U unlocked -d unlocked   # app database
kubectl exec -it -n <ns> deploy/postgres -- psql -U unlocked -d kratos     # Kratos
kubectl exec -it -n <ns> deploy/postgres -- psql -U unlocked -d hydra      # Hydra
kubectl exec -it -n <ns> deploy/postgres -- psql -U unlocked -d kolibri    # Kolibri
```

`<ns>` is `staging`, `demo`, `preview` or `trial`. `\l` lists databases, `\dt` lists tables, `\q` quits.

### Prod: RDS with `db-shell`

On the site's node, paste the `db-shell` helper (Step 2), then:

```bash
db-shell default                          # app database (server-dsn / SERVER_DSN)
db-shell default kratos-dsn KRATOS_DSN    # Kratos database
```

It starts a throwaway `postgres:16` pod that reads the DSN straight from the k8s Secret, so it keeps working after every rotation. The pod deletes itself when you `\q`.

### From your laptop with a GUI (DBeaver, pgAdmin)

**Prod RDS.** RDS sits in a private subnet, so tunnel through the site's EC2 instance with SSM. Leave this running:

```bash
aws ssm start-session --region <site-region> --target <instance-id> \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters 'host=<rds-endpoint>,portNumber=5432,localPortNumber=15432'
```

Connect to `localhost`, port `15432`, with the user from the Step 6 table and database `unlocked` (or `kratos` for Kratos).

**Sandbox.** `kubectl port-forward -n <ns> svc/postgres 5432:5432` over your k3s tunnel, then connect to `localhost:5432` as `unlocked`.

**Getting the password:**

- **Console:** Secrets Manager (**us-west-2**) → `unlocked/<site>/app` → **Retrieve secret value**.
  - Prod app database: group `server-dsn`, key `SERVER_DSN`, the part between `<user>:` and `@`. Kratos: group `kratos-dsn`.
  - Sandbox: group `core-secrets`, key `DB_PASSWORD` (user `unlocked`). Other roles: group `postgres-roles`.
- **On the node:**
  ```bash
  sm-get <site> | jq -r '."server-dsn".SERVER_DSN' | sed -E 's#^[^:]+://[^:]+:([^@]+)@.*#\1#'
  ```

Clear your clipboard and terminal scrollback afterwards.

### Locked out of RDS

RDS console → the instance → **Modify** → set a new master password (no old password needed). Then put it into `server-dsn` with `sm-set`, `sm2k8s` and a restart (see Day-to-Day) for sites where the app uses the master user.

---

## Day-to-Day Secret Tasks

All of these run on the site's node after the Step 2 paste.

| Task | How |
| --- | --- |
| See which groups a site has | `sm-get <site> \| jq -c keys` |
| Look up one value | `sm-get <site> \| jq -r '."<group>".<KEY>'`, or the console |
| Change one key | `export NEW=$(openssl rand -hex 32)`, then `sm-set <site> <group> <KEY>`, then `unset NEW` |
| Push a group into k3s | `sm2k8s <site> <group> <ns>`, then `kubectl rollout restart deploy/<app> -n <ns>` |
| Push the shared cookies | `sm2k8s shared ytdlp-cookies <ns>`, then restart `provider-service` |
| See the previous version | `aws secretsmanager get-secret-value --secret-id unlocked/<site>/app --version-stage AWSPREVIOUS --query SecretString --output text` |
| Roll back | Pipe the previous version into `sm-put <site> app`. This reverts **every group** in the site. |
| Add a new k8s Secret | `ADD=1 sm-set <site> <new-group> <KEY>` once per key, `sm2k8s`, then `secretKeyRef` in the chart |

**Rotating one value:**

1. Generate it: `openssl rand -hex 32` for most values; `openssl rand -hex 16` for the Kratos cipher; `n$(openssl rand -hex 32)` for NATS passwords.
2. Change it at the source first: `ALTER ROLE` for a DB password, the Hydra admin API for an OAuth client, the provider's console for an external key.
3. Save it with `sm-set`, push it with `sm2k8s`, restart the apps that use it.
4. Check the app works and the old value is rejected.

**Rules:**

- One person edits a site at a time. Each write saves the whole JSON, so two editors overwrite each other.
- Change one key per `sm-set`, so a rollback undoes only that change.
- Once External Secrets Operator manages a namespace (EN-172), stop using `sm2k8s` there.

---

## Issues Found and Lessons Learned

| Issue | Where | What we did |
| --- | --- | --- |
| Kratos printed a rejected config value (a 64-character cipher) to its log | staging | Kratos caps the cipher at 32 characters; now generated with `openssl rand -hex 16`. Any value Kratos logs counts as exposed and gets replaced. |
| The `kolibri` image bakes in `KOLIBRI_DATABASE_PASSWORD`, which overrides `options.ini` | staging | The chart sets it from `core-secrets`. The value should also come out of the image's Dockerfile. |
| The Kolibri Hydra PATCH and `oidc_clients` UPDATE matched nothing (UPDATE 0) | staging | The `CLIENT_ID` in the deployment isn't the one registered in Hydra. Not investigated yet. |
| `metrics-grafana` Service had no endpoints after `helm upgrade` | stlouis (mocode has the same chart entry) | The chart adds selector `app: metrics-grafana`, which the Grafana pods lack. Patched live with `kubectl patch svc metrics-grafana -n default --type=json -p='[{"op":"remove","path":"/spec/selector/app"}]'`. It comes back on the next `helm upgrade`. |
| Grafana showed `password authentication failed for user "unlockedv2"` | alaska, stlouis | The datasource uses the app user. Updated its password (Reset the field first). |
| YouTube downloads fail with "The page needs to be reloaded" | mocode, staging | The cookies are fine: Alaska works with them. mocode's image has yt-dlp 2026.02.21, Alaska's 2026.06.09. Rebuild the provider image; the Dockerfile pulls the latest yt-dlp. |
| `AccessDenied ... unlocked//app` on `sm-put` | alaska | `SITE` was empty. Always `echo "NS=$NS SITE=$SITE"` first. |
| `db-shell: command not found` | all | The helpers are shell functions. Paste them again in every new session. |

**Also worth knowing:**

- **Prod has no `APP_KEY`.** Any LMS key saved in prod is encrypted with an empty key. Set a real `APP_KEY` and re-save those keys before prod relies on LMS providers.
- **The Hydra pairwise salt was kept on purpose.** A new salt changes every OIDC user ID.
- **`YOUTUBE_API_KEY` was unused** by any code, so it was removed rather than rotated.
- **The `dsn:` line in maine's git config was stale** (`beta-database`); the live Secret pointed at `encrypted-backup`. Trust the k8s Secret, not old config.

---

## Open Follow-ups

- [ ] Grafana admin passwords on alaska, mocode and stlouis; force-logout all users. The committed `grafana.db` holds the old admin hash.
- [ ] Mocode's Grafana datasource password, if not done yet.
- [ ] Rebuild `provider_middleware` images with a current yt-dlp (mocode and staging first).
- [ ] Permanent Grafana Service fix: remove `metrics-grafana` from `services:` in the stlouis and mocode `values.yaml`.
- [ ] Prove the old values are dead: old DB password, NATS password, Kratos session and YouTube key all rejected.
- [ ] Delete the old YouTube API key in Google Cloud Console.
- [ ] Trim IAM: remove `CreateSecret` and `PutSecretValue` from every node role; remove Alaska's write on `unlocked/shared/*`; delete `ec2_ssm_role` after a week.
- [ ] Delete `production_scripts/alaska/grafana/grafana.db` and `grafana-db.tar.gz` from git.
- [ ] Delete leftover per-Secret entries and `en170-test` secrets; only `unlocked/<site>/app` and `unlocked/shared/app` should remain.
- [ ] Delete `/root/secrets-backup` on every node once all sites have been stable for a week.
- [ ] Rotate the shared yt-dlp cookies (deferred): change the Google account password, export fresh cookies from a private window, `sm-set shared ytdlp-cookies cookies.txt` on Alaska, then `sm2k8s` and restart provider-service on every site.
- [ ] Kolibri: find the real Hydra client ID and rotate its secret; remove the baked password from the image.
- [ ] EN-172: install External Secrets Operator so k3s syncs from Secrets Manager automatically, and replace the hourly ECR cron.

---

**Success:** No secrets in git, every credential rotated, each site with its own passwords and its own IAM role, and every value stored once in AWS Secrets Manager.
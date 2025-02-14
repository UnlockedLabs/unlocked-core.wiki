<html><head></head><body><h1>UnlockEd Production Deployment - Environment Variables Guide</h1>
<h2>Overview</h2>
<p>UnlockEd is designed to be deployed in a <strong>Kubernetes (k8s) cluster</strong>. To function correctly, it requires multiple services, including:</p>
<ul>
<li><strong>PostgreSQL</strong> (Database)</li>
<li><strong>NATS</strong> (Messaging system)</li>
<li><strong>Ory Hydra</strong> (OAuth 2.0 provider)</li>
<li><strong>Ory Kratos</strong> (Identity management)</li>
<li><strong>UnlockEd Server</strong> (Main backend API)</li>
<li><strong>Provider Middleware</strong> (Handles video and content processing)</li>
<li><strong>Cron Tasks</strong> (Handles scheduled jobs)</li>
</ul>
<p>This guide covers the required <strong>environment variables</strong> necessary for a production deployment.</p>
<hr>
<h2>Required Environment Variables</h2>
<h3><strong>1. General Application Settings</strong></h3>

Variable | Description | Example Value
-- | -- | --
APP_ENV | Defines the environment (production/development) | production
APP_KEY | Secret key for the application (stored in Kubernetes Secret) | <SECRET_KEY>
APP_URL | The public URL of the UnlockEd server | https://example.com
LOG_LEVEL | Logging level for debugging | debug

<h3 data-start="1221" data-end="1254"><strong data-start="1225" data-end="1254">2. Database Configuration</strong></h3>

Variable | Description | Example Value
-- | -- | --
DB_HOST | PostgreSQL database hostname | postgres
DB_PORT | PostgreSQL port | 5432
DB_USER | Database username | testing
DB_NAME | Database name | testing
DB_PASSWORD | Database password (should be stored securely) | ChangeMe!

<br />

<h3 data-start="1759" data-end="1827"><strong data-start="1763" data-end="1827">3. Authentication &amp; Identity Management (Ory Hydra &amp; Kratos)</strong></h3>

Variable | Description | Example Value
-- | -- | --
HYDRA_ADMIN_URL | Ory Hydra Admin API URL | http://hydra:4445
HYDRA_PUBLIC_URL | Ory Hydra Public API URL | http://hydra:4444
KRATOS_ADMIN_URL | Ory Kratos Admin API URL | http://kratos:4434
KRATOS_PUBLIC_URL | Ory Kratos Public API URL | http://kratos:4433
ORY_TOKEN | API Token for Ory services | <SECRET_TOKEN>

<br />
<h3 data-start="2389" data-end="2423"><strong data-start="2393" data-end="2423">4. Messaging System (NATS)</strong></h3>

Variable | Description | Example Value
-- | -- | --
NATS_URL | NATS server connection URL | nats://nats:4222
NATS_USER | NATS authentication username | testing
NATS_PASSWORD | NATS authentication password | ChangeMe!

<br />

<h3 data-start="2820" data-end="2857"><strong data-start="2824" data-end="2857">5. Video Processing &amp; Storage</strong></h3>

Variable | Description | Example Value
-- | -- | --
S3_BUCKET_NAME | S3 bucket used for storing video assets | unlockedv2
AWS_REGION | AWS region for the S3 bucket | us-west-2
IMG_FILEPATH | Path where thumbnails/images are stored | /imgs
BRIGHTSPACE_TEMP_DIR | Temporary directory for Brightspace exports | /videos
YOUTUBE_API_KEY | Google cloud API key for accessing the youtube API (Optional) | <API_KEY>
<br />

<h3 data-start="3359" data-end="3389"><strong data-start="3363" data-end="3389">6. Email Configuration</strong></h3>

Variable | Description | Example Value
-- | -- | --
DOMAIN_ADMIN_EMAIL | Administrator email address | admin@example.com
EMAIL_FROM | Default email sender | support@mail.example.com

<br />
<h3 data-start="3743" data-end="3782"><strong data-start="3747" data-end="3782">7. Scheduled Tasks &amp; Migrations</strong></h3>

Variable | Description | Example Value
-- | -- | --
MIDDLEWARE_CRON_SCHEDULE | Cron schedule for periodic tasks | 0 22 * * *
MIGRATION_DIR | Directory for database migrations | ./migrations




<hr>
<h2>Summary</h2>
<p>These environment variables are <strong>essential</strong> for running UnlockEd in a production environment. Ensure they are properly configured in your <strong>Kubernetes Secrets &amp; ConfigMaps</strong> for security and reliability.</p>
<p>For additional configuration details, refer to further UnlockEd documentation or contact the team.</p>
<hr>
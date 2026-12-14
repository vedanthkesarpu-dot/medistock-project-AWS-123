# MediStock

A server-rendered Flask inventory application with responsive HTML/CSS and vanilla JavaScript. The workspace starts empty and displays only medicines entered by the user or stored in DynamoDB. Configure AWS for persistent shared records.

## Local development

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Set FLASK_SECRET_KEY to a random value for production.
flask --app app run
```

Open http://127.0.0.1:5000 and create a user through Register. Local accounts and inventory records live in process memory. Set `FLASK_ENV=production` to enable secure session cookies (requires HTTPS).

## Features

- Dashboard summary, movement visualization, stock breakdown, alerts and activity.
- Inventory table with search, sort, category/status/supplier/expiry filters, pagination, selection and CSV export.
- Medicine create/edit/delete, view details and movement history, stock received/dispensed/adjusted with validation.
- Responsive sidebar, mobile drawer, notifications and settings surfaces.
- Login and registration pages, sign out, profile editing, CSRF checks and PBKDF2 password hashing. New registrations receive the Staff role; only the configured administrator can delete inventory records.
- Server-side validation, session cookies marked HttpOnly/SameSite, environment configuration, and logging.

The stock movement chart is drawn from recorded movements. Inventory value displays as not tracked because the medicine form does not collect unit cost. Without AWS configuration, local accounts, inventory and activity are stored in process memory and clear when the server restarts. Inventory and Low Stock views apply separate filters: Low Stock uses quantity versus threshold, while Expiring Soon uses the expiry warning window. Changing views clears the previous date filter. Production mode requires the configured single administrator login; use an organization identity provider and durable audit tables before multi-user deployment.

## DynamoDB setup

Set `LOCAL_MODE=false`, `AWS_REGION`, and `DYNAMODB_TABLE=medistock-medicines`. The app accesses AWS through the SDK default credential chain, which on EC2 should resolve to the attached instance profile. It never accepts AWS credentials from the browser. Create a table with partition key `id` (String); records include the medicine fields plus timestamps. The app currently scans this table for list/filter operations and performs put/delete operations by `id`. Manual stock adjustments do not require a reason. For larger datasets, add GSIs and query-based filtering, pagination, conditional updates, and a dedicated movement/audit table before production use.

Example AWS CLI table creation:

```sh
aws dynamodb create-table --table-name medistock-medicines \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST --region "$AWS_REGION"
```

## EC2 IAM policy example

Attach this policy to the EC2 instance role. Replace the region/account/table values with your own. This grants only the table operations used by the starter; do not put access keys in `.env`.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["dynamodb:PutItem", "dynamodb:DeleteItem", "dynamodb:Scan"],
    "Resource": "arn:aws:dynamodb:us-west-2:123456789012:table/medistock-medicines"
  }, {
    "Effect": "Allow",
    "Action": ["dynamodb:GetItem", "dynamodb:PutItem"],
    "Resource": "arn:aws:dynamodb:us-west-2:123456789012:table/medistock-users"
  }, {
    "Effect": "Allow",
    "Action": ["sns:Publish"],
    "Resource": "arn:aws:sns:us-west-2:123456789012:medistock-low-stock"
  }]
}
```

## SNS email alerts

1. Create an SNS Standard topic (for example `medistock-low-stock`) in the same AWS region.
2. Subscribe approved pharmacy alert recipients using the `email` protocol and confirm each subscription from the AWS confirmation email.
3. Store the topic ARN in server environment as `SNS_TOPIC_ARN`; grant the EC2 role `sns:Publish` on that exact topic ARN.
4. Configure the warning period with `EXPIRY_WARNING_DAYS`.

**Alert rule:** alert once when an item first crosses into low or out-of-stock; suppress further email while it remains continuously below its threshold. Re-arm after quantity rises above its threshold. The app publishes SNS and stores `low_alert_active` on the medicine record to suppress repeats. If publishing fails, it logs the failure without credentials or medicine notes. Never log secrets.

## EC2 deployment outline

1. Launch a supported Linux EC2 instance, attach the least-privilege instance profile, and restrict inbound access to HTTPS through a load balancer or reverse proxy.
2. Install Python, create a virtual environment, install `requirements.txt`, and copy the application and environment configuration. Set a strong random `FLASK_SECRET_KEY`, `FLASK_ENV=production`, `LOCAL_MODE=false`, AWS region, table name, `ADMIN_USERNAME`, and `ADMIN_PASSWORD_HASH`.
3. Run Flask behind a production WSGI server such as Gunicorn and a TLS reverse proxy. Keep `.env` readable only by the service account; do not commit it.
4. Configure health monitoring at `/health`, backups, log rotation, and operational access controls.

For the initial administrator login, configure `ADMIN_USERNAME` and a PBKDF2 hash in the protected server environment using `sha256$600000$<salt-hex>$<digest-hex>` format. Use a unique random salt; never put a plaintext password in configuration. Self-registered accounts are stored in `DYNAMODB_USERS_TABLE` with a Staff role. Verify work email addresses and add invitations or an organization identity provider before a public multi-user deployment. Local mode requires registration and password sign-in; local accounts are stored in memory and reset when the process restarts.

Create the users table with `username` (String) as its partition key. Add `DYNAMODB_USERS_TABLE=medistock-users` and these actions on that exact table to the EC2 role: `dynamodb:GetItem`, `dynamodb:PutItem`. The table stores PBKDF2 hashes, never plaintext passwords.

## Data model

`medistock-medicines`: partition key `id` (String). Attributes: name, generic, category, batch, quantity (Number), unit, threshold (Number), expiry (ISO date), supplier, location, notes, created, updated. Suggested production additions: `GSI1PK=SUPPLIER#<name>`, `GSI1SK=<name>#<id>`, `GSI2PK=STATUS#<status>`, durable stock-movement and notification tables, actor identity, and optimistic-lock version.

## Configuration

See [.env.example](.env.example). `LOCAL_MODE=true` starts the app without AWS; local data is temporary. Set `LOCAL_MODE=false` and configure AWS for persistent records. The app does not bundle AWS credentials or real health data.

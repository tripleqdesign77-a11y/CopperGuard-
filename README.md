# CopperGuard-
CopperGuard API foundation
Node 20+ API with PostgreSQL, OIDC JWT verification, server-side role checks, assigned-work-order filtering, encrypted private hazard locations, and append-only audit rows.
Setup
Copy .env.example to .env and set secrets/provider values. FIELD_ENCRYPTION_KEY must be generated with openssl rand -base64 32.
Set POSTGRES_PASSWORD in .env; start the database with docker compose -f docker-compose.backend.yml up -d postgres.
Install packages: npm install.
Apply the base schema and migration:
psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -f db/schema.sql
psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -f backend/migrations/001_auth_audit.sql
Provision staff with scripts/provision-cognito-user.ps1 (Windows PowerShell) or scripts/provision-cognito-user.sh (Bash/WSL). Never allow users to choose their own role. The provisioning script maps the Cognito subject to the selected server-controlled role.
Start the API with npm run api (the script loads .env with Node’s --env-file option). Health: GET http://localhost:3001/healthz.
Amazon Cognito authentication and required MFA
CopperGuard uses Cognito Hosted UI with OAuth 2.0 Authorization Code + PKCE (S256). The browser is a public client with no client secret. Access tokens stay in JavaScript memory; only the short-lived PKCE state/verifier are held in sessionStorage during the redirect. Reloading the page clears the token and requires sign-in again. The API accepts Cognito access tokens only, validates RS256 signature, exact issuer, token_use=access, and the Cognito client_id claim, then maps sub to an active app_users row. Roles come only from PostgreSQL and cannot be selected in the browser.
Deploy the Cognito pool
From the project root, with AWS CLI credentials configured and the correct AWS account/region selected:
aws cloudformation deploy \
  --template-file infrastructure/cognito/user-pool.yml \
  --stack-name copperguard-identity \
  --parameter-overrides DomainPrefix=YOUR-UNIQUE-COPPERGUARD-PREFIX \
  --capabilities CAPABILITY_IAM
Read the outputs:
aws cloudformation describe-stacks --stack-name copperguard-identity \
  --query 'Stacks[0].Outputs[*].[OutputKey,OutputValue]' --output table
The pool sets MfaConfiguration: ON and enables software-token MFA. This makes TOTP MFA mandatory for staff accounts; users must enroll an authenticator app during sign-in. The hosted UI app client uses code flow, PKCE, no client secret, and 15-minute access/ID tokens. The template also enables Cognito advanced security features, which may incur AWS charges. Review pricing and AWS region support before deployment.
Configure the app and API
Copy the HostedUiDomain, AppClientId, UserPoolId, Issuer, and JwksUrl stack outputs into src/cognito-config.js and .env (copy backend/.env.cognito.example).
Keep redirectUri and logoutUri exactly equal to entries in the Cognito callback/logout URL lists. Add the production HTTPS origin before launch; do not leave localhost URLs in a production deployment.
Set OIDC_AUDIENCE to the Cognito app client ID (not an API URL). OIDC_ISSUER and OIDC_JWKS_URL must match the stack outputs exactly.
Start PostgreSQL, apply db/schema.sql and backend/migrations/001_auth_audit.sql, then start the API and static portal.
Provision each staff identity through an authorized operator. Example:
AWS_REGION=us-east-1 COGNITO_USER_POOL_ID=... DATABASE_URL=... \
  ./scripts/provision-cognito-user.sh staff@example.com 'Staff Name' field_worker
Supported roles are owner_admin, field_worker, and auditor. Use scripts/provision-cognito-user.ps1 from Windows PowerShell or scripts/provision-cognito-user.sh from Bash/WSL. The script creates a Cognito user and maps its verified Cognito sub into the server-controlled PostgreSQL role. Cognito sends the temporary password using its configured invitation email. Do not make public self-registration available for staff roles.
Portal behavior
Public safety portal: anonymous report submission to POST /v1/public/hazard-reports; no exact coordinates are published. This endpoint does not dispatch emergency services.
Owner portal: shown only for an active owner_admin DB account; its dashboard counters load from GET /v1/admin/overview.
Field portal: shown only for an active field_worker; work orders load from GET /v1/field/work-orders and are filtered by assignment again on the server.
Auditors do not receive owner or field portal navigation in this UI. The audit-read API is available to the auditor role; a dedicated auditor-only portal view is a follow-on.
Implemented endpoints
POST /v1/public/hazard-reports — anonymous; validates safety acknowledgement and encrypts the exact response location before PostgreSQL storage.
GET /v1/me — authenticated profile.
GET /v1/admin/overview — owner-admin only.
GET /v1/admin/audit-events?limit=25 — owner-admin or auditor; capped at 100 events.
GET /v1/field/work-orders — field worker sees only assigned work orders.
PATCH /v1/field/work-orders/:id — assigned worker only; status allow-list.
Audit and security notes
Audit writes are append-only through a database trigger that rejects UPDATE/DELETE. The API DB role must not own the table or schema; grant INSERT/SELECT only. A DB owner/superuser can bypass this control. For tamper evidence, export signed/hash-chained events to independently controlled immutable storage.
The field encryption key is a local bootstrap mechanism. Production should use a cloud KMS/envelope-encryption design with key versioning and rotation. Restrict exact hazard locations and contact information to explicitly authorized responders.
MFA policy is configured as required in the supplied Cognito CloudFormation template; it is not active until that stack is deployed and the app/API are configured with its outputs. This foundation still needs rate limiting/WAF, production KMS integration, alert delivery, complete admin CRUD screens and audit pagination/export, production deployment hardening, and independent security testing.
Public report submission is not 911 dispatch. Display emergency guidance and establish a monitored response process before accepting live reports.
# Secure File Vault

A secure file storage app (React frontend, FastAPI backend) with authentication, per-file access control, malware scanning, and full audit logging, deployed on AWS with Terraform and a GitHub Actions CI/CD pipeline. Built as a hands-on project to learn backend development, cloud deployment, and practical security concepts.

## Why I Built This

I'm a CS student learning backend development and Python/FastAPI. Rather than following a generic CRUD tutorial, I wanted a project that forced me to implement real security concerns end-to-end: authentication, access control, input validation, malware scanning, and audit trails. This project allowed me to understand what it really takes to secure a backend application, from password hashing to audit trails.

## Live Demo

App: https://d1ir6oipn6809l.cloudfront.net Interactive API docs (Swagger UI): https://d1ir6oipn6809l.cloudfront.net/api/docs

> Hosted on AWS: the FastAPI app runs in a Docker container on an EC2 instance, served through a CloudFront distribution that also serves the React frontend from a private S3 bucket. The EC2 instance's security group only accepts inbound traffic from CloudFront's IP range — it isn't reachable directly from the public internet, and there's no open SSH port (deploys run through AWS Systems Manager instead). Uploaded files are stored in an encrypted, private S3 bucket, so they persist across deploys; the SQLite database still lives on the EC2 instance's local disk and isn't yet backed by a managed or replicated database (see Known Limitations).

## Tech Stack

- **Frontend**: React, TypeScript, Vite
- **Language**: Python 3.12
- **Framework**: FastAPI
- **Server**: Uvicorn (ASGI)
- **Database**: SQLite with SQLModel (built on SQLAlchemy)
- **Auth**: JWT (python-jose), bcrypt password hashing (passlib)
- **Malware Scanning**: VirusTotal API
- **Containerization**: Docker
- **Testing**: pytest (32 tests)
- **CI/CD**: GitHub Actions (runs the tests, builds the frontend, builds and smoke-tests the Docker image, then deploys to AWS on every push to `main`)
- **Cloud**: AWS (CloudFront, EC2, S3, ECR, Systems Manager, IAM)
- **Infrastructure as Code**: Terraform
- **Dev Environment**: WSL2 (Ubuntu), VS Code



## Features

**Authentication**
- User registration with bcrypt password hashing
- JWT-based login with 30-minute token expiration
- Protected routes requiring a valid token
- Logout endpoint (stateless via short-lived tokens)

**Authorization**
- Every file operation is scoped to the authenticated user
- Ownership checks on every file lookup (403 if you don't own it, 404 if it doesn't exist)

**File Management**
- Upload, download, delete, and list files
- File metadata (filename, size, upload time, owner, scan result) stored in SQLite

**Security Controls**
- Secrets (JWT signing key, API keys) stored in environment variables, never hardcoded; in production they live in AWS SSM Parameter Store as encrypted SecureStrings and are injected into the container at deploy time
- File size limit (10MB) and dangerous file extension blocklist
- Filename sanitization to prevent path traversal
- Automatic malware scanning via the VirusTotal API on every upload
- Email format validation on registration
- SQL injection protection via SQLAlchemy/SQLModel's parameterized queries (no raw SQL anywhere)
- Consistent error handling with correct HTTP status codes throughout

**Audit Logging**
- Every login, logout, upload, download, and delete is logged with user, timestamp, IP address, and action

## Security Notes (OWASP-relevant defenses)

- **Broken Authentication**: passwords are hashed with bcrypt (never stored or compared in plaintext); JWTs are short-lived to limit the impact of a leaked token
- **Broken Access Control**: every file endpoint verifies the requester owns the resource before returning or modifying it, at the database query level
- **Injection**: all database access goes through an ORM (SQLModel/SQLAlchemy) with parameterized queries, reducing SQL injection risk
- **Unrestricted File Upload**: a dangerous-extension blocklist and 10MB size cap are enforced before any file is saved
- **Path Traversal**: filenames are sanitized and stored under generated identifiers rather than the original name
- **Malicious File Content**: every upload is submitted to VirusTotal for scanning
- **Security Misconfiguration**: secrets are never committed to source control (`.env` is gitignored; `.env.example` documents required variables without real values)
- **Insufficient Logging & Monitoring**: every sensitive action is recorded in an audit log with actor, action, timestamp, and IP

## Cloud Security

- **No SSH, no public server**: the EC2 instance has no open SSH port, and its security group only accepts HTTP from CloudFront's managed IP range. Deploys and admin access go through AWS Systems Manager.
- **Least-privilege IAM**: the server's role can only read, write, and delete objects under `uploads/` in its own bucket, pull its own container image, and read its two secrets.
- **No stored AWS keys in CI**: GitHub Actions authenticates to AWS with OIDC, and the deploy role can only be assumed by workflows running on `main` of this repository.
- **IMDSv2 enforced**: the instance metadata service requires session tokens, which blocks the classic SSRF-to-credentials attack.
- **Encrypted, private storage**: both S3 buckets block all public access; uploads are encrypted at rest, and the frontend bucket is readable only by CloudFront.
- **HTTPS everywhere**: CloudFront serves everything over HTTPS; plain HTTP is redirected for the site and refused for the API.


## Architecture Diagram

```text
                     React Frontend / Swagger UI
                                │
                                │ HTTP requests
                                ▼
                         FastAPI Application
                                │
                 ┌──────────────┴──────────────┐
                 │                             │
                 ▼                             ▼
          Authentication                 File Endpoints
        register / login / me        upload / list / download
                 │                         / delete / scan
                 │                             │
          bcrypt + JWT                       │
                 │                    ownership validation
                 │                             │
                 └──────────────┬──────────────┘
                                │
                                ▼
                       SQLModel / SQLAlchemy
                                │
                ┌───────────────┼───────────────┐
                ▼               ▼               ▼
             Users            Files          Audit Logs
                │               │               │
                │               │               └─ user / action /
                │               │                  timestamp / IP
                │               ▼
                │        File Validation
                │        ├─ size limit
                │        ├─ extension check
                │        └─ filename sanitization
                │               │
                │               ├──────────────▶ VirusTotal API
                │               │                malware scan
                │               ▼
                │       S3 (encrypted, private)
                │
                ▼
             SQLite
```

Secrets such as the JWT signing key and VirusTotal API key are loaded from environment variables (from AWS SSM Parameter Store in production) rather than stored in source code. File operations require authentication and enforce ownership checks before accessing or modifying stored files.

## Deployment Diagram

```text
  Browser ──HTTPS──▶ CloudFront
                       ├── /*      ──▶ S3 (React frontend, private, CloudFront-only access)
                       └── /api/*  ──▶ EC2 (Docker: FastAPI + SQLite volume)
                                         ├──▶ S3 (uploaded files, encrypted)
                                         ├──▶ SSM Parameter Store (secrets)
                                         └──▶ VirusTotal API

  git push to main ──▶ GitHub Actions: tests ─▶ build ─▶ push image to ECR
                        (OIDC, no keys)      ─▶ publish frontend to S3
                                             ─▶ restart container via SSM ─▶ check live site
```

## API Endpoints

| Method | Endpoint | Description | Auth required |
|---|---|---|---|
| POST | `/register` | Create a new user | No |
| POST | `/login` | Log in, receive a JWT | No |
| GET | `/me` | Get the current user's profile | Yes |
| POST | `/logout` | Log out (logs the action; discard token client-side) | Yes |
| POST | `/files/upload` | Upload a file | Yes |
| GET | `/files` | List the current user's files | Yes |
| GET | `/files/{file_id}/download` | Download a file you own | Yes |
| DELETE | `/files/{file_id}` | Delete a file you own | Yes |
| GET | `/files/{file_id}/scan` | Check a file's VirusTotal scan result | Yes |


## Screenshots

**Register — success and duplicate username**

![Register success](screenshots/registersuccessresponse.png)
![Register duplicate username](screenshots/registeralreadydoneresponse.png)

**Login — success and failure**

![Login fail](screenshots/loginfailresponse.png)

**Authenticated request — `/me`**

![Me authorized](screenshots/currentuserauthorizedresponse.png)
![Me unauthorized](screenshots/currentuserunauthorizedresponse.png)

**File upload — success and dangerous file rejected**

![Upload success](screenshots/fileuploadsuccessresponse.png)
![Upload dangerous file rejected](screenshots/fileuploaddangerousresponse.png)

**List, download, and delete files**

![List files](screenshots/getfilesuccessresponse.png)
![Download success](screenshots/downloadsuccessresponse.png)
![Delete success](screenshots/deletesuccessresponse.png)

**VirusTotal scan result**

![Scan clean](screenshots/scansuccessresponse.png)

*(Full request/response pairs for every scenario — including validation errors, 401s, and 404s — are in the `/screenshots` folder.)*

## Known Limitations

- **Duplicate email isn't handled gracefully:** Registration checks for a duplicate *username* but not a duplicate *email*, so registering with an already-used email throws an unhandled database error (500) instead of a clean 400.
- **No password strength requirement:** Any non-empty password is currently accepted at registration.
- **File validation:** Upload validation currently relies partially on file extensions and does not perform comprehensive content/MIME-type verification.
- **Database on the instance:** uploaded files live in S3, but the SQLite database is still on the EC2 instance's disk. Production would move it to a managed database such as RDS with backups.
- **File ID enumeration:** the API returns 403 for a file that exists but belongs to someone else and 404 for one that doesn't exist, which lets a user learn which file IDs exist. Returning 404 for both would close this.
- **Failed logins aren't logged or rate-limited:** only successful logins reach the audit log, and nothing slows down repeated attempts, so a brute-force attack would be invisible. Logging failures and adding rate limiting or account lockout would fix this.
- **Audit logs stay on the server:** logs are stored in the same database as the app, with no alerting. Shipping them to CloudWatch or a SIEM would make them tamper-resistant and allow alerts on suspicious patterns.
- **Stateless logout:** a token stays valid until it expires (30 minutes) even after logout. A token denylist would allow immediate revocation.
- **VirusTotal sharing:** files submitted to the free VirusTotal API are shared with the security community, so this setup isn't suitable for confidential documents. A private deployment would check the file's hash first or use a private scanning service.



## Running Locally

1. Clone the repo:
   ```
   git clone https://github.com/tejasvii1/secure-file-vault.git
   cd secure-file-vault
   ```

2. Create and activate a virtual environment:
   ```
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Create a `.env` file (see `.env.example` for the required variables) with your own `SECRET_KEY` and `VT_API_KEY`.

5. Run the server:
   ```
   uvicorn main:app --reload
   ```

6. Open `http://127.0.0.1:8000/docs` to test the API.

7. In a second terminal, start the frontend (requires Node.js 22+):
   ```
   cd frontend
   npm install
   npm run dev
   ```
   Then open `http://localhost:5173`. The frontend talks to the API at `http://localhost:8000` by default; set `VITE_API_URL` in `frontend/.env` to point it somewhere else.

### Running the API with Docker

```
docker build -t secure-file-vault .
docker run --rm -p 8000:8000 --env-file .env -v vault-data:/data secure-file-vault
```

The database and uploaded files live in the `vault-data` volume, so they survive container restarts.

### Running the tests

```
pip install -r requirements-dev.txt
pytest
```

The 32 tests cover authentication, file ownership checks, upload validation, and audit logging. They use a temporary database and never call VirusTotal.

## Frontend

The `frontend/` folder is a React + TypeScript app for registering, logging in, and uploading, listing, downloading, and deleting files, with each file's VirusTotal scan status shown in the list. The API only accepts browser requests from the origins listed in `ALLOWED_ORIGINS` (default `http://localhost:5173`).

## API Testing

Every endpoint can also be tried directly through the interactive Swagger UI at `/docs` locally, or at [`/api/docs`](https://d1ir6oipn6809l.cloudfront.net/api/docs) on the live site, which lets you register, log in, authorize with your token, and call each route in the browser.
# OST Service Canada

Vehicle logistics platform for managing auction purchases, international shipping, customer accounts, documents, and delivery status.

[ostservice.ca](https://www.ostservice.ca/)

![OST Service admin dashboard](https://github.com/user-attachments/assets/9c6e5c5a-897b-4ae5-a51d-ca78ff0b3f08)

## Overview

OST Service Canada is a production web application built for a vehicle logistics business handling auction purchases and international shipping.

Administrators use the platform to manage customers, vehicles, shipping information, images, videos, and documents. 

Customers have their own authenticated workspace where they can track their vehicles and access delivery information and media.

## Application

The platform handles:

* Customer account creation and management
* Vehicle creation, editing, search, and VIN decoding
* Shipping status, container, port, and delivery information
* Vehicle images, videos, and shipping documents
* Separate administrator and customer workspaces
* English, Russian, and Ukrainian interfaces
* Customer delivery and document (bill of lading) notifications

## Architecture

```mermaid
flowchart LR
    Browser["React / TypeScript"] -->|"HTTPS API requests"| API["Flask API"]
    Browser -->|"Authentication"| Cognito["Amazon Cognito"]

    API -->|"User management"| Cognito
    API --> PostgreSQL["PostgreSQL"]
    API -->|"Vehicle notifications"| SES["Amazon SES"]
    API --> S3["Amazon S3"]
    API --> VPIC["NHTSA vPIC"]

    S3 -->|"Temporary media URLs"| Browser
```

Cognito handles user identity and issues access tokens to the frontend. Protected API requests include those tokens, while the Flask backend performs the actual role and resource-ownership checks.

PostgreSQL is the system of record for customers, vehicles, shipping state, and media metadata. Vehicle images, videos, and documents are stored in S3 and exposed to authenticated users through temporary presigned URLs rather than public bucket access.

Amazon SES sends vehicle delivery and document notifications, while NHTSA vPIC is used to decode VINs during vehicle creation.

## Engineering details

### Authorization

The frontend has separate administrator and customer routes, but authorization does not depend on the browser. The Flask API verifies Cognito access tokens and checks user groups on protected endpoints.

Customer requests are also checked against the Cognito subject attached to the resource, preventing one customer from requesting another customer's vehicle data by changing a URL.

### Vehicle media

Vehicle images are validated and stored in S3 alongside generated WebP thumbnails. PostgreSQL stores the relationship between vehicles, logical images, generated variants, videos, and documents.

The API generates short-lived S3 URLs when authorized clients request media, keeping the underlying objects private.

### PostgreSQL and S3 consistency

Vehicle changes can affect both PostgreSQL and S3, which cannot participate in the same transaction.

Create and edit operations therefore track newly uploaded S3 objects. If the database operation fails, those objects are removed. Replaced objects are kept until the database commit succeeds and are then cleaned up afterward.

### Internationalization

The frontend supports English, Russian, and Ukrainian using i18next. Language selection is detected in the browser, persisted between sessions, and applied across both the public site and authenticated application.

## Tech stack

| Area                 | Technology                            |
| -------------------- | ------------------------------------- |
| Frontend             | React, TypeScript, Vite, Tailwind CSS |
| Backend              | Python, Flask, SQLAlchemy             |
| Database             | PostgreSQL                            |
| Authentication       | Amazon Cognito                        |
| Object storage       | Amazon S3                             |
| Notifications        | Amazon SES                            |
| AWS integration      | boto3                                 |
| Forms and validation | React Hook Form, Zod                  |
| Internationalization | i18next                               |
| Vehicle data         | NHTSA vPIC                            |

## Repository structure

```text
.
├── backend/
│   ├── app/
│   │   ├── admin/          Admin API routes
│   │   ├── main/           Customer and shared API routes
│   │   ├── services/       External service integrations
│   │   ├── models.py       PostgreSQL models
│   │   ├── media.py        S3 and vehicle-media handling
│   │   └── verify_tokens.py
│   └── migrations/         Alembic database migrations
│
└── frontend/
    ├── components/
    ├── hooks/
    ├── pages/
    ├── routers/
    ├── services/
    └── src/
```

## Development

The frontend and backend can be run independently. A complete local environment requires configuration for Cognito, PostgreSQL, S3, and the application's email integrations.

Vehicle notifications use Amazon SES. The public contact form uses SMTP configuration separately.

Environment variable templates are provided in:

```text
backend/.env.example
frontend/.env.example
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Backend:

```bash
cd backend
pip install -r requirements.txt
python local_app.py
```

Database migrations are managed with Flask-Migrate/Alembic.

## Repository note

Production credentials, customer documents, and environment-specific secrets are not stored in this repository.

# Academia Builder

**Project Status:** Discontinued – preserved as a public portfolio showcase.

**Backend API:** Core endpoints implemented and successfully tested using Postman during development, with 22 API requests organised across three collections.

**Frontend:** Authentication, role-based dashboards and classroom management implemented (course and question-bank interfaces left unfinished).

Academia Builder is a full-stack education platform prototype originally designed to connect teachers and students through structured courses and classrooms.

The original vision was to enable teachers to assign questions and homework to students, with automated AI-assisted marking. Development focused on authentication, classroom management and the underlying course and question-bank infrastructure.

Originally developed as a startup concept, this repository is preserved to document the architecture, technical decisions and full-stack workflows built during development.

---

## Tech Stack

### Frontend (`academia_builder/`)

- **Framework:** Next.js 15 (App Router), React 19, TypeScript
- **State & Data Fetching:** Redux Toolkit, RTK Query (with `async-mutex` automatic token refresh)
- **Styling & UI:** Tailwind CSS, Headless UI, Heroicons, React Toastify

### Backend (`academia_builder_api/`)

- **Framework:** Python 3.11, Django 5.1, Django REST Framework
- **Authentication:** SimpleJWT (HTTP-only cookies), Djoser, `social-auth-app-django` (Google OAuth2 & Microsoft Graph)
- **Async Tasks & Caching:** Celery, Celery Beat, Redis (`django-redis`)
- **Email & Infrastructure:** Amazon SES (`django-ses`), Docker & Docker Compose, SQLite (development)

---

## Key Features & Engineering Highlights

- **Dual-Role Account System:** Custom `UserAccount` model supporting teacher and student accounts, with role-based API permissions (`IsTeacher`, `IsStudent`) and frontend route guards (`RequireAuth`).
- **JWT Authentication with Mutex-Based Token Refresh:** Custom authentication and token-management views using HTTP-only cookies. The frontend uses RTK Query and `async-mutex` to coordinate concurrent token-refresh requests and retry requests following HTTP 401 responses.
- **Two-Stage OAuth2 Onboarding:** Successfully implemented and manually tested Google and Microsoft authentication through a custom social authentication pipeline (`store_temporary_user`). New user details are temporarily stored in Redis using a UUID-based token with a five-minute expiry, allowing users to select their account type before account creation. Registration uses an atomic database transaction, followed by deletion of the temporary cache entry.
- **Classroom Management and Authorisation:** Implemented classroom creation, renaming, deletion, student enrolment through unique 10-character join codes, and batch student removal. Backend permissions and ownership checks restrict classroom management operations to authorised users.
- **Dynamic Field Serialisation:** Implemented role-dependent field allowlists (`TEACHER_ALLOWED_FIELDS`, `STUDENT_ALLOWED_FIELDS`) and a reusable `DynamicFieldsModelSerializer`, allowing API consumers to request specific permitted classroom fields through the `?fields=` query parameter.
- **Hierarchical Course and Question-Bank API:** Designed a relational database structure linking `Course`, `Module`, `SubTopic`, `Question` and `MultipleChoiceOption` models, supporting multiple-choice (`MC`) and long-answer (`LA`) questions. Implemented endpoints for retrieving course structures and filtering questions by module and subtopic.
- **Scheduled Background Tasks and Transactional Emails:** Configured Celery and Celery Beat to remove inactive accounts older than 24 hours through the `delete_inactive_users` task, scheduled daily at midnight (`Europe/London`). Integrated Amazon SES for account activation and password reset emails.
- **Containerised Backend Infrastructure:** Configured Docker Compose to orchestrate four services: the Django API server, Redis, Celery worker and Celery Beat.
- **Manual API Testing:** Successfully tested 22 API requests using Postman during development, across three collections covering authentication, classroom management and course endpoints.

---

## Project Structure

```text
Academia_builder/
├── academia_builder/                 # Next.js 15 Frontend
│   ├── app/                           # App Router pages (auth, dashboard, classroom, activation, password-reset)
│   ├── components/                    # Reusable UI components, dynamic forms, and RequireAuth guards
│   ├── hooks/                         # Custom hooks for auth, OAuth flows, and classroom settings
│   ├── redux/                         # Redux store, authSlice, and RTK Query API slices
│   └── utils/                         # Social OAuth redirect helpers
│
└── academia_builder_api/              # Django REST Framework Backend
    ├── academia_builder/              # Project settings, Celery schedule, URL routing, custom permissions
    ├── users/                         # Custom user model, HTTP-only JWT views, OAuth Redis pipeline, Celery tasks
    ├── classroom/                     # Classroom models, dynamic field serializers, and management endpoints
    ├── courses/                       # Course hierarchy, question bank models, and filtering endpoints
    ├── Dockerfile                     # Python 3.11 container image definition
    └── docker-compose.yml             # Django API, Redis, Celery Worker & Beat
```

---

## Getting Started

The frontend and backend are separate applications. The quickest way to run the project locally is to use Docker Compose for the backend and npm for the frontend.

### Prerequisites

- Node.js 18+ and npm
- Docker and Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/Vertical-JEEV/Academia_builder.git
cd Academia_builder
```

### 2. Configure the backend

Create `academia_builder_api/.env.local`:

```env
# Django
DJANGO_SECRET_KEY='replace-with-a-secure-random-key'
DJANGO_DEBUG='True'
DJANGO_ALLOWED_HOSTS='127.0.0.1,localhost'
DJANGO_CORS_ALLOWED_ORIGINS='http://localhost:3000,http://127.0.0.1:3000'
REDIRECT_URLS='http://localhost:3000/auth/google,http://localhost:3000/auth/microsoft'
DOMAIN='localhost:3000'
AUTH_COOKIE_SECURE='True'

# Redis: one instance, two logical databases
REDIS_CACHE_URL='redis://redis_db:6379/0'
CELERY_BROKER_URL='redis://redis_db:6379/1'

# Amazon SES email
AWS_SES_ACCESS_KEY_ID='your-aws-access-key'
AWS_SES_SECRET_ACCESS_KEY='your-aws-secret-key'
AWS_SES_REGION_NAME='your-aws-region'
AWS_SES_FROM_EMAIL='noreply@yourdomain.com'

# Optional: Google and Microsoft OAuth
GOOGLE_AUTH_KEY='your-google-client-id'
GOOGLE_AUTH_SECRET_KEY='your-google-client-secret'
MICROSOFT_AUTH_KEY='your-microsoft-client-id'
MICROSOFT_AUTH_SECRET_KEY='your-microsoft-client-secret'
```

**Redis configuration:** Docker Compose starts one Redis server for both Django caching and Celery. The `/0` and `/1` suffixes select separate logical databases; you do not need two Redis instances or an external Redis URL. `redis_db` must match the Redis service name in `docker-compose.yml`.

If you run Django directly on your machine instead of inside Docker, change both Redis hostnames from `redis_db` to `127.0.0.1`:

```env
REDIS_CACHE_URL='redis://127.0.0.1:6379/0'
CELERY_BROKER_URL='redis://127.0.0.1:6379/1'
```

### 3. Start the backend

From `academia_builder_api/`, run:

```bash
docker-compose up --build
```

In another terminal, from the same directory, run the migrations, seed the database and create an admin user:

```bash
docker-compose exec api_server python manage.py makemigrations
docker-compose exec api_server python manage.py migrate
docker-compose exec api_server python manage.py loaddata testdata.json
docker-compose up -d
docker-compose exec api_server python manage.py createsuperuser
```

The API is available at `http://localhost:8000` and Django Admin at `http://localhost:8000/admin`.

### 4. Start the frontend

In a new terminal, from the repository root:

```bash
cd academia_builder
```

Create `academia_builder/.env.local`:

```env
NEXT_PUBLIC_HOST=http://localhost:8000
NEXT_PUBLIC_REDIRECT_URL=http://localhost:3000
```

Then install dependencies and start Next.js:

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

### 5. Optional: External Services Setup (Email & OAuth)

Standard email/password registration requires Amazon SES, while social login requires Google and/or Microsoft OAuth credentials.

#### [Amazon SES (Email Activation & Password Resets)](https://console.aws.amazon.com/console/home/?nc2=h_si&src=header-signin)

1. **Verify an Identity:** In the AWS SES Console, select your region (e.g., `eu-west-2`), go to **Identities**, and verify a sender email address (`AWS_SES_FROM_EMAIL`). _(Note: New accounts in the SES Sandbox can only send emails to verified addresses)._
2. **Generate Credentials:** In the AWS IAM Console, create a user with the **`AmazonSESFullAccess`** policy attached.
3. Under the user's **Security credentials** tab, create an **Access key** (select _Local code_) and copy the `AWS_SES_ACCESS_KEY_ID` and `AWS_SES_SECRET_ACCESS_KEY` into `academia_builder_api/.env.local`.

> **Local Alternative (No AWS Required):** To test registration without AWS, open `academia_builder_api/academia_builder/settings.py` and temporarily change `EMAIL_BACKEND` to `'django.core.mail.backends.console.EmailBackend'`. Activation and reset links will print directly in your Docker terminal.

If you want to test the two-step OAuth onboarding flow, register an application in the respective developer consoles and add the matching redirect URIs from your `.env.local`:

#### [Google Cloud Console](https://console.cloud.google.com/)

1. **Create & Configure Project:** Click the project dropdown at the top-left, choose **New Project**, name it `Academia Builder`, and make sure it is selected. Once you're in your new project, press the **Get Started** button, enter an **App name** (e.g., `Academia Builder`), select your **User support email**, choose **External** for Audience, and enter your **Contact email**.
2. **Create Credentials:** Go to **APIs & Services > + Create Credentials > OAuth client ID** and configure:
   - **Application type:** `Web application`
   - **Authorised JavaScript origins:** `http://localhost:3000`
   - **Authorised redirect URIs:** `http://localhost:3000/auth/google`
3. **Save Keys:** Copy the **Client ID** (`GOOGLE_AUTH_KEY`) and **Client Secret** (`GOOGLE_AUTH_SECRET_KEY`) into `academia_builder_api/.env.local`.
4. **Add Yourself as a Test User:** New External apps remain in **Testing** mode by default, which blocks all logins unless the email is whitelisted. Go to **Audience**, click **+ Add users**, add the Gmail address you will test with locally, and click **Save** _(otherwise Google will return `Error 403: access_denied`)_.

#### [Microsoft Entra / Azure Portal](https://azure.com)

1. **Register Application:** Navigate to **Microsoft Entra ID > App registrations > + New registration**.
   - **Name:** Enter an application name (e.g., `Academia Builder`).
   - **Supported account types:** Select **Accounts in any organizational directory (Any Microsoft Entra ID tenant - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)** so you can test with personal Outlook/Hotmail accounts.
   - **Redirect URI:** Select **Web** from the dropdown, enter `http://localhost:3000/auth/microsoft`, and click **Register**.
2. **Copy Client ID:** On the app's **Overview** page, copy the **Application (client) ID** (`MICROSOFT_AUTH_KEY`) into `academia_builder_api/.env.local`.
3. **Generate Client Secret:** Go to **Certificates & secrets > Client secrets > + New client secret**, add a description, and click **Add**.
4. **Save Secret Value:** Copy the secret's **Value** _(not the Secret ID)_ immediately and paste it as `MICROSOFT_AUTH_SECRET_KEY` in `academia_builder_api/.env.local`.

> **Note:** Whenever you add or update values in `academia_builder_api/.env.local`, recreate your backend containers from `academia_builder_api/` so Docker injects the new environment variables:
>
> ```bash
> docker-compose up -d
> ```

---

## API Reference (Postman Verified)

All endpoints below are prefixed with `/api/`.

### Authentication & Users

| Method         | Endpoint                             | Access        | Description                                                                          |
| -------------- | ------------------------------------ | ------------- | ------------------------------------------------------------------------------------ |
| `POST`         | `/api/users/`                        | Public        | Register a new `teacher` or `student` account                                        |
| `POST`         | `/api/users/activation/`             | Public        | Activate an account using `uid` and `token`                                          |
| `POST`         | `/api/jwt/create/`                   | Public        | Authenticate and set HTTP-only JWT cookies                                           |
| `POST`         | `/api/jwt/refresh/`                  | Cookie        | Refresh the access token using the refresh cookie                                    |
| `POST`         | `/api/jwt/verify/`                   | Cookie        | Verify the access token and return `account_type`                                    |
| `POST`         | `/api/logout/`                       | Authenticated | Clear the `access` and `refresh` cookies                                             |
| `GET` / `POST` | `/api/o/<provider>/`                 | Public        | Initiate or complete Google (`google-oauth2`) / Microsoft (`microsoft-graph`) OAuth2 |
| `POST`         | `/api/complete-signup/`              | Public        | Complete OAuth signup using the Redis cache token and selected role                  |
| `POST`         | `/api/users/reset_password/`         | Public        | Request a password reset email                                                       |
| `POST`         | `/api/users/reset_password_confirm/` | Public        | Confirm a password reset using `uid`, `token`, and a new password                    |

### Classrooms

| Method   | Endpoint                               | Access            | Description                                                           |
| -------- | -------------------------------------- | ----------------- | --------------------------------------------------------------------- |
| `GET`    | `/api/classroom/list-classrooms/`      | Teacher / Student | List classrooms with role-restricted `?fields=` filtering             |
| `POST`   | `/api/classroom/create/`               | Teacher           | Create a classroom linked to a course and generate a unique join code |
| `PATCH`  | `/api/classroom/rename/<id>/`          | Teacher (Owner)   | Rename a classroom                                                    |
| `DELETE` | `/api/classroom/delete/<id>/`          | Teacher (Owner)   | Permanently delete a classroom                                        |
| `POST`   | `/api/classroom/join-student/`         | Student           | Join a classroom using its 10-character `unique_code`                 |
| `DELETE` | `/api/classroom/<id>/remove-students/` | Teacher (Owner)   | Remove one or more `student_ids` from a classroom                     |

### Courses & Question Bank

| Method | Endpoint                                        | Access            | Description                                                             |
| ------ | ----------------------------------------------- | ----------------- | ----------------------------------------------------------------------- |
| `GET`  | `/api/courses/list-courses/`                    | Teacher / Student | Retrieve all available courses                                          |
| `GET`  | `/api/courses/retrieve-topic-list/<course_id>/` | Teacher / Student | Retrieve modules and nested subtopics for a course                      |
| `GET`  | `/api/courses/filter-questions/<course_id>/`    | Teacher / Student | Filter questions by comma-separated `module_ids` and/or `subtopics_ids` |

---

## Author

Developed by [Vertical-JEEV](https://github.com/Vertical-JEEV).

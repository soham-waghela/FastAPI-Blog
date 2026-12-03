# FastAPI Blog

A full-stack async blog application built with FastAPI, SQLAlchemy, Alembic, Jinja2, and SQLite/PostgreSQL. It provides server-rendered pages plus a JSON API for authentication, users, posts, pagination, and profile pictures.

## Features

- User registration and login with JWT bearer authentication
- Argon2 password hashing
- Create, read, update, and delete blog posts
- Author-only post and account updates
- Public and private user API representations
- Paginated post feeds and per-user post feeds
- Profile picture upload, resizing, JPEG conversion, and deletion
- Server-rendered home, post, login, registration, account, and user-post pages
- SQLAlchemy async database access
- Alembic database migrations
- Automatic interactive API documentation with Swagger UI and ReDoc

## Tech Stack

- **Backend:** FastAPI
- **Database:** SQLAlchemy 2 async + SQLite or PostgreSQL
- **Migrations:** Alembic
- **Templates:** Jinja2
- **Authentication:** PyJWT and pwdlib/Argon2
- **Validation:** Pydantic 2 and Pydantic Settings
- **Images:** Pillow
- **Package and environment management:** uv

## Project Structure

```text
FastAPI_Blog/
├── main.py                 # FastAPI application and HTML routes
├── auth.py                 # Password hashing and JWT authentication
├── config.py               # Environment-based application settings
├── database.py             # Async SQLAlchemy engine and session
├── models.py               # User, Post, and password reset models
├── schemas.py              # Pydantic request and response models
├── image_utils.py          # Profile picture processing
├── populate_db.py          # Seed database with demo users and posts
├── routers/
│   ├── users.py            # User and authentication API
│   └── posts.py            # Post API
├── templates/              # Jinja2 HTML templates
├── static/                 # CSS, JavaScript, icons, and default image
├── media/profile_pics/     # Uploaded profile pictures
├── alembic/                # Database migration history
└── pyproject.toml          # Project dependencies and metadata
```

## Requirements

- Python 3.14 or newer
- uv
- A SQLite or PostgreSQL database

## Configuration

Create a `.env` file in the project root:

```dotenv
DATABASE_URL=sqlite+aiosqlite:///./blog.db
SECRET_KEY=replace-with-a-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
MAX_UPLOAD_SIZE_BYTES=5242880
POSTS_PER_PAGE=10
```

The settings are loaded by `pydantic-settings`, so environment variable names are case-insensitive. `DATABASE_URL` and `SECRET_KEY` are required.

For PostgreSQL, use an async-compatible URL, for example:

```dotenv
DATABASE_URL=postgresql+psycopg://username:password@localhost:5432/fastapi_blog
```

Generate a suitable secret locally, for example:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Do not commit the real `.env` file or secret key.

## Installation

From the repository root:

```powershell
uv sync
```

Apply the database migrations:

```powershell
uv run alembic upgrade head
```

## Running the Application

Development server with hot reload:

```powershell
uv run fastapi dev main.py
```

Or run it through Uvicorn:

```powershell
uv run uvicorn main:app --reload
```

Open:

- Application: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## Database Setup

Create a migration after changing the SQLAlchemy models:

```powershell
uv run alembic revision --autogenerate -m "describe the change"
```

Apply migrations:

```powershell
uv run alembic upgrade head
```

Rollback the latest migration:

```powershell
uv run alembic downgrade -1
```

## Demo Data

The repository includes a seed script that clears existing users and posts, creates demo users, uploads sample profile pictures, creates 44 posts, and adjusts their posting dates.

**Warning:** `populate_db.py` deletes existing users and posts and removes uploaded profile pictures from `media/profile_pics`.

```powershell
uv run python populate_db.py
```

The script requires the application settings and database to be available in `.env`.

## Main Pages

| Page | URL |
| --- | --- |
| Home | `/` |
| Post details | `/posts/{post_id}` |
| User posts | `/users/{user_id}/posts` |
| Login | `/login` |
| Register | `/register` |
| Account | `/account` |

## API Endpoints

### Users

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/users` | Public | Create a user |
| `POST` | `/api/users/token` | Public | Log in with email and password |
| `GET` | `/api/users/me` | Authenticated | Get the current user |
| `GET` | `/api/users/{user_id}` | Public | Get a public user profile |
| `GET` | `/api/users/{user_id}/posts` | Public | Get a user's posts with pagination |
| `PATCH` | `/api/users/{user_id}` | Owner | Update username or email |
| `DELETE` | `/api/users/{user_id}` | Owner | Delete the account |
| `PATCH` | `/api/users/{user_id}/picture` | Owner | Upload a profile picture |
| `DELETE` | `/api/users/{user_id}/picture` | Owner | Remove a profile picture |

OAuth2 login expects the registered email in the form's `username` field:

```powershell
curl -X POST "http://127.0.0.1:8000/api/users/token" `
  -H "Content-Type: application/x-www-form-urlencoded" `
  -d "username=user@example.com&password=yourpassword"
```

Use the returned token as a bearer token:

```text
Authorization: Bearer <access-token>
```

### Posts

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/posts` | Public | List posts with pagination |
| `POST` | `/api/posts` | Authenticated | Create a post |
| `GET` | `/api/posts/{post_id}` | Public | Get one post |
| `PUT` | `/api/posts/{post_id}` | Author | Replace a post |
| `PATCH` | `/api/posts/{post_id}` | Author | Partially update a post |
| `DELETE` | `/api/posts/{post_id}` | Author | Delete a post |

Pagination parameters:

- `skip`: number of posts to skip, starting at `0`
- `limit`: page size, from `1` to `100`

Example:

```text
GET /api/posts?skip=0&limit=10
```

## Development Notes

- Uploaded images are stored in `media/profile_pics/` and exposed at `/media/profile_pics/{filename}`.
- The uploaded image maximum is 5 MB by default.
- Profile images are resized and cropped to 300 x 300 pixels.
- The default profile image is `static/profile_pics/default.jpg`.
- Password reset database structures are defined in the models/migrations, but password-reset HTTP workflows are not currently implemented.
- No automated test suite is currently included.
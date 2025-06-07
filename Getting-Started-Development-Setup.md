# Development Setup

This guide will help you set up a local development environment for MailApe.

## Prerequisites

- Python 3.x
- PostgreSQL
- Redis (for Celery task queue)
- Git

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/onouek/MailApe.git
cd MailApe
```

### 2. Create Virtual Environment

```bash
python3 -m venv mailape_env
source mailape_env/bin/activate  # On Windows: mailape_env\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.dev.txt
```

**Dependencies installed:**
- Django and related packages
- PostgreSQL driver (psycopg2-binary)
- Celery with Redis support
- Development tools (coverage for testing)

Source: [requirements.common.txt](https://github.com/onouek/MailApe/blob/main/requirements.common.txt) and [requirements.dev.txt](https://github.com/onouek/MailApe/blob/main/requirements.dev.txt)

### 4. Database Setup

#### Install PostgreSQL
- **macOS**: `brew install postgresql`
- **Ubuntu**: `sudo apt-get install postgresql postgresql-contrib`
- **Windows**: Download from [postgresql.org](https://www.postgresql.org/download/)

#### Create Database
```bash
createdb mailape_dev
```

### 5. Environment Configuration

Create environment variables for Django:

```bash
export DJANGO_SECRET_KEY="your-secret-key-here"
export DJANGO_LOG_LEVEL="DEBUG"
```

**Note**: The application uses environment variables for configuration as defined in the settings.

Source: [common_settings.py#L23](https://github.com/onouek/MailApe/blob/main/django/config/common_settings.py#L23)

### 6. Redis Setup (for Celery)

#### Install Redis
- **macOS**: `brew install redis`
- **Ubuntu**: `sudo apt-get install redis-server`
- **Windows**: Use Docker or WSL

#### Start Redis
```bash
redis-server
```

### 7. Database Migration

```bash
cd django
python manage.py migrate
```

### 8. Create Superuser

```bash
python manage.py createsuperuser
```

### 9. Run Development Server

```bash
python manage.py runserver
```

The application will be available at `http://localhost:8000`

### 10. Start Celery Worker (Optional)

For background email processing, start a Celery worker in a separate terminal:

```bash
cd django
celery -A config worker -l info
```

## Development Settings

The project uses `development_settings.py` by default as configured in `manage.py`.

Source: [manage.py#L6](https://github.com/onouek/MailApe/blob/main/django/manage.py#L6)

## Directory Structure

```
MailApe/
├── django/                 # Main Django application
│   ├── config/            # Django settings and configuration
│   ├── mailinglist/       # Core mailing list functionality
│   ├── user/              # User management
│   └── manage.py          # Django management script
├── requirements.*.txt     # Python dependencies
├── scripts/               # Setup and deployment scripts
└── cloudformation/        # AWS infrastructure templates
```

## Next Steps

- [Quick Start Guide](Getting-Started-Quick-Start) - Get the application running quickly
- [Architecture Overview](Getting-Started-Architecture-Overview) - Understand the system design
- [Core Concepts](Getting-Started-Core-Concepts) - Learn about mailing lists and subscribers
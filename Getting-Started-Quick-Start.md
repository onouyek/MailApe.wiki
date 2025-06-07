# Quick Start Guide

Get MailApe running in 5 minutes with minimal setup.

## Prerequisites

- Python 3.x
- PostgreSQL
- Git

## Quick Setup

### 1. Clone and Setup

```bash
git clone https://github.com/onouek/MailApe.git
cd MailApe
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.dev.txt
```

### 2. Database Setup

```bash
# Create PostgreSQL database
createdb mailape_dev

# Set required environment variables
export DJANGO_SECRET_KEY="development-secret-key-change-in-production"
export DJANGO_LOG_LEVEL="DEBUG"
```

### 3. Initialize Django

```bash
cd django
python manage.py migrate
python manage.py createsuperuser
```

### 4. Run the Application

```bash
python manage.py runserver
```

Visit `http://localhost:8000` to access MailApe.

## Quick Tour

### 1. Admin Interface
- Go to `http://localhost:8000/admin/`
- Login with your superuser credentials
- Explore the Django admin interface

### 2. Create Your First Mailing List
- Navigate to the main application
- Register a new user account or login
- Create a new mailing list
- Add subscribers to your list

### 3. Send Your First Message
- Compose a message for your mailing list
- The system will automatically queue the message for delivery

## Default Configuration

The quick start uses these default settings:

- **Database**: PostgreSQL (local)
- **Django Settings**: `development_settings.py`
- **Debug Mode**: Enabled
- **Email Backend**: Console (emails printed to terminal)

Source: [manage.py](https://github.com/onouek/MailApe/blob/main/django/manage.py) and [development_settings.py](https://github.com/onouek/MailApe/blob/main/django/config/development_settings.py)

## What's Missing in Quick Start

For a full development environment, you'll also want to:

- **Redis & Celery**: For background email processing
- **Email Configuration**: For actual email delivery
- **Production Settings**: For deployment

See the [Development Setup](Getting-Started-Development-Setup) guide for complete installation.

## Troubleshooting

### Database Connection Issues
- Ensure PostgreSQL is running
- Verify database name and permissions
- Check that `psycopg2-binary` is installed

### Django Errors
- Verify virtual environment is activated
- Check that all requirements are installed
- Ensure environment variables are set

### Next Steps

- [Architecture Overview](Getting-Started-Architecture-Overview) - Understand how MailApe works
- [Core Concepts](Getting-Started-Core-Concepts) - Learn about the data model
- [Development Setup](Getting-Started-Development-Setup) - Complete development environment
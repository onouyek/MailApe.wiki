# MailApe Wiki

> A Django-based mailing list manager

**Language:** [English](Home) | [日本語](JA-Home)

## Project Overview

MailApe is a Django web application that enables users to create and manage mailing lists with subscriber management and email sending capabilities. The system provides functionality for:

- Creating and managing mailing lists
- Subscriber registration with email confirmation
- Message composition and distribution to confirmed subscribers
- User authentication and authorization
- Background email processing with Celery

## Quick Navigation

### Getting Started
- [Development Setup](Getting-Started-Development-Setup) - Set up your development environment
- [Quick Start](Getting-Started-Quick-Start) - Get MailApe running in 5 minutes
- [Architecture Overview](Getting-Started-Architecture-Overview) - High-level system design
- [Core Concepts](Getting-Started-Core-Concepts) - Essential concepts and terminology

### Architecture
- [Technology Stack](Architecture-Technology-Stack) - Languages, frameworks, and tools
- [System Design](Architecture-System-Design) - Overall architecture and design patterns
- [Module Structure](Architecture-Module-Structure) - Code organization and dependencies
- [Data Flow](Architecture-Data-Flow) - How data moves through the system

### Development
- [Local Development](Development-Guides-Local-Development) - Running locally
- [Code Styles](Development-Guides-Code-Styles) - Coding conventions and style guide
- [Testing Strategy](Testing-Testing-Strategy) - Testing approach

### Deployment
- [Build Process](Deployment-Build-Process) - How to build the project
- [Configuration](Deployment-Configuration) - Environment configuration
- [Infrastructure](Deployment-Infrastructure) - Infrastructure requirements
- [Deployment Guide](Deployment-Deployment-Guide) - Deployment procedures

### Security
- [Authentication](Security-Authentication) - User authentication implementation
- [Authorization](Security-Authorization) - Access control
- [Security Best Practices](Security-Security-Best-Practices) - Secure coding guidelines

## Key Resources

- **Repository**: [GitHub Repository](https://github.com/onouek/MailApe)
- **Documentation**: This wiki
- **Issue Tracker**: [GitHub Issues](https://github.com/onouek/MailApe/issues)

## Technology Stack Summary

- **Backend**: Django 3.x with Python
- **Database**: PostgreSQL
- **Task Queue**: Celery with Redis
- **Frontend**: Django Templates with Bootstrap 4 (Crispy Forms)
- **API**: Django REST Framework
- **Infrastructure**: AWS (RDS, SQS, EC2)
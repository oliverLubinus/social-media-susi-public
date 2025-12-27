# Configuration Guide

## Environment Variables (.env)
- AWS, OneDrive, Instagram, Gmail credentials
- S3 bucket and region
- API keys

## config.yaml
- References secrets from .env
- OneDrive, S3, and email settings
- Logging configuration
- Workflow options (polling, schedule)

## Recommendations
- Never commit secrets to version control
- Use Docker secrets or environment variables in production

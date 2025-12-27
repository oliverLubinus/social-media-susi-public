# System Architecture

## Overview
Social Media Susi is built as a modular Python application. It integrates with OneDrive, AWS S3, and Instagram via their APIs. The system is designed for extensibility, reliability, and automation.

## Components
- **OneDrive Monitor:** Polls or listens for new images in a specified folder.
- **Metadata Extractor:** Extracts metadata from images.
- **Caption Generator:** Uses templates or generative AI to create captions.
- **Post Generator:** Creates social media posts based on a provided topic and a news API.
- **S3 Uploader:** Uploads images to AWS S3 for public access.
- **Social Poster:** Posts images and captions to Instagram (modular for other platforms).
- **Notification System:** Sends email notifications for errors and successes.

## Data Flow
1. New image detected in OneDrive
2. Image downloaded and metadata extracted
3. Caption and Post generated
4. Image uploaded to S3
5. Public S3 URL posted to Instagram
6. Notifications sent

## Deployment
- Can run locally or in Docker
- Uses environment variables and config files for secrets and settings

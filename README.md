# Social Media Susi

## Project Overview
Social Media Susi is a modular, extensible automation agent for social media workflows. It monitors a OneDrive folder for new images, extracts metadata, generates captions, uploads images to AWS S3, and posts to Instagram. The system is designed for easy extension to new use cases and platforms, with robust error handling and notification features.

## Feature List
- Monitors OneDrive for new images
- Creates posts based on a given topic using a news API for up-to-date content for LinkedIn, X, or Instagram
- Extracts image metadata (title, comments, etc.)
- Generates captions using templates or generative AI
- Uploads images to AWS S3 for public hosting
- Posts to Instagram (and is extendable to other platforms)
- Sends email notifications for errors and successful posts
- Robust logging and error handling with retries
- Runs on a schedule or in polling mode (Docker-ready)

## Technology Stack
- Python 3
- AWS S3
- Microsoft OneDrive API
- Instagram Graph API
- Docker
- Gmail API (for notifications)
- PowerShell (for automation scripts)

## Vision & Roadmap
- Extend to more social platforms (LinkedIn, Facebook, etc.)
- Add more AI-driven content generation
- Improve error handling and self-healing
- Provide a web dashboard for monitoring and configuration

## Interested in more details?
- Contact: oliver.lubinus@gmail.com

## Interested in more details?
See the `docs/` folder for architecture, workflows, configuration, and use cases.

# Workflow Descriptions

## Image Workflow
1. Detect new image in OneDrive
2. Download image
3. Extract metadata
4. Generate caption
5. Check and shrink image if >8MB
6. Upload to AWS S3
7. Wait for S3 availability
8. Post to Instagram
9. Send notification email

## Excel Workflow
1. Read new rows from Excel in OneDrive
2. Generate post content
3. Post to social platforms
4. Log and notify

## Error Handling
- Retries for API failures
- Email notifications for errors
- Logging to file

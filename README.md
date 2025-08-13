# Brand Spark UK Email Server

This is the email server for Brand Spark UK, designed to be deployed on Vercel.

## 🚀 Deployment to Vercel

### Step 1: Prepare Files
Make sure your `email-server` directory contains:
- `vercel.json` - Vercel configuration
- `api/send-email.js` - Email sending endpoint
- `api/health.js` - Health check endpoint
- `package.json` - Dependencies

### Step 2: Push to GitHub
1. Create a new repository for the email server
2. Push this `email-server` directory to GitHub
3. Make sure the repository is public or connected to Vercel

### Step 3: Deploy on Vercel
1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import your GitHub repository
4. Vercel will automatically detect the Node.js project

### Step 4: Set Environment Variables
In your Vercel project dashboard:
1. Go to **Settings** → **Environment Variables**
2. Add these variables:
   ```
   EMAIL_HOST=mail.spacemail.com
   EMAIL_PORT=465
   EMAIL_USER=sales@brandingeazeltd.com
   EMAIL_PASS=your_actual_password
   EMAIL_FROM=sales@brandingeazeltd.com
   ```

### Step 5: Deploy
1. Click "Deploy"
2. Wait for deployment to complete
3. Copy your Vercel URL (e.g., `https://email-server-abc123.vercel.app`)

## 🔧 API Endpoints

### POST `/api/send-email`
Sends emails using the configured SMTP settings.

**Request Body:**
```json
{
  "to": "recipient@example.com",
  "subject": "Email Subject",
  "html": "<p>Email content</p>",
  "text": "Plain text version",
  "config": {
    "replyTo": "reply@example.com"
  }
}
```

### GET `/api/health`
Health check endpoint that shows server status and environment variable status.

## 📧 Email Configuration

The server uses these environment variables:
- `EMAIL_HOST` - SMTP server hostname
- `EMAIL_PORT` - SMTP server port (usually 465 for SSL)
- `EMAIL_USER` - SMTP username
- `EMAIL_PASS` - SMTP password
- `EMAIL_FROM` - Default from email address

## 🔒 Security Notes

- CORS is enabled for all origins (`*`)
- Only POST requests are accepted for `/api/send-email`
- Only GET requests are accepted for `/api/health`
- Environment variables are used for sensitive data

## 🐛 Troubleshooting

1. **404 Error**: Make sure `vercel.json` is in the root directory
2. **Environment Variables**: Check if all required variables are set in Vercel
3. **CORS Issues**: Verify the API endpoints are accessible
4. **Email Failures**: Check SMTP credentials and server settings

## 📞 Support

If you encounter issues:
1. Check Vercel deployment logs
2. Verify environment variables are set correctly
3. Test the health endpoint first
4. Check SMTP server connectivity

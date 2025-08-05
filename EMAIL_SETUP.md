# Email Invitation Setup for Video Playground

The Video Playground application now supports sending real email invitations to users. There are three methods available:

## Method 1: EmailJS (Recommended for automatic sending)

EmailJS allows sending emails directly from the browser without requiring a backend server.

### Setup Steps:

1. **Sign up for EmailJS**
   - Go to [https://www.emailjs.com/](https://www.emailjs.com/)
   - Create a free account

2. **Create an Email Service**
   - In your EmailJS dashboard, go to "Email Services"
   - Add a new service (Gmail, Outlook, etc.)
   - Follow the setup instructions for your email provider

3. **Create an Email Template**
   - Go to "Email Templates" in your dashboard
   - Create a new template with these variables:
     - `{{to_email}}` - recipient email
     - `{{subject}}` - email subject
     - `{{message}}` - email body
     - `{{invitation_link}}` - the invitation link

4. **Get Your Configuration**
   - Go to "Integration" to get your Public Key
   - Note your Service ID and Template ID

5. **Configure the Application**
   - Open `src/index.html`
   - Find the EMAIL_CONFIG section (around line 1203)
   - Uncomment and fill in your configuration:
   ```javascript
   window.EMAIL_CONFIG = {
     publicKey: 'your_public_key_here',
     serviceId: 'your_service_id_here',
     templateId: 'your_template_id_here'
   };
   ```

## Method 2: Default Email Client (Mailto)

If EmailJS is not configured, the application will automatically open the user's default email client (Outlook, Gmail app, etc.) with a pre-filled email.

### How it works:
- User enters an email address
- Clicks "Send Invite"
- Default email client opens with pre-written invitation
- User sends the email manually

## Method 3: Manual Copy (Fallback)

If neither EmailJS nor the email client works, the invitation message is copied to the clipboard for manual sending.

## Current Features:

✅ Email address validation  
✅ Loading state feedback  
✅ Multiple fallback methods  
✅ Professional email template  
✅ Automatic link inclusion  
✅ Error handling  

## Usage:

1. Open the Video Playground application
2. Click the "Invite" button in the taskbar
3. Enter a valid email address
4. Click "Send Invite"
5. The system will try methods in this order:
   - EmailJS (if configured)
   - Default email client
   - Copy to clipboard

## Troubleshooting:

- **Email not sent**: Check if EmailJS is properly configured
- **Email client doesn't open**: Browser security settings may block mailto links
- **Nothing happens**: Check browser console for errors

## Security Notes:

- EmailJS configuration should use environment-specific keys
- Never commit real API keys to version control
- Consider rate limiting for production use

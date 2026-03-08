# MarketSense SaaS Authentication System

This project implements a complete authentication system for the MarketSense SaaS landing page with login/signup functionality, dashboard, and insight request form.

## Features

- **User Authentication**: Login and signup with email/password
- **Dashboard**: User dashboard to submit startup details
- **Insight Request Form**: Multi-step form for requesting market insights
- **Email Notifications**: Form submissions sent to admin email
- **Responsive Design**: Works on all device sizes

## Tech Stack

- HTML/CSS/JS (Static Site)
- Supabase (Authentication & Database)
- EmailJS (Email Delivery)
- Tailwind-inspired styling (using custom CSS)

## Setup Instructions

### 1. Supabase Setup

1. Go to [Supabase Dashboard](https://app.supabase.com/)
2. Create a new project
3. Go to Authentication > Providers
   - Enable email sign-ups and password recovery
4. Go to SQL Editor and run these commands to create tables:
   ```sql
   CREATE TABLE users (
     id TEXT PRIMARY KEY,
     email TEXT UNIQUE NOT NULL,
     full_name TEXT,
     created_at TIMESTAMP DEFAULT NOW()
   );
   
   CREATE TABLE insight_requests (
     id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
     user_id UUID REFERENCES users(id),
     email TEXT NOT NULL,
     startup_name TEXT NOT NULL,
     website_url TEXT,
     startup_description TEXT,
     target_audience TEXT,
     known_competitors TEXT,
     biggest_challenge TEXT,
     budget_range TEXT,
     submitted_at TIMESTAMP DEFAULT NOW(),
     report_status TEXT DEFAULT 'pending',
     report_url TEXT,
     report_generated_at TIMESTAMP
   );
   ```
5. Get your project URL and anon key:
   - Go to Project Settings > API
   - Copy the URL and anon key

### 2. Update Supabase Config

In `js/auth.js`, your Supabase configuration is already set with the values you provided:

```javascript
const SUPABASE_URL = 'https://fqvgpiofiwmejogykkqp.supabase.co';
const SUPABASE_ANON_KEY = 'sb_publishable__pWyO57-J3LilZjpgQ7xig_l0zZKRAD';
```

If you need to update these with your own Supabase project credentials, replace the values in the file.

### 3. EmailJS Setup (Optional)

1. Go to [EmailJS](https://www.emailjs.com/)
2. Create an account
3. Connect an email service (Gmail, Outlook, etc.)
4. Create an email template
5. Update the email sending code in `js/form.js`:

```javascript
// Initialize EmailJS with your user ID
emailjs.init("your-user-id");

await emailjs.send('your-service-id', 'your-template-id', {
    to_email: 'your-admin-email@example.com',
    // ... other template parameters
});
```

### 4. Database Security Policies

For Supabase, you'll need to set up Row Level Security (RLS) policies. In your Supabase dashboard:

1. Go to Database > Tables
2. For the `users` table, enable RLS and add this policy:
   - Name: "Users can view own data"
   - Type: "SELECT"
   - Definition: `(id = auth.uid())`

3. For the `insight_requests` table, enable RLS and add this policy:
   - Name: "Users can view own requests"
   - Type: "SELECT"
   - Definition: `(user_id = auth.uid())`
   - Name: "Users can insert own requests"
   - Type: "INSERT"
   - Definition: `(user_id = auth.uid())`

### 5. Deploy

Deploy your site to Netlify, Vercel, or any static hosting service.

## File Structure

```
market.SAAS/
├── css/
│   ├── style.css         # Main stylesheet with auth components
│   └── variables.css     # CSS variables
├── js/
│   ├── main.js          # Main site JavaScript
│   ├── auth.js          # Authentication logic
│   └── form.js          # Form handling logic
├── index.html           # Landing page with auth modal
├── dashboard.html       # User dashboard
└── README.md           # This file
```

## How It Works

1. **Authentication Flow**:
   - User clicks "Login" in navbar
   - Auth modal appears with login/signup toggle
   - After authentication, navbar shows user dropdown

2. **Dashboard**:
   - Protected route accessible only when logged in
   - Shows user stats and insight request form

3. **Insight Request Form**:
   - Multi-step form to collect startup details
   - Validates input at each step
   - Stores data in Firebase and sends email notification

## Customization

- Modify colors in `css/variables.css`
- Adjust form fields in `dashboard.html`
- Update email template in `js/form.js`
- Customize dashboard content as needed

## Security Considerations

- Implement proper Firebase security rules
- Validate all inputs on client and server
- Use HTTPS in production
- Regularly audit access permissions
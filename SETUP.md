# WoMaH Outlook Calendar App - Setup Guide

## Quick Setup (5 minutes, completely free!)

### Step 1: Register Your App with Microsoft Azure

1. Go to [Azure Portal](https://portal.azure.com) and sign in with your Microsoft account
2. Navigate to **Azure Active Directory** > **App registrations** > **New registration**
3. Fill in the details:
   - **Name**: `WoMaH Time Tracker` (or any name you prefer)
   - **Supported account types**: Select "Accounts in this organizational directory only" or "Accounts in any organizational directory"
   - **Redirect URI**: Select "Single-page application (SPA)" and enter:
     - For local testing: `http://localhost:8000`
     - For GitHub Pages: `https://YOUR-USERNAME.github.io/womah/`
4. Click **Register**

### Step 2: Configure API Permissions

1. After registration, go to **API permissions** in the left menu
2. Click **Add a permission**
3. Select **Microsoft Graph** > **Delegated permissions**
4. Add these permissions:
   - `Calendars.Read` - Read your calendars
   - `User.Read` - Sign in and read user profile
5. Click **Add permissions**
6. (Optional) Click **Grant admin consent** if you're an admin

### Step 3: Get Your Application (Client) ID

1. Go to **Overview** in the left menu
2. Copy the **Application (client) ID** (it looks like: `12345678-1234-1234-1234-123456789abc`)
3. Open the `app.html` file and replace `YOUR_CLIENT_ID_HERE` with your actual Client ID

### Step 4: Run the App

**Option A: Run locally with Python (easiest)**
```bash
# In the womah directory, run:
python3 -m http.server 8000

# Then open: http://localhost:8000/app.html
```

**Option B: Run locally with Node.js**
```bash
npx http-server -p 8000

# Then open: http://localhost:8000/app.html
```

**Option C: Deploy to GitHub Pages (for permanent hosting)**
1. Push all files to your GitHub repository
2. Go to repository **Settings** > **Pages**
3. Select branch `main` and folder `/ (root)`
4. Your app will be available at: `https://YOUR-USERNAME.github.io/womah/app.html`
5. Update the Redirect URI in Azure AD to match this URL

## Usage

1. Open the app in your browser
2. Click **Connect to Outlook**
3. Sign in with your Microsoft account
4. Grant permissions to read your calendar
5. Select a date range to fetch events
6. Start categorizing your time!

## Features

- Direct Outlook calendar integration (no JSON exports needed!)
- Fetch events from all your calendars
- Multi-user support with local authentication
- Categorize time by client and activity type
- Daily and weekly summaries
- Admin dashboard for team management
- Export data as JSON
- All data stored locally in your browser

## Security & Privacy

- Your calendar data is fetched directly from Microsoft and stored only in your browser
- No backend server - everything runs client-side
- Your credentials never leave Microsoft's authentication service
- You can revoke access anytime from your Microsoft account settings

## Troubleshooting

**"Invalid redirect URI" error:**
- Make sure the redirect URI in Azure AD matches exactly where you're hosting the app
- For local testing, use `http://localhost:8000` (not 127.0.0.1)

**"Permission denied" error:**
- Check that you've added the correct API permissions in Azure AD
- Try signing out and signing in again

**No events showing up:**
- Verify you have events in your Outlook calendar for the selected date range
- Check that events are between 8am-6pm (working hours filter)
- Make sure you granted calendar read permissions

## Cost

Everything is 100% FREE:
- Azure AD app registration: FREE
- Microsoft Graph API: FREE (included with your Microsoft 365 subscription)
- GitHub Pages hosting: FREE
- Local hosting: FREE

No credit card required, no hidden costs!

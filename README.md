# WoMaH Time Scribe
**(Wo)(Ma)n(H)ours Tracker**

A modern time tracking web app that connects directly to your **Outlook calendar** to help you categorize and track how you spend your work time. Perfect for consultants, project managers, and anyone who needs to track billable hours or understand where their time goes.

## What's New: Direct Outlook Integration! 🎉

No more manual JSON exports! The app now connects directly to your Microsoft 365 account and fetches calendar events automatically using the Microsoft Graph API.

## Key Features

### 🔐 Secure Microsoft Authentication
- OAuth 2.0 authentication via Microsoft
- Direct access to your Outlook calendars
- Secure token management

### 📅 Real-Time Calendar Sync
- Fetch events directly from Outlook
- Select custom date ranges
- Automatic filtering (8am-6pm working hours)
- Access all your calendars

### 🏷️ Smart Event Categorization
- Categorize by clientele (UHS Digital, UHS Supplier, UHS PMO, UHS Customer)
- Track activity type (Meeting/Planning, Building/Delivering, Jira Ticketing)
- Progress tracking while categorizing
- Skip events option

### 📊 Powerful Reporting
- Daily and Weekly views
- Visual breakdown with progress bars
- Total hours, event count, and percentage distribution
- Date picker for historical data

### 👥 Multi-User & Admin Features
- Login/register system for multiple users
- Admin/Manager role with special privileges
- View all users' data collectively or individually
- Export all data as JSON
- Clear all data option

### 💾 Local Data Storage
- All categorized data stored in browser localStorage
- Survives page refreshes
- Export/backup capability
- Your calendar data never touches our servers

## Quick Start

### 1. Setup (First Time Only - 5 minutes)

See **[SETUP.md](SETUP.md)** for detailed instructions on:
- Registering your app in Azure AD (free!)
- Configuring API permissions
- Getting your Client ID

### 2. Configure the App

Open `app.html` and replace `YOUR_CLIENT_ID_HERE` with your Azure AD Application (Client) ID:

```javascript
const msalConfig = {
  auth: {
    clientId: "YOUR_CLIENT_ID_HERE", // Replace this!
    ...
  }
};
```

### 3. Run the App

**Option A: Python (easiest)**
```bash
python3 -m http.server 8000
# Open: http://localhost:8000/app.html
```

**Option B: Node.js**
```bash
npx http-server -p 8000
# Open: http://localhost:8000/app.html
```

**Option C: GitHub Pages**
- Push to GitHub
- Enable GitHub Pages in repository settings
- Access at: `https://YOUR-USERNAME.github.io/womah/app.html`

### 4. Use the App

1. Click **"Connect to Outlook"**
2. Sign in with your Microsoft account
3. Grant calendar read permissions
4. Create a local user account
5. Select a date range and fetch events
6. Start categorizing your time!

## Files

- **`app.html`** - Main Outlook-integrated app (recommended)
- **`index.html`** - Legacy app with JSON file upload
- **`womah-standalone.html`** - Standalone version with embedded icons
- **`SETUP.md`** - Detailed setup instructions
- **`test-calendar.json`** - Sample calendar data for testing

## Technology Stack

- **React 18** - UI framework
- **MSAL.js 2.x** - Microsoft Authentication Library
- **Microsoft Graph API** - Calendar data access
- **Tailwind CSS** - Styling
- **LocalStorage** - Client-side data persistence

## Security & Privacy

- **No backend server** - Everything runs in your browser
- **Your data stays local** - Categorized events stored only in your browser
- **OAuth 2.0** - Industry-standard authentication
- **Read-only access** - App only reads your calendar, never modifies it
- **Revocable access** - Disconnect anytime from Microsoft account settings

## Cost

**100% FREE!**
- Azure AD app registration: FREE
- Microsoft Graph API: FREE (included with Microsoft 365)
- GitHub Pages hosting: FREE
- Local hosting: FREE

No credit card required, no hidden costs!

## Customization

### Change Categories

Edit the `categories` object in `app.html`:

```javascript
const categories = {
  clientele: ['Client A', 'Client B', 'Internal', 'Other'],
  activity: ['Development', 'Meetings', 'Documentation', 'Support']
};
```

### Adjust Working Hours Filter

Change the time filter in the event parsing logic (currently 8am-6pm):

```javascript
return hour >= 8 && hour < 18 && e.hours > 0;
```

## Troubleshooting

See **[SETUP.md](SETUP.md)** for common issues and solutions.

## Contributing

This is a standalone client-side app. Feel free to fork and customize for your needs!

## License

MIT License - Feel free to use and modify for your organization.

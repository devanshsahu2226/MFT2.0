# Tracker.io - Portfolio & Market Tracker

A comprehensive investment portfolio management app for Mutual Funds, NPS, and FD with real-time tracking and Google Sheets backend.

## Deployment to Vercel

1. **GitHub Repository**: Push this code to a new GitHub repository.
2. **Vercel Import**: Import the repository into Vercel.
3. **Environment Variables**: In the Vercel project settings, add the following environment variable:
   - `VITE_GAS_API_URL`: Your Google Apps Script Web App URL (the one you pasted into `.env.example`).
4. **Deploy**: Vercel will automatically detect the Vite setup and deploy the application.

## Google Apps Script Setup

The repository includes a `google-apps-script.js` file.
1. Create a new Google Apps Script project.
2. Paste the contents of `google-apps-script.js` into the script editor.
3. Deploy as a Web App with access for "Anyone".
4. Use the resulting URL as the `VITE_GAS_API_URL`.

## Features
- Real-time Nifty 50 tracking.
- Mutual Fund NAV lookup.
- NPS NAV tracking.
- Fixed Deposit (FD) calculator and tracker.
- Dark and Light mode support.
- User profile and authentication (via Google Sheets).

# Trendy Soka TV

A modern sports event streaming and IPTV web application built with Next.js, Supabase, and Tailwind CSS.

## Features

- **Live Sports Events**: Watch live sports events with multi-stream support
- **IPTV Channels**: Browse and watch IPTV channels by category
- **Rewarded Ads**: Ad-based unlock system with configurable grace period
- **Admin Panel**: Full CRUD operations for events, channels, categories, and users
- **Real-time Updates**: Live updates for events and channels using Supabase Realtime
- **Authentication**: Simple email and password authentication with role-based access
- **Responsive Design**: Mobile-first design with bottom navigation
- **PWA Ready**: Progressive Web App capabilities

## Tech Stack

- **Framework**: Next.js 15 with App Router
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **Real-time**: Supabase Realtime

## Getting Started

### Prerequisites

- Node.js 18+ installed
- Supabase account and project

### Installation

1. Clone the repository
2. Install dependencies:
   \`\`\`bash
   npm install
   \`\`\`

3. Set up environment variables (already configured in your Vercel project)

4. **Configure Supabase Authentication**:
   - Go to your Supabase Dashboard
   - Navigate to Authentication > Providers > Email
   - **Disable "Confirm email"** to allow instant sign-up without email verification
   - Save the changes

5. **IMPORTANT: Run the SQL scripts in order** (in your Supabase SQL Editor):
   - `scripts/01-create-tables.sql` - Creates all database tables
   - `scripts/02-seed-data.sql` - Adds sample data
   - `scripts/03-create-admin-trigger.sql` - Sets up admin role assignment
   - `scripts/04-cleanup-expired-unlocks.sql` - Adds cleanup function
   - `scripts/05-disable-email-confirmation.sql` - Configures auth settings
   - `scripts/06-create-default-admin.sql` - Creates default admin user

6. Create the admin account:
   - Go to the sign-up page at `/auth/signup`
   - Sign up with email: `admin@trendysoka.tv`
   - Use any password you prefer (recommended: strong password)
   - The system will automatically assign admin role to this email
   - You'll be signed in immediately

7. Run the development server:
   \`\`\`bash
   npm run dev
   \`\`\`

8. Open [http://localhost:3000](http://localhost:3000)

## Admin Panel

Access the admin panel at `/adminpop` (hidden from navigation).

To create an admin account:
- Sign up with email: `admin@trendysoka.tv`
- The trigger will automatically assign admin privileges
- Use a strong password for security

### Admin Features

- **Events Management**: Add, edit, delete live sports events
- **Channels Management**: Manage IPTV channels
- **Categories Management**: Organize content by categories
- **Users Management**: View users and manage roles
- **Settings**: Configure ad grace period and other app settings

## Database Schema

- `users`: User accounts with role-based access
- `events`: Live sports events with stream URLs
- `channels`: IPTV channels
- `categories`: Content categories
- `favourites`: User favorite channels
- `ad_unlocks`: Track rewarded ad unlocks
- `app_settings`: Configurable app settings

## Color Palette

- Primary: Emerald Green (#16A34A)
- Secondary: Electric Yellow (#FACC15)
- Background: Dark Navy (#0F172A)
- Text: Off-white (#F1F5F9)
- Accent: Blue (#3B82F6)

## Troubleshooting

### "Database error querying schema" Error

If you see this error when trying to sign in:

**Cause**: The database tables haven't been created yet.

**Solution**: 
1. Go to your Supabase Dashboard
2. Navigate to the SQL Editor
3. Run all SQL scripts from the `scripts` folder in order (01 through 06)
4. Wait for all scripts to complete successfully
5. Try signing in again

### Cannot Sign In After Running Scripts

If you still can't sign in after running the scripts:
1. Make sure you've disabled email confirmation in Supabase (step 4 above)
2. Try signing up with `admin@trendysoka.tv` first
3. Check the Supabase logs for any errors

## License

MIT

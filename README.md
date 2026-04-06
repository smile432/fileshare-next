# FileShare - Document Management System

A Next.js application for managing files and documents within organizations with department-based workflows.

## Features

- **File Management** - Upload, download, preview, and edit files
- **Organization & Departments** - Create organizations with department hierarchy
- **File Tracking** - Track file movements between departments
- **24-Hour Alerts** - Get notified when files aren't processed within 24 hours
- **Reports Dashboard** - View statistics on file ecosystem
- **In-Browser Editor** - Edit text-based files directly (md, txt, json, code files)
- **Role-Based Access** - Owner, Admin, Member, Viewer roles

---

## Prerequisites

Before you begin, make sure you have installed:

1. **Node.js** (version 18 or higher)
   - Download from: https://nodejs.org/
   - Verify installation: `node --version`

2. **npm** (comes with Node.js)
   - Verify installation: `npm --version`

3. **PostgreSQL Database**
   - You can use a free cloud database from https://neon.tech/
   - Or install PostgreSQL locally

---

## Setup Instructions

### Step 1: Install Dependencies

Open terminal in the project folder and run:

```bash
npm install
```

This will install all required packages. Wait for it to complete.

### Step 2: Setup Environment Variables

1. Create a file named `.env` in the project root folder
2. Copy the following content and fill in your values:

```env
# Database Connection
DATABASE_URL="postgresql://username:password@host:5432/database_name"

# NextAuth Secret (generate a random string)
AUTH_SECRET="your-secret-key-here-make-it-long-and-random"

# App URL
NEXTAUTH_URL="http://localhost:3000"
```

**How to get DATABASE_URL:**

If using Neon (recommended for beginners):
1. Go to https://neon.tech/ and create a free account
2. Create a new project
3. Copy the connection string from the dashboard
4. It looks like: `postgresql://user:pass@ep-xxx.region.aws.neon.tech/neondb`

**How to generate AUTH_SECRET:**

Run this in terminal:
```bash
openssl rand -base64 32
```
Or just type a long random string (at least 32 characters).

### Step 3: Setup Database

Run this command to create the database tables:

```bash
npm run db:push
```

You should see "Your database is now in sync with your Prisma schema."

### Step 4: Run the Application

Start the development server:

```bash
npm run dev
```

Open your browser and go to: **http://localhost:3000**

---

## Usage

### First Time Setup

1. Go to http://localhost:3000/register
2. Create an account (choose "Organization" type to create your own org)
3. Login at http://localhost:3000/login
4. Start uploading files!

### Key Pages

| Page | URL | Description |
|------|-----|-------------|
| Dashboard | /dashboard | Overview and stats |
| Files | /files | Manage your files |
| Reports | /reports | File ecosystem statistics |
| Folders | /folders | Organize files in folders |
| Upload | /upload | Upload new files |
| Organizations | /organizations | Manage organizations |

### File Editing

- Files with a **green pencil icon** can be edited in the browser
- Click the `...` menu and select "Edit Content" to open the editor
- Supported: .txt, .md, .json, .js, .py, .html, .css, and 30+ more
- Press `Ctrl+S` (or `Cmd+S` on Mac) to save

---

## Common Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm run start

# Push database changes
npm run db:push

# Open database viewer
npm run db:studio
```

---

## Troubleshooting

### "Database connection failed"
- Check your DATABASE_URL in .env file
- Make sure the database server is running
- Verify username and password are correct

### "Module not found" errors
- Delete `node_modules` folder
- Delete `package-lock.json`
- Run `npm install` again

### "Port 3000 already in use"
- Another app is using port 3000
- Either close that app, or run: `npm run dev -- -p 3001`

### Changes not showing
- Stop the server (Ctrl+C)
- Run `npm run dev` again

---

## Project Structure

```
fileshare-next/
├── src/
│   ├── app/              # Pages and API routes
│   ├── components/       # Reusable UI components
│   └── lib/              # Utilities (auth, database)
├── prisma/
│   └── schema.prisma     # Database schema
├── public/
│   └── uploads/          # Uploaded files stored here
├── .env                  # Environment variables (create this)
└── package.json          # Project dependencies
```

---

## Tech Stack

- **Framework:** Next.js 16
- **Database:** PostgreSQL with Prisma ORM
- **Authentication:** NextAuth.js
- **UI:** Tailwind CSS + shadcn/ui
- **Editor:** Monaco Editor (VS Code's editor)

---

## Support

If you encounter issues, check:
1. Node.js version is 18+
2. All environment variables are set correctly
3. Database is accessible
4. Run `npm install` completed without errors

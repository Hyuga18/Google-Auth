# Google-Auth

A minimal Next.js application that demonstrates Google OAuth sign-in using [NextAuth.js](https://next-auth.js.org/).

## Features

- Sign in with Google
- Display user name, email, and avatar when signed in
- Sign out button
- Loading state while session is being checked

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Hyuga18/Google-Auth.git
cd Google-Auth
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create a Google OAuth application

1. Go to the [Google Cloud Console](https://console.developers.google.com/).
2. Create a new project (or select an existing one).
3. Navigate to **APIs & Services → Credentials**.
4. Click **Create Credentials → OAuth client ID**.
5. Choose **Web application** as the application type.
6. Under **Authorized redirect URIs**, add:
   - `http://localhost:3000/api/auth/callback/google` (for local development)
   - `https://your-domain.com/api/auth/callback/google` (for production)
7. Copy the **Client ID** and **Client Secret**.

### 4. Configure environment variables

Copy the example env file and fill in your values:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
NEXTAUTH_SECRET=your-nextauth-secret   # generate with: openssl rand -base64 32
NEXTAUTH_URL=http://localhost:3000
```

### 5. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Required Environment Variables

| Variable               | Description                                              |
| ---------------------- | -------------------------------------------------------- |
| `GOOGLE_CLIENT_ID`     | OAuth 2.0 Client ID from Google Cloud Console           |
| `GOOGLE_CLIENT_SECRET` | OAuth 2.0 Client Secret from Google Cloud Console       |
| `NEXTAUTH_SECRET`      | Random secret used to sign/encrypt NextAuth.js tokens   |
| `NEXTAUTH_URL`         | Base URL of your app (e.g. `http://localhost:3000`)     |

## Callback URL

The NextAuth.js callback URL for Google is:

```
<NEXTAUTH_URL>/api/auth/callback/google
```

Register this URL in your Google OAuth application under **Authorized redirect URIs**.

## Tech Stack

- [Next.js 14](https://nextjs.org/) (App Router)
- [NextAuth.js v4](https://next-auth.js.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- TypeScript

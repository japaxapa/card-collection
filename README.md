# Card Collection

A card collection management application built with Next.js, TypeScript, and Supabase. The repository contains an initial application shell with Supabase authentication, an album listing page, and a typed database model for albums, cards, categories, and user-owned cards.

The project is at an early implementation stage: the database types describe a broader card-collection domain than the current UI exposes. The main implemented collection screen currently lists albums; card browsing and collection-management workflows were not identified in the routes reviewed.

## Features Implemented

### Authentication

- Supabase authentication configured with `@supabase/ssr`.
- Sign-in and sign-up routes.
- Server-side authentication state displayed in the navigation.
- Sign-out action.
- Email OTP confirmation route.
- Request proxy that refreshes the Supabase session and redirects unauthenticated users away from protected routes.
- Authentication checks are skipped when the required Supabase environment variables are missing.

### Albums

- An `/albums` page retrieves album records from the Supabase `albums` table.
- Albums are displayed with their name and description.
- Album cards link to an album-specific URL.
- The page currently displays a simple empty-state message when no albums are returned.

### Database model

The generated Supabase database types describe these tables:

| Table | Purpose represented by the schema |
| --- | --- |
| `albums` | Album metadata, including name, description, cover image URL, and creator. |
| `cards` | Cards belonging to an album, with a name and card number. |
| `categories` | Ordered categories associated with an album. |
| `card_categories` | Relationship between cards and categories. |
| `user_cards` | Cards owned by a user, including quantity and obtained date. |

The database types also describe a `get_missing_cards` function that returns cards missing from a user's album.

## Technology Stack

- **Next.js** with the App Router
- **React 19**
- **TypeScript 5**
- **Supabase** for authentication and database access
- **@supabase/ssr** for cookie-based server and browser clients
- **Tailwind CSS 3**
- **shadcn/ui-style components** built with Radix UI
- **Lucide React** for icons
- **PapaParse** dependency for CSV parsing

## Getting Started

### Requirements

- Node.js
- npm (the scripts below use npm)
- A Supabase project

### Install dependencies

```bash
npm install
```

### Configure environment variables

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

The application expects the corresponding Supabase project to contain the database tables and authentication configuration used by the app.

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production build

```bash
npm run build
npm start
```

### Lint

```bash
npm run lint
```

## Project Structure

```text
card-collection/
├── app/
│   ├── albums/
│   │   └── page.tsx             # Album listing
│   ├── auth/
│   │   ├── confirm/
│   │   │   └── route.ts         # Email OTP confirmation
│   │   ├── error/
│   │   │   └── page.tsx         # Authentication error screen
│   │   ├── login/
│   │   │   └── page.tsx         # Sign-in screen
│   │   └── sign-up/
│   │       └── page.tsx         # Registration screen
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx                 # Application home/navigation shell
├── components/
│   ├── ui/                      # Reusable UI primitives
│   ├── auth-button.tsx
│   ├── login-form.tsx
│   ├── logout-button.tsx
│   ├── sign-up-form.tsx
│   └── theme-switcher.tsx
├── lib/
│   ├── supabase/
│   │   ├── client.ts            # Browser Supabase client
│   │   ├── proxy.ts             # Session refresh and route protection
│   │   ├── server.ts            # Server Supabase client
│   │   └── types/
│   │       └── supabase.ts       # Generated database types
│   └── utils.ts
├── proxy.ts
├── next.config.ts
├── package.json
└── tsconfig.json
```

## Current Scope and Limitations

- The root page is still largely a starter shell; the original starter hero and tutorial sections are commented out.
- The albums page fetches and displays album metadata, but the album-specific destination route was not found in the reviewed application paths.
- The album listing uses client-side state and an effect for data fetching; the code includes a TODO to move this logic into a custom hook.
- Fetch errors are logged to the console, but the page does not display a dedicated error state.
- The database types describe cards, categories, and user-card ownership, but corresponding user-facing screens and workflows were not identified in the routes reviewed.
- The generated database types do not, by themselves, confirm that the corresponding schema, relationships, or RPC function are deployed in the connected Supabase project.
- No automated test suite or test files were identified in the reviewed project paths.
- The package manifest uses `latest` for Next.js and Supabase dependencies, which can make installs less reproducible over time.

## Project Focus

This repository is best described as an **early full-stack card-collection application prototype**. It demonstrates Next.js App Router structure, Supabase authentication with cookie-based sessions, browser/server database clients, and a relational data model for organizing albums and collectible cards. The current UI is still limited, so the database design is more complete than the user-facing collection functionality.

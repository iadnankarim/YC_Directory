# YC Directory

YC Directory is a modern web application built with **Next.js**, **Sanity.io**, and **Auth.js**. It provides a robust platform for managing and displaying directory-style content with secure authentication and a customizable CMS backend.

- Submit startup ideas with **title, description, category, image, and pitch content**.
- View all startups and **search** for them.
- **Vote** on or view startup pitches.
- Explore **author profiles** and startup stats such as **views**.

## Key Features & Components

### Root Layout (`RootLayout.tsx`)
- Loads global CSS and **EasyMDE** styles.
- Uses **WorkSans** font.
- Includes **Toaster notifications**.
- Wraps the app with `<html>` and `<body>`.

### Metadata
- Sets **page title** and **description** for SEO.

### Home Page (`Home.tsx`)
- Fetches startups from **Sanity**.
- Supports **search queries**.
- Displays **startup cards** and **editor picks**.
- Checks user **session**.

### Layout (`Layout.tsx`)
- Wraps pages with **Navbar**.
- Applies **global font styles**.

### Submit Startup Page
- Requires **login**.
- Redirects if not authenticated.
- Shows **StartupForm** for submissions.

### Startup Details Page
- Displays **author info, category, description, pitch (Markdown)**.
- Shows **editor picks** and **view count**.

### Navbar
- Shows **logo, navigation links, login/logout buttons, profile avatar**.
- Adapts display based on authentication status.

### Other Components
- **Ping** — animated view indicator.
- **SearchForm & SearchFormReset** — search bar and reset button.
- **StartupCard** — displays startup information.
- **StartupForm** — submits new startups with Markdown editor, validation, and toasts.
- **UserStartups** — shows user's startups.
- **View** — increments and displays view count.

### Sanity Queries
- Fetch **all startups**, single startup by ID, author’s startups, and view counts.

### Libraries
- **Next.js, React, Sanity.io, Tailwind CSS, MDEditor, Zod, Radix UI, Lucide icons, markdown-it**.

### Data Flow
1. Check **session**.
2. Fetch **data**.
3. Render **components**.
4. Validate and submit **new startups**.
5. Update **views** asynchronously.

### Styling & UI
- Responsive **Tailwind CSS cards**.
- Renders **Markdown content**.
- Interactive UI with **toast notifications**.


## Tech Stack
- **Frontend:** Next.js 15+, React, Tailwind CSS
- **Backend / CMS:** Sanity.io
- **Other:** MDEditor for pitch content, Lucide icons

## Getting Started

1. Clone the repository.
2. Copy `.env.local.example` to `.env.local` and fill in your credentials.
3. Run `npm install` and `npm run dev` to start the development server.

---

Feel free to customize this description further based on your project’s unique features!
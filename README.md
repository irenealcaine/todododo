# Todododo

A simple, installable task management app. Create "todododos", organize them by category, and keep them in sync with the cloud when you sign in.

Live demo: [https://todododo-irene.netlify.app/](https://todododo-irene.netlify.app/)

## Features

- **Guest mode** — use the app right away without an account; tasks are stored in the browser's `localStorage`.
- **Firebase authentication** — register and sign in with email and password.
- **Cloud sync** — authenticated users store their tasks in Firestore and see changes in real time.
- **Categories** — six predefined categories (Home, Work, Health, Economy, Studies, Others) with their own color and icon.
- **Task management** — add, edit, delete and mark tasks as completed.
- **Filtering and sorting** — filter by category, order by date or category, and move completed tasks to the bottom.
- **Responsive and dark mode** — works on mobile, tablet and desktop with a dark-first design.
- **Installable PWA** — add it to your home screen.

## Tech stack

- [React](https://react.dev/) 19 + [Vite](https://vitejs.dev/) 6
- [Tailwind CSS](https://tailwindcss.com/) 4
- [Firebase](https://firebase.google.com/) (Authentication + Firestore)
- [react-icons](https://react-icons.github.io/react-icons/) and [lucide-react](https://lucide.dev/)
- pnpm

## Requirements

- Node.js
- pnpm
- A Firebase project (for authentication and Firestore)

## Environment variables

The app reads the Firebase configuration from a `.env` file in the project root. Create it and fill in the values from **Firebase Console → Project settings → Your apps**:

```sh
VITE_API_KEY=
VITE_AUTH_DOMAIN=
VITE_PROJECT_ID=
VITE_STORAGE_BUCKET=
VITE_MESSAGING_SENDER_ID=
VITE_APP_ID=
```

The `.env` file is already listed in `.gitignore`, so it will never be committed.

## Getting started

1. Install the dependencies:

   ```sh
   pnpm install
   ```

2. Create the `.env` file as described above.

3. Start the development server:

   ```sh
   pnpm run dev
   ```

## Scripts

- `pnpm install` — install dependencies
- `pnpm run dev` — start the development server
- `pnpm run build` — build for production
- `pnpm run preview` — preview the production build
- `pnpm run lint` — lint the codebase

## SEO

The page ships with SEO metadata in `index.html`: a descriptive title and meta description, canonical URL, Open Graph and Twitter Card tags, and JSON-LD structured data (`WebApplication`). Crawling is configured via `public/robots.txt` and `public/sitemap.xml`.

As a client-rendered SPA, on-page SEO is limited to these `<head>` metadata tags; static prerendering or SSR would be required to index content beyond the head.

## Project structure

```
src/
├── App.jsx        # main screen and task logic
├── AuthForm.jsx   # sign in / register form
├── firebase.js    # Firebase initialization
├── main.jsx       # React entry point
└── index.css      # global styles
```

---

Built with [Vite](https://vitejs.dev/) and [React](https://react.dev/).

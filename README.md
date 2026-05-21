# Next.js App Router Scaffold

A Next.js application bootstrapped with [create-next-app](https://nextjs.org/docs/app/api-reference/cli/create-next-app), using the **App Router**, TypeScript, and Tailwind CSS.

## Project Structure

```
src/
├── app/            # App Router routes, layouts, and pages
│   ├── layout.tsx  # Root layout
│   ├── page.tsx    # Home page
│   └── globals.css # Global styles (Tailwind imports)
├── components/     # Reusable React components
├── data/           # Static data, constants, mock data
└── styles/         # Additional CSS/styling modules
public/             # Static assets (SVGs, images)
```

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm v9 or later (comes with Node.js)

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the app.

### 3. Available scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Build the app for production |
| `npm run start` | Start the production server (requires build first) |
| `npm run lint` | Run ESLint to check code quality |

## Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) with App Router
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/)
- **Linting**: [ESLint](https://eslint.org/) with `eslint-config-next`

## Development Notes

- All routes live under `src/app/` following the App Router convention.
- Shared components go in `src/components/`.
- Static or mock data files go in `src/data/`.
- Additional CSS modules or global styles go in `src/styles/`.
- The `public/` directory is served as-is at the root URL.

# Agent Chat UI

A [Next.js](https://nextjs.org) application, currently scaffolded with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) and not yet built out beyond the default starter page.

## Tech stack

- [Next.js](https://nextjs.org) 16 (App Router)
- [React](https://react.dev) 19
- TypeScript
- ESLint (`eslint-config-next`)

## Getting started

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the result. The page auto-updates as you edit files under `src/app`.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Build the app for production |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
src/app/          # App Router pages, layout, and global styles
public/           # Static assets
```

## Note for AI agents

See [AGENTS.md](./AGENTS.md) — this project pins a specific Next.js version with behavior that differs from general training data. Read the docs under `node_modules/next/dist/docs/` before making changes.

## Learn more

- [Next.js Documentation](https://nextjs.org/docs)
- [Learn Next.js](https://nextjs.org/learn)
- [Next.js GitHub repository](https://github.com/vercel/next.js)

## Deployment

The easiest way to deploy this app is with the [Vercel Platform](https://vercel.com/new). See the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for other options.

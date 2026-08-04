# Week 7 Tailwind App

A small Express.js app styled with Tailwind CSS.

## Setup

1. Install dependencies

```bash
npm install
```

2. Start the Tailwind watcher (Terminal 1)

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./public/output.css --watch
```

3. Start the Express server (Terminal 2)

```bash
node app.js
```

4. Visit:

```
http://localhost:3000/gallery
```
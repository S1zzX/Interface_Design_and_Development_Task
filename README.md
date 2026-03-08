# my-study

A Vue 3 single-page application built with Vite, featuring three pages: Home, Tasks, and Units.

## Prerequisites

Make sure you have **Node.js** installed. You can download it from [nodejs.org](https://nodejs.org).

## Getting Started

### 1. Install Dependencies

Open a terminal in the project folder and run:

```bash
npm install
```

### 2. Start the Development Server

```bash
npm run dev
```

The app will be available at **http://localhost:5173** (or whichever port Vite picks).

### 3. Open in Browser

Navigate to `http://localhost:5173` in your browser. You should see the **Home** page with navigation links to **Tasks** and **Units**.

---

## Project Structure

```
my-study/
├── src/
│   ├── assets/         # Images (mountain.png, ocean.png)
│   ├── data/           # units.json
│   ├── router/         # Vue Router config
│   ├── views/
│   │   ├── Home.vue    # Name inputs, welcome message, scene picker
│   │   ├── Tasks.vue   # Add/delete posts
│   │   └── Units.vue   # Units list from JSON
│   ├── App.vue         # Root component with navbar
│   └── main.js         # App entry point
├── index.html
├── package.json
└── vite.config.js
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server with hot-reload |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |

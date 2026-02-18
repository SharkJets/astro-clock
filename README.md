# Astro Clock

A minimal Astro.js app displaying a live ticking clock in 24-hour format, styled with Tailwind CSS.

## Features

- **Live updates** — ticks every second
- **24-hour format** — HH:MM:SS
- **CST timezone** — America/Chicago (handles daylight saving automatically)
- **Tailwind CSS** — clean, minimal dark theme
- **Responsive** — scales from mobile to desktop

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321)

## Project Structure

```
src/
├── components/
│   └── Clock.astro    # Live clock component
├── layouts/
│   └── Layout.astro   # Base HTML layout
├── pages/
│   └── index.astro    # Home page
└── styles/
    └── global.css     # Tailwind imports
```

## Built With

- [Astro](https://astro.build/) — static site generator with island architecture
- [Tailwind CSS](https://tailwindcss.com/) — utility-first CSS

## License

MIT

# Test PR workflow

# scott-tang.com

My portfolio site, built with Astro. **[Visit it here](https://www.scott-tang.com)**

![Pixel art version of the home page background](src/content/projects/my-website/cover-pixel.jpg)

## What's here

- **Portfolio:** one MDX file per project, with its images and clips in the same folder
- **Notes:** my C++ and graphics notes, synced from Obsidian with a script
- **Play:** my SDL2 game remakes, running in the browser with Emscripten
- **About:** me, plus the last game I played on Steam and PlayStation

I wrote more about how it works on the [project page](https://www.scott-tang.com/portfolio/my-website).

## Built with

Astro, MDX, TypeScript, and plain CSS, hosted on Vercel. Every page is prebuilt. Only the Steam and PlayStation widgets run on the server.

## Run it locally

```bash
npm install
npm run dev
```

The site opens at `http://localhost:4321`. The game widgets need API keys, and `.env.example` explains where to get them.

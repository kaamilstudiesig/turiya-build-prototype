# Turiya website prototype

Prototype homepage for Turiya, which turns real places into 360° virtual tours for web, Google Maps and VR.
Live preview: https://turiya-build-prototype.vercel.app

Next.js 16, React 19, Tailwind CSS 4, three.js (React Three Fiber), GSAP and Lenis.

## What's on the page

- **Hero:** the headline has live strips of real 360° photos in it, which pan by themselves and can be dragged.
- **How a tour is built:** Plan, Capture, Stitch, Hotspots, Publish. A flat 360° photo wraps into a sphere as the steps play.
- **Footer:** large wordmark with a letter-by-letter reveal.

## Run it

```bash
npm install
npm run dev     # http://localhost:3000
npm run build
npm run lint
```

## Files

| Path | What |
| --- | --- |
| `src/components/Hero.tsx`, `pano.ts` | Headline and its draggable photo strips |
| `src/components/BuildSection.tsx` | The five-step sequence and its text |
| `src/components/PanoStage.tsx` | The 3D scene that bends the flat photo into a sphere |
| `src/data/tour.json` | Tour data: stops, hotspots, categories |
| `public/tour/` | Images made from the tour |
| `scripts/build-assets.mjs` | Rebuilds those images and the JSON from a Pano2VR export |

To rebuild the tour files (needs the original export, which isn't in this repo):

```bash
node scripts/build-assets.mjs <extracted-tour-dir> <nodes.json>
```

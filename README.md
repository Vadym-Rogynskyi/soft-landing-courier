# Soft Landing Courier

Fly a wobbly delivery pod down to rooftop pads. Gravity is patient, fuel is not, and the soup must stay level.

**Live site:** https://vadym-rogynskyi.github.io/soft-landing-courier/

![Screenshot of Soft Landing Courier](cover.jpg)

## What it does

- Physics flight with thrust, spin, wind and fuel
- Endless rooftop routes that get narrower
- Cargo meter that punishes hard turns
- Touch, keyboard and one-handed controls
- Ratings for speed, softness and soup

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.

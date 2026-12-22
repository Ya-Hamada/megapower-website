# Megapower Energy Solutions website

Static site for megapower.so: one page (`index.html`) plus images in `img/`.

- `img/ai/` product scenes rendered with ChatGPT
- `img/u/` scene photos from Unsplash (credited in the footer)
- `img/pj/` Megapower project and showroom photos
- `img/p/` product cut-outs

Scroll animation uses GSAP + ScrollTrigger (cdnjs) and Lenis (jsdelivr).

Deploying: push to `main`, then in the hosting panel pull the repository and copy `index.html` and `img/` into `public_html` (see `.cpanel.yml`).

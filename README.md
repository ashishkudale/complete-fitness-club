# Complete Fitness Club, Ambernath East: demo website

A demo website made by Ashish Kudale (ashishkudale.com) to show Complete Fitness Club what their own site could look like. It is **not** the gym's official website.

- One self-contained page: `index.html`. No build step.
- Scroll moment: "Your first 12 weeks" draws itself as a rising line with week and session counters.
- Every form and plan button sends a WhatsApp message to the gym. In demo mode (`demo: true` in the `SITE` block at the top of `index.html`) it shows a preview instead.
- Search engines are kept out while it is a demo (`robots.txt` and the `noindex` meta tag).

## Facts used (public sources, Dec 2026)
Google Maps listing (address, phone, hours, 4.3★ / 179 reviews, description), JustDial (steam bath, lockers), Instagram @complete_fitness_club (motto), Facebook (Vijaya Towers, Shop 1–8).

## Before it goes live for the gym
1. Confirm plan fees with the owner and fill `price` in `SITE.plans`.
2. Add the gym's own photos (with permission).
3. Set `demo: false`, remove the `noindex` meta tag and `robots.txt`, remove the demo banner.
4. Point their domain at it and update the `og:image` URL to the new domain.

## Publish on GitHub Pages
```
git init && git add . && git commit -m "Complete Fitness Club demo site"
git branch -M main
git remote add origin https://github.com/ashishkudale/complete-fitness-club.git
git push -u origin main
```
Then on GitHub: Settings → Pages → Deploy from branch → `main` / root. The demo link is `https://ashishkudale.github.io/complete-fitness-club/`.

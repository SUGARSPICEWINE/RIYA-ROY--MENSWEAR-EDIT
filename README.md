# Riya Roy — Menswear Designer Portfolio

A responsive editorial portfolio for GitHub Pages, built with HTML, CSS and vanilla JavaScript.

## Included
- Warm ivory editorial design with serif/sans typography, asymmetrical image grids, subtle motion and responsive navigation.
- Campaign-led hero, selected work, campaign stories, product-development process, designer profile, career timeline, award, education and software/toolkit.
- Project galleries sourced from the supplied decks: Summer 27, Fame Forever AW24, Mast & Harbour Stylecast AW23, AW22, Summer T-shirt Developments, FORCA AI vs Real and AW22 Christmas T-shirt Linesheet.
- Twelve curated campaign visuals from the supplied campaign shoot archive.
- Four interactive browser games: Pixel Art, Mini Puzzle, Logo Quiz and Draw As You Like.
- Visitor Wall with five-star ratings and comments, plus a community art gallery interface.
- Supabase setup SQL for moderated public feedback and art submissions.

## Preview locally
Open `index.html` in a browser, or run a local static server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a repository named `riya-roy-portfolio` under `SUGARSPICEWINE`.
2. Upload the *contents* of this folder (not the enclosing folder) to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. When deployment completes, the expected address is `https://sugarspicewine.github.io/riya-roy-portfolio/`.

## Activate the Visitor Wall and public art gallery
GitHub Pages is static hosting and cannot store submissions by itself. The included `config.js` is intentionally blank until a Supabase project is connected.

1. Create a Supabase project.
2. Run `SUPABASE_SETUP.sql` in its SQL Editor.
3. Add the Supabase project URL and anon/public key to `config.js`.
4. Keep the service-role key private; never put it in this repository.
5. Review submissions and approve them before they appear publicly.
6. Before promoting public submissions, add CAPTCHA and server-side rate limiting.

Until Supabase is configured, the games work and artwork can be downloaded, but public visitor comments, ratings and community art submissions are not shared across visitors. Feedback is only stored locally as a preview on the visitor's device.

## Before making the repository public
The project galleries include rasterised pages from professional work decks supplied for this portfolio. Please review the pages and confirm you have permission to publish each item. Remove employer-confidential, unreleased, pricing, vendor, internal or otherwise restricted material before making the repository public. The CV's phone number and home address are intentionally not included.

## Notes
- The Logo Quiz uses text-based wordmark clues rather than copied logo artwork.
- No woven-shirt design category is presented; the portfolio focuses on knitwear, polos, T-shirts, vests, sweatshirts, lounge/sleepwear, graphics and product development.
- LinkedIn: https://www.linkedin.com/in/riya-roy-bab430175/

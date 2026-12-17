# dilgrover.github.io

Dhiren Grover's link-in-bio site. Live at https://dilgrover.github.io (GitHub Pages, `main` branch, repo root). This URL is the link in his Instagram bio, so it must never change or break.

## Rules
- **Keep docs in sync.** Every change to the site must also update this file (Layout and Pending sections) in the same commit, and the owner's project memory note about the link hub, so the next chat starts from what is actually live.
- Plain static HTML/CSS. No build step, no frameworks, no Jekyll (`.nojekyll` is present).
- No Claude or claude.ai branding or links anywhere. Content made as a Claude artifact gets copied in as plain HTML, never embedded or linked.
- Keep the visual identity: background `#0a0710`, panel `#120c1b`, Avan pink `#ff3d9a` / `#ff8cc6`, fonts Inter Tight (display/body) and JetBrains Mono (labels), loaded from Google Fonts.
- Phone first: about 400px wide must work with no horizontal scroll.
- Affiliate links: if any are added, change the desk page footer ("No affiliate links") to a clear disclosure.

## Layout
- `index.html`: home page. Sections, top to bottom: header, **RESOURCES · FREE** (resource cards, newest first), FOLLOW · MAIN, TRAVEL, GAMING, MY PODCAST · SOCIAL UNTOLD, COMING SOON.
- `recap/index.html` (17 Dec 2026): "Make your year-on-a-map reel" guide for the 2026 travel recap reel (what you need, 6 steps, folder layout, NASA Blue Marble download, the **master prompt** at `#prompt` with copy buttons, four follow-up prompts, music and posting settings, tips, our 2026 route). The page the "RECAP" comment keyword sends people to (Influish DM). Newest resource card on the home page (NEW chip). Tool-neutral wording ("an AI assistant"), no Claude branding. Images: `assets/recap-og.jpg` (card banner and link preview, four frames from the reel) and `assets/recap-hero.jpg` (the Paris card frame).
- Spillglow card (second in RESOURCES, NEW chip moved to the recap card on 17 Dec; added 2 Dec 2026): D's TV light sync app by TechBee. No page on this site; it links out to https://dilgrover.github.io/spillglow-tv/ (its own repo dilgrover/spillglow-tv) and its install page, and shows the Downloader code 6523107 (aftv.news, points at the latest spillglow.apk). No banner image. Philips Hue is named in text only, never logos.
- `avan-tv/index.html`: "Build your own TV home screen" guide, part 2 of 5 (what the Avan TV launcher does, a screens gallery, who's home and the greeting, guest mode, Philips Hue / Sync Box / music sync, what you need, costs, how it fits, 10 build steps, safety rules, the **master prompt** (`#master`: interviews the reader first, works with or without an assistant) and four step prompts, the series). The page the "JARVIS" comment keyword on the TV reel (part 2) sends people to (keyword changed from TV by D, 13 Nov). Newest resource card on the home page (12 Nov 2026), followed by a "master prompt" card linking to `avan-tv/#master`; part 1 links to both. No prayer screen or prayer times on this page (D, 12 Nov; the Prayer button on the bar in screenshots is fine). Images are sample-data screenshots from the app, edited so no real car details show (`assets/tv-*.jpg`, `tv-og.jpg` card banner and link preview): never frames with real data.
- `avan-car/index.html`: "Jarvis in my car" guide, part 4 of 5 (Avan in Android Auto: what it does, the screens (incl. the driver's display, `assets/car-cluster.jpg`: a photo from D's car with the song, album art and mileage replaced), start here (links to parts 1–3 in build order), what you need, costs, how it fits, 11 steps (command centre and driver's display added 7 Dec), 7 tricks, safety rules, the **master prompt** at `#master`, the series). The page the "DRIVE" (car reel v1) and "AUTO" (Hinglish car reel, Dec 2026) comment keywords send people to. Newest resource card on the home page (27 Nov 2026). Images (`assets/car-*.jpg`, `car-og.jpg` card banner and link preview) are the app's real Android Auto screens recorded with sample data (showcase build); the car interior is a generic AI image, not D's car; the Nearly home card was recreated for the reel.
- `avan-home/index.html`: "One AI for your whole home" guide, part 3 of 5 (Avan + Home Assistant: what it does, screens, what you need, costs, how it fits, the integrations people don't think of, 10 steps, safety rules, the **master prompt** at `#master`, the series). The page the "BRAIN" comment keyword on the Home Assistant reel sends people to. Newest resource card on the home page (20 Nov 2026). Images (`assets/home-*.jpg`) are from D's setup with private things hidden or replaced with made-up ones (TV calendar rows, car name); never the car's plate, lock state, health readings or prayer times.
- `tv/index.html`: redirect to `avan-tv/` (the guide's first address, live for an hour on 12 Nov). Keep it.
- `doomsday/index.html`: "Doomsday for TV" guide (what the app does, install on Google TV and Fire TV with Downloader, the four picture codes from the reel with copy buttons, tips, questions). The page the "DOOM" comment keyword sends people to. Resource card on the home page (10 Nov 2026). Images are frames from D's TV recordings (`assets/doomsday-*.jpg`).
- `doom.apk` (site root, not `downloads/`, so it's short to type on a TV remote): a copy of the doomsday-tv release's **standard** APK (v1.4.0, 6 Dec 2026: no accessibility service, so Play Protect doesn't block it in India and similar countries). `doom-full.apk` beside it is the **full** APK (keeps the Home watcher for Google TV's Home button; blocked when sideloaded in some countries). When dilgrover/doomsday-tv makes a new release, replace both.
- `avan/index.html`: "Build your own Jarvis" guide, part 1 of 5 (what Avan does, what you need, real monthly costs, how it fits, 9 build steps, safety rules, a copyable starter prompt, the series). The page the "BUILD" comment keyword on the Avan reel sends people to. Resource card on the home page (7 Nov 2026).
- `switzerland/index.html`: "Our Swiss Shortlist" travel guide (12 spots by region, DDLJ filming trail, driving tips, suggested order). This is the page the "SWISS" comment keyword sends people to.
- `desk/index.html`: desk setup gear list (12 products).
- `downloads/`: files people can download (PDFs, images, route lists).
- `assets/`: images (`desk-banner.jpg`, `swiss-banner.jpg` (card banner and the Swiss page's link preview), `swiss-matterhorn.jpg` (Swiss page hero), `avan-orb.jpg` also used as favicon, `avan-banner.jpg` (Avan guide hero) and `avan-og.jpg` (its card banner and link preview), `og.jpg` link preview, `doomsday-*.jpg` (Doomsday guide: hero, shots, the four picture-slot thumbnails, `doomsday-og.jpg` card banner and link preview)).

## Adding a new resource (page or download)
1. Create a folder named after it, e.g. `swiss-route/index.html`. Copy `desk/index.html` as the template (keep the `← All links` back link, the head meta and the styles).
2. Put any downloadable file in `downloads/` with a descriptive lowercase name, e.g. `dilgrover-swiss-road-trip.pdf`.
3. In `index.html`, add an `<article class="res">` card at the **top** of the RESOURCES section, copying the existing desk card. Move the `NEW` chip to the new card and remove it from the older one. Use `Open …` for the page and `Download PDF ↓` (with the `download` attribute) for files. A card without a banner image is fine: just drop the `.rimg` link.
4. Check at phone width, then commit and push to `main`. The site updates in about 1–2 minutes.

## Adding or changing a social link
Copy an existing `<a class="btn">` in the relevant section of `index.html`, keeping the "Name / @handle · short description" pattern.

## Pending
- Recap guide: if D posts a follow-up (e.g. a template folder download), add it to `recap/`.
- Spillglow card: if the Downloader code or the site address changes, update the card. Add a banner image (assets/spillglow-og.jpg) when D has a promo picture.
- Doomsday guide: keep `doom.apk` (standard) and `doom-full.apk` (full) in step with doomsday-tv releases. The guide has a Play Protect question (6 Dec) and the home-screen tip explains standard vs full. The picture codes are D's tinyurl links (dooms-hall, dooms-mask, dooms-tapestry, dooms-throne); if he changes them, update the page.
- Avan guide: part 5 (the AI office) as its reel comes out (the car became part 4 on 27 Nov, live at `avan-car/`); add it as a new page like `avan-home/` and link it from the series lists. Part 3 (Home Assistant) is live at `avan-home/` (20 Nov). Parts 1 and 2 link to it in their series lists. Part 2 (the TV) is live at `avan-tv/` (series order changed by D on 13 Nov: the TV is part 2, Home Assistant part 3).
- TV guide: when Orbit Launcher (the open-source version) is released, add its GitHub link and APK to the TV guide.
- Swiss guide: add the mountain pass road and the sunset lake from the Switzerland reel once the owner names them.
- Confirm whether @travelseri is Instagram (currently linked as Instagram).
- When the `avan` repo goes public, replace the COMING SOON card with a real "Avan on GitHub" link.
- Analytics: none yet (owner deferred it). Preferred option when wanted: GoatCounter (cookieless, code `dilgrover`), owner signs up, then add the script plus click events on buttons and downloads.

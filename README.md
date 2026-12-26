# Portfolio Demo 08 — Scrapbook Corkboard

Serial **08** of 10 portfolio demos. This is a **complete redesign**: it replaces the previous same-template “Paper Diorama” version of serial 08 with a concept built only for this serial. Concept names do not matter — what matters is that every serial is unique, with genuine animated 3D depth and a phone-perfect layout.

## NEW concept
- **Demo person:** Sadia Afrin — illustrator & storyteller, Rajshahi, Bangladesh *(fictional demo details, labelled DEMO on the page)*
- **Platform / vibe:** a handmade scrapbook corkboard — kraft/cork textured board in a wooden frame (pure CSS gradients), taped polaroid cards slightly rotated with CSS tape strips, red pin dots, starburst sticker badges, handwritten-style notes (cursive font fallback), and an order card styled as lined notebook paper with a red margin and punched holes.
- **Genuine 3D depth animation:** a layered **paper-diorama scene on canvas** — six cut-paper layers (sky → sun/clouds/birds → far hills → house/trees → near hill + path → flower foreground) each move at a different depth factor with **mouse/pointer + scroll parallax** (smoothed with lerp), with soft drop shadows cast between layers so the depth reads like real stacked paper. The sun rays rotate, birds flap and flowers sway. DPR is capped at 2, small screens draw fewer flowers/birds/speckles, and `prefers-reduced-motion` renders one static frame.

## Modules / sections
- Pinned hero note: name, intro, sticker badges, demo stats, WhatsApp CTA — beside a big taped polaroid holding the animated diorama (fills its frame on desktop and phone)
- `Pinned polaroids` gallery: 6 demo pieces as taped polaroids with handwritten captions (inline SVG art, no external images)
- Gallery filters: All / Children’s books / Editorial / Brand & gifts, with a live result count
- Lightbox: tap a polaroid for a larger preview, story text and a WhatsApp CTA
- `Pinned service notes`: 3 sticky-note cards with demo taka prices
- `How a drawing happens`: 4 dashed process tickets
- FAQ pinned notes (accordion)
- Notebook-paper order/contact card with a demo form (validates and summarises locally, sends nothing) + WhatsApp CTA
- Sticky mobile CTA bar: Gallery / WhatsApp / Order

## Interaction
- Diorama layers drift at different depths with pointer movement over the polaroid and with page scroll; motion eases back when the pointer leaves.
- Polaroids straighten and lift on hover/focus; rotation is reduced to ±0.6° on phone and removed under reduced-motion.
- Filter buttons toggle `aria-pressed` and hide/show polaroids; the lightbox is a native `<dialog>` (Esc and backdrop click close it).

## Phone rules built in
- Viewport meta, 16px+ body text, readable dark-brown-on-cream contrast despite the handmade styling.
- No horizontal overflow/clipping at 360–390px: single-column polaroids/notes/tickets, cork frame and padding shrink on small screens.
- 48px+ tap targets: filter pills, buttons, FAQ summaries, lightbox close (52px), sticky CTA bar (54px).
- Sticky bottom CTA bar on phone with safe-area padding; content padded so nothing hides behind it.
- `prefers-reduced-motion`: static diorama frame, no rotation, no smooth scrolling.
- No external assets, fonts or images — CSS/SVG/canvas only.

## Signature wow moment (masterpiece pass)
**Pendulum polaroids + tape-peel lightbox.** Each polaroid hangs from its pin/tape point with damped spring physics: hover, keyboard focus or tap gives it a swing, drag-and-release throws it (a real >16px drag suppresses the lightbox, a clean tap still opens it). Opening the lightbox **peels the tape strip off** with a skew-and-lift animation while the paper pops in. Physics rAF runs only while something swings, gallery on-screen and tab visible; reduced-motion removes swing, peel and pop entirely.

## Replace-demo checklist (make it real)
1. Replace Sadia Afrin, role, city, stats, gallery pieces, prices and FAQ answers with real, permitted details; remove every DEMO label only then.
2. Replace the WhatsApp placeholder `8801000000000` with the client's real `wa.me` link and prefilled message.
3. Swap the inline SVG polaroid art for real artwork files (compressed, with alt text) and keep captions honest.
4. Wire the notebook order form to a real backend or remove it; never collect data silently.
5. Set domain, SEO title/description, OG share image, analytics and Search Console.
6. QA: 360/390px phone + desktop, every filter, lightbox open/close, form validation, diorama parallax on scroll, slow 4G, keyboard focus, share preview in WhatsApp/Facebook.

## Run / check
Open `index.html` in any browser. Check phone width first (stacked polaroids, sticky CTA), then desktop (move the mouse over the diorama polaroid and scroll to feel the layer depth).

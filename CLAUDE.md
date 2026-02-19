# NextUp Landing Page

## Design Rules

- Do not add features, sections, or content not present in the reference image
- Match the reference exactly — do not "improve" the design
- The reference image is a landing page for "PlaceInQ" — recreate it as "NextUp" with the same layout, structure, and visual style but with NextUp branding and copy
- The only structural change: replace the Pricing section with a Waitlist/Early Access signup section (email input + CTA) styled to match the same visual weight and card layout as the original pricing section
- If the user provides CSS classes or style tokens, use them verbatim
- Keep code clean but don't over-abstract — inline Tailwind classes are fine
- When comparing screenshots, be specific about what's wrong (e.g., "heading is 32px but reference shows ~24px", "gap between cards is 16px but should be 24px")


## Technical Defaults

- Use Tailwind CSS via CDN (`<script src="https://cdn.tailwindcss.com"></script>`)
- Use Google Fonts DM Sans (`<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">`)
- Use Lucide icons via CDN (`<script src="https://unpkg.com/lucide@latest"></script>`) or inline SVGs
- No external images — build all visuals (dashboard mockup, phone mockup, etc.) with HTML/CSS
- Mobile-first responsive design
- Single `index.html` file unless the user requests otherwise
- Smooth scroll behavior for anchor links

## Workflow

**CRITICAL FIRST STEP — Do this before anything else:**
Reference images may exceed the 5MB base64 API limit. ALWAYS resize and compress them first:
```bash
convert reference-landing.webp -resize 1200x -quality 70 reference-landing-small.jpg
convert reference-dashboard.webp -resize 1200x -quality 70 reference-dashboard-small.jpg
```
Use the compressed versions (`*-small.jpg`) for ALL visual comparisons throughout the workflow. Also compress any screenshots you take to stay under 4MB.

When the user provides a reference image (screenshot) and optionally some CSS classes or style notes:

1. **Prepare references** — Resize and compress all reference images as described above.
2. **Generate** a single `index.html` file using Tailwind CSS (via CDN). Include all content inline — no external files unless requested.
3. **Screenshot** the rendered page using Puppeteer (`npx puppeteer screenshot index.html --fullpage` or equivalent). If the page has distinct sections, capture those individually too.
4. **Compare** your screenshot against the reference image. Check for mismatches in:
   - Spacing and padding (measure in px)
   - Font sizes, weights, and line heights
   - Colors (exact hex values)
   - Alignment and positioning
   - Border radii, shadows, and effects
   - Responsive behavior
   - Image/icon sizing and placement
   - Section ordering and overall page structure
5. **Fix** every mismatch found. Edit the HTML/Tailwind code.
6. **Re-screenshot** and compare again.
7. **Repeat** steps 4–6 until the result is within ~2–3px of the reference everywhere.

Do NOT stop after one pass. Always do at least 2 comparison rounds. Only stop when the user says so or when no visible differences remain.

### Reference images

- Landing page reference: `reference-landing.jpg` (PlaceInQ landing page — replicate this layout as NextUp)

**IMPORTANT:** This must be pre-resized to under 4MB before use. If you only have the original `.webp` file, resize it first:
```bash
magick reference-landing.webp -resize 1200x -quality 70 reference-landing.jpg
```

## Product Context

### What is NextUp?
A SaaS web app that replaces physical buzzers/pagers for food trucks, restaurants, and any business with a wait queue. Customers scan a QR code, join a virtual queue, and get an SMS when ready. No app download needed.

### Landing page goal
Collect waitlist signups for validation. The product is not built yet. All CTAs should say "Join the Waitlist".

### Section-by-section copy (maps to the reference layout)

**Nav**
- Logo: "NextUp" with a ⚡ icon mark
- Links: Home, Features, FAQ, Contact Us
- CTA: "Join Waitlist" button

**Hero**
- Headline: "Ditch the Buzzers. Upgrade Your Queue."
- Subheadline: "Replace physical pagers with a smart virtual queue. Customers scan, wait anywhere, and get an SMS when they're next up — no app needed."
- CTA: "Join the Waitlist →"

**Why Choose NextUp (3 cards)**
- Simple: Just scan and go, Get text updates, No app to download, Works for any business
- Smart: Businesses save money, Customers save time, Everyone stays informed, No more guessing wait times
- Reliable: Built by experienced engineers, Constantly improving, Dedicated customer support, Proven for all business sizes

**Features (alternating layout)**
1. "Watch Your Queue in Real-Time" — Manage your waitlist from a live dashboard. Instantly add or remove customers, see wait times, and track queue status at a glance.
2. "Customize Your Waitlist" — Set up your queue page with your logo, business name, and brand colors. Make it yours.
3. "Notify Customers Instantly via SMS" — When an order is ready, send a text with one click. No more yelling names or lost buzzers.

**Waitlist section (REPLACES pricing in reference)**
- Headline: "Be the First to Try NextUp"
- Subtitle: "We're building something special. Join the waitlist for early access, exclusive updates, and founding member pricing."
- Center card: Email input + business name input + "Join the Waitlist →" button + "🔥 147 businesses already on the waitlist"
- Left card: "What You Get" — Free early access, Priority onboarding, Founding member pricing
- Right card: "Coming Soon" — SMS notifications, QR code queue join, Real-time dashboard, Analytics

**CTA Banner**
- "Ready to ditch the buzzers?"
- "Let NextUp handle your queue while you focus on what matters — your customers."

**FAQ**
1. What is NextUp?
2. How do customers join the queue?
3. How will I notify customers?
4. Do I need any special hardware?
5. How secure is customer data?
6. Is there a free plan?

**Footer**
- NextUp logo, tagline, contact info (hello@nextup.io)
- Company links, Legal links, Social icons
- © 2025 NextUp. All Rights Reserved.

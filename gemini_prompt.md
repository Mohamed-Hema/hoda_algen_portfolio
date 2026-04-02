Build a complete, fully functional ONE-FILE developer portfolio for "Hoda El-Gen"
(Full Stack Developer) using a single HTML file with embedded CSS and JavaScript.
Use Tailwind CSS via CDN. The result must be production-ready, pixel-perfect,
and fully interactive with no placeholders.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TECH STACK & SETUP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- Tailwind CSS CDN: https://cdn.tailwindcss.com?plugins=forms,container-queries
- Fonts via Google Fonts:
  Satoshi (display/headings): https://api.fontshare.com/v2/css?f[]=satoshi@400,500,700,800&display=swap
  Inter (body): https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap
  JetBrains Mono (footer/mono): https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap
- Material Symbols Outlined icons: https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap
- Tech icons: Devicons CDN pattern → https://cdn.jsdelivr.net/gh/devicons/devicon/icons/{name}/{name}-original.svg
  Use these exact paths:
  react/react-original.svg
  nextjs/nextjs-original.svg
  typescript/typescript-original.svg
  javascript/javascript-original.svg
  nodejs/nodejs-original.svg
  express/express-original.svg
  mongodb/mongodb-original.svg
  postgresql/postgresql-original.svg
  docker/docker-original.svg
  git/git-original.svg
  python/python-original.svg
  redis/redis-original.svg
  tailwindcss/tailwindcss-original.svg
  prisma/prisma-original.svg
  figma/figma-original.svg
- NO external image URLs for photos — use a generated SVG avatar placeholder instead

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TAILWIND CONFIG (embed in <script> before </head>)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
tailwind.config = {
theme: {
extend: {
colors: {
primary: "#006b5c",
"primary-container": "#00bfa6",
"primary-light": "#e8f8f5",
surface: "#f9f9f9",
"surface-low": "#f3f3f4",
"surface-container": "#eeeeee",
"on-surface": "#1a1c1c",
"on-surface-variant": "#3c4a46",
"outline-variant": "#bbcac5",
},
fontFamily: {
satoshi: ["Satoshi", "Manrope", "sans-serif"],
body: ["Inter", "sans-serif"],
mono: ["JetBrains Mono", "monospace"],
},
},
},
}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GLOBAL CSS (in <style> tag inside <head>)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Write the following styles:

body { font-family: 'Inter', sans-serif; background: #fff; color: #1a1c1c; }

.gradient-primary { background: linear-gradient(135deg, #006b5c 0%, #00bfa6 100%); }

.ghost-shadow { box-shadow: 0 8px 40px rgba(0, 191, 166, 0.08); }

.section-padding { padding-top: clamp(64px, 8vw, 120px); padding-bottom: clamp(64px, 8vw, 120px); }

.editorial-label {
color: #00bfa6; font-size: 0.75rem; font-weight: 700;
letter-spacing: 0.1em; display: flex; align-items: center; gap: 0.5rem;
text-transform: uppercase;
}

/_ Pulsing green dot _/
.dot-pulse {
width: 8px; height: 8px; background: #10b981; border-radius: 50%;
animation: pulse-dot 2s infinite;
}
@keyframes pulse-dot {
0% { box-shadow: 0 0 0 0 rgba(16,185,129,0.4); }
70% { box-shadow: 0 0 0 10px rgba(16,185,129,0); }
100% { box-shadow: 0 0 0 0 rgba(16,185,129,0); }
}

/_ Tech icons: grayscale by default, color on hover _/
.dev-icon { width: 22px; height: 22px; filter: grayscale(1) opacity(0.6); transition: filter 0.3s; }
.dev-icon:hover, .skill-row:hover .dev-icon { filter: grayscale(0) opacity(1); }

/_ Scroll reveal animation _/
.reveal { opacity: 0; transform: translateY(28px); transition: opacity 0.6s ease, transform 0.6s ease; }
.reveal.visible { opacity: 1; transform: translateY(0); }

/_ Typewriter cursor _/
.cursor-blink { animation: blink 1s step-end infinite; }
@keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }

/_ Teal tag pill _/
.tag-pill {
background: #e8f8f5; color: #007a69; border-radius: 9999px;
font-size: 11px; font-weight: 700; padding: 3px 10px;
}

/_ Timeline left line _/
.timeline-line {
position: relative; padding-left: 2rem;
}
.timeline-line::before {
content: ''; position: absolute; left: 0; top: 8px; bottom: 0;
width: 2px; background: #eeeeee;
}
.timeline-dot {
position: absolute; left: -6px; top: 6px;
width: 14px; height: 14px; border-radius: 50%;
background: #006b5c; border: 3px solid #fff;
}

/_ Project card hover _/
.project-card {
transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.project-card:hover {
transform: translateY(-5px);
box-shadow: 0 16px 48px rgba(0,191,166,0.14);
}

/_ Nav active link _/
.nav-link { color: #64748b; font-size: 0.875rem; font-weight: 500; transition: color 0.2s; }
.nav-link:hover, .nav-link.active { color: #00bfa6; }
.nav-link.active { font-weight: 700; border-bottom: 2px solid #00bfa6; padding-bottom: 2px; }

/_ Input focus ring _/
input:focus, textarea:focus {
outline: none; border-color: #00bfa6;
box-shadow: 0 0 0 3px rgba(0,191,166,0.15);
}

/_ Smooth scroll _/
html { scroll-behavior: smooth; }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PAGE SECTIONS (build in this exact order)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

─── [1] STICKY NAVBAR ───────────────────

- Fixed top, full width, z-50
- Background: white/80 with backdrop-blur-md and a bottom 1px border (#f0f0f0)
- Left: "Hoda El-Gen" in font-satoshi font-bold text-xl text-on-surface
- Center (hidden on mobile): nav links — About, Projects, Experience, Skills, Contact
  Each uses class="nav-link font-satoshi" with JS scroll-spy to add .active
- Right: solid teal "Hire Me" button with gradient-primary class, rounded-lg, px-5 py-2
- Mobile: hamburger icon (Material Symbols "menu") toggling a dropdown menu
  The dropdown appears below the nav with white bg, shadow, and stacked nav links

─── [2] HERO SECTION ───────────────────

- Full viewport height, white background, items-center, overflow-hidden
- Decorative: one large radial teal gradient div (opacity-10, blur-[120px]) at top-right corner
- Two-column grid on md+, single column on mobile
- LEFT COLUMN:
  Row 1: editorial-label "—— WELCOME" + available badge (green dot + "Available for new projects" in tiny caps inside a #e8f8f5 rounded-full pill)
  Row 2: h1 — "Hi, I'm " + span class text-primary "Hoda El-Gen" (font-satoshi text-6xl md:text-7xl font-extrabold tracking-tighter)
  Row 3: paragraph — "I build things for " + animated rotator span in text-primary font-bold
  The rotator cycles: ["the Web", "React.js", "Node.js", "TypeScript", "Next.js"]
  Implement with JS setInterval every 2200ms: fade out old word, swap text, fade in new word
  using CSS opacity transition 300ms ease
  Row 4: muted description text (text-slate-500 text-lg max-w-md leading-relaxed):
  "Full Stack Developer specializing in building clean, scalable web applications.
  I turn messy requirements into elegant, maintainable systems."
  Row 5: two buttons side by side:
  [Download CV] — gradient-primary text-white font-satoshi font-bold px-8 py-4 rounded-lg ghost-shadow
  [Contact Me] — border-2 border-primary-container text-primary font-satoshi font-bold px-8 py-4 rounded-lg

- RIGHT COLUMN (hidden on mobile):
  A white card with border border-surface-container ghost-shadow rounded-2xl p-8
  Inside:
  — Avatar: SVG circle (80px) with initials "H" in teal center, teal border
  — Name: "Hoda El-Gen" font-satoshi font-bold text-lg
  — Role: "Full Stack Developer" text-sm text-slate-500
  — Divider line
  — Section label "Core Stack" in tiny caps text-slate-400
  — 2x2 grid of mini stack cards (border rounded-xl p-3 flex items-center gap-2):
  [React icon] Frontend
  [Node.js icon] Backend
  [TypeScript icon] TypeScript
  [Docker icon] DevOps
  Icons from Devicons CDN. Each card: bg-surface-low border-surface-container

─── [3] STATS STRIP ───────────────────

- bg-surface-low, border-y border-surface-container, py-12
- 3-column grid, max-w-[1100px] centered, px-8
- JS COUNTER ANIMATION: on page load, animate each number from 0 to target using requestAnimationFrame over 1800ms with easeOutCubic easing
  Targets: 3 (Years Experience), 8 (Projects Completed), 12 (Technologies)
  Display as "3+", "8+", "12+"
- Large bold numbers: font-satoshi font-extrabold text-4xl text-on-surface
- Small label: text-xs uppercase tracking-widest text-slate-500 font-bold
- Add dividers between columns (1px border-r border-surface-container except last)

─── [4] ABOUT SECTION (id="about") ────

- bg-white section-padding
- Editorial label "—— ABOUT ME"
- Two-column grid: left text, right 2x2 feature cards
- LEFT:
  h2 "Crafting software with precision & purpose." (font-satoshi text-4xl font-extrabold tracking-tight)
  Two paragraphs of text-slate-600 text-lg leading-relaxed:
  Para 1: "I'm a developer who obsesses over the details most people ignore. From clean
  architecture that scales gracefully to commit messages that tell a story — I
  believe code should be as readable as the problem it solves."
  Para 2: "Based in Cairo, I bridge complex requirements and elegant solutions. Fluent in
  Arabic and English, I collaborate effectively across global teams. My goal: build
  products that hold up under real usage and bring genuine value to users."
- RIGHT: 2x2 grid of feature cards (bg-surface border border-surface-container rounded-2xl p-6 hover:bg-white hover:shadow-md transition-all):
  Each card: Material Symbol icon (text-primary text-3xl mb-3) + h4 font-satoshi font-bold + p text-sm text-slate-500
  1. icon "speed" → "Performance First" → "Optimized for speed and scale from the start."
  2. icon "code" → "Clean Code" → "Readable, tested, and built to be maintained."
  3. icon "layers" → "Full Stack" → "From DB schema design to pixel-perfect UI."
  4. icon "groups" → "Team Player" → "Async-friendly, clear communicator, low ego."

─── [5] PROJECTS SECTION (id="projects") ──

- bg-surface-low section-padding
- Editorial label "—— PROJECTS" + h2 "Selected Full Stack Work" + subtitle text-slate-500

FEATURED PROJECT CARD (full width, flex row on md):

- bg-white rounded-2xl border border-surface-container ghost-shadow overflow-hidden
- Left 60%: a tall rectangle div with gradient-primary opacity-20 background
  containing a mock browser UI drawn in pure HTML/CSS:
  Dark bar at top (bg-slate-800 rounded-t-xl) with three colored dots (red #ff5f57, yellow #ffbd2e, green #28ca41) + fake URL bar (bg-slate-700 rounded text-slate-400 text-xs px-3 py-1 "taskflow.app")
  Below: white content area simulating a Kanban board with:
  3 columns ("To Do", "In Progress", "Done") each as a bg-slate-50 rounded-lg p-3
  Each column has 2-3 small card blocks (bg-white rounded shadow-sm p-2 text-xs text-slate-700) with fake task names:
  To Do: "Design login UI", "Set up CI/CD"
  In Progress: "Build API endpoints", "Write unit tests"  
   Done: "Database schema", "Auth flow"
  Use colored left-border accents on done cards (border-l-2 border-green-400)
- Right 40%: p-10 flex flex-col justify-center gap-4
  Tag pills row: [Next.js 14] [PostgreSQL] [Socket.io] [Prisma] [Tailwind]
  h3 "TaskFlow — Project Management" font-satoshi font-extrabold text-2xl
  p "A real-time Kanban board with drag-and-drop tasks, team workspaces, automated deadline tracking, and role-based access control. Built for remote teams who need clarity without chaos."
  Two buttons: [gradient-primary "Live Demo →"] [border-primary-container ghost "GitHub"]

3-COLUMN GRID (below featured):
Each card: project-card bg-white rounded-xl border-t-4 border-primary-container ghost-shadow p-8
Add .reveal class for scroll animation

Card 1 — CryptoTrackr:
Mock chart preview: draw a simple SVG sparkline (path) in teal showing upward trend
h4 "CryptoTrackr — Portfolio Tracker"
p "Live crypto dashboard with real-time price tracking, portfolio P&L, and custom price alerts. Multi-currency support and exportable reports."
Tags: [React] [Node.js] [Chart.js] [MongoDB] [REST APIs]
"View Project →" teal text link

Card 2 — DevBlog CMS:
Mock preview: small code snippet block (bg-slate-900 text-green-400 font-mono text-xs p-3 rounded-lg) showing:
const post = await db.posts.findMany({
where: { published: true },
orderBy: { createdAt: 'desc' }
})
h4 "DevBlog CMS — Headless Platform"
p "Custom headless CMS for developer blogs with MDX support, syntax-highlighted code blocks, tag filtering, and a full draft/publish workflow."
Tags: [Next.js] [TypeScript] [Prisma] [PostgreSQL] [MDX]
"View Project →" teal text link

Card 3 — ShopMate:
Mock preview: simple product grid with 4 colored squares (bg-slate-100 rounded aspect-square) with price labels below, simulating a product listing
h4 "ShopMate — E-Commerce Engine"
p "High-performance store with product catalog, cart state, Stripe payments, order tracking, and a real-time admin dashboard with inventory controls."
Tags: [React] [Express.js] [MongoDB] [Stripe API] [JWT Auth]
"View Project →" teal text link

─── [6] EXPERIENCE & EDUCATION (id="experience") ──

- bg-white section-padding
- Two-column grid: left Experience, right Education
- Each side uses .timeline-line class with .reveal on each entry

EXPERIENCE entries:

1. Full Stack Developer — Freelance (2022 — Present)
   "Delivering end-to-end solutions for international startups. Led architecture,
   feature development, and deployment of TaskFlow and ShopMate from zero to launch."
   Tag pills: Next.js, TypeScript, PostgreSQL

2. Frontend Developer Intern — TechVentures Cairo (2021 — 2022)
   "Built a React component library adopted across 3 internal products. Improved
   Lighthouse performance scores from 62 to 94. Contributed to a SaaS dashboard
   serving 10,000+ monthly active users."
   Tag pills: React, JavaScript, CSS

EDUCATION entries:

1. B.Sc. Computer Engineering — Cairo University (2019 — 2023)
   "Specialized in Software Systems and Distributed Computing.
   Graduated with high honors. Thesis on microservices architecture patterns."
   Tag pills: Algorithms, Distributed Systems, OOP

─── [7] SKILLS SECTION (id="skills") ──

- bg-surface-low section-padding
- Editorial label "—— SKILLS & EXPERTISE"
- 4-column grid (2 cols on mobile) of white cards:
  Each card: bg-white rounded-2xl border border-surface-container hover:shadow-lg p-8 transition-shadow
  Card title in font-satoshi font-bold with a bottom border divider

  FRONTEND card:
  skill-row flex items-center gap-3 text-sm font-medium for each:
  [react icon] React & Next.js
  [tailwindcss icon] Tailwind CSS
  [typescript icon] TypeScript
  [javascript icon] JavaScript

  BACKEND card:
  [nodejs icon] Node.js
  [express icon] Express.js
  [python icon] Python (FastAPI)
  [docker icon] Docker & CI/CD

  DATABASES card:
  [postgresql icon] PostgreSQL
  [mongodb icon] MongoDB
  [redis icon] Redis
  [prisma icon] Prisma ORM

  TOOLS card:
  [git icon] Git & GitHub
  [figma icon] Figma (UI/UX)
  [nextjs icon] Next.js SSR/SSG
  [typescript icon] Jest & Testing

─── [8] CONTACT SECTION (id="contact") ──

- bg-white section-padding
- Two-column grid: left info, right form

LEFT:
Editorial label "—— GET IN TOUCH"
h2 "Let's build something great together." font-satoshi text-5xl font-extrabold tracking-tight
Contact info rows (icon-box + label + value):
[location_on icon] Location → Cairo, Egypt
[mail icon] Email → hoda@elgen.dev
[schedule icon] Response → Usually within 24 hours
Social icon buttons row (w-12 h-12 border rounded-lg flex items-center justify-center hover:text-primary hover:border-primary-container transition-all):
GitHub (use github Devicon SVG)
LinkedIn (use linkedin Devicon SVG)
Email (Material Symbol "alternate_email")

RIGHT (contact form inside bg-surface-low rounded-2xl border p-10):
Fields:
— Name (half width) + Email (half width) on same row
— Subject (full width)
— Message textarea (5 rows, full width)
All inputs: bg-white border border-surface-container rounded-lg p-3 text-sm w-full
Labels: text-xs font-bold uppercase tracking-widest text-slate-500 mb-1 block
Submit button: gradient-primary text-white w-full py-4 rounded-lg font-satoshi font-bold
with Material Symbol "send" icon inline
JS FORM HANDLER:
On submit, prevent default.
Validate: all fields required, email must contain "@"
If invalid: show inline error messages below each field in text-red-500 text-xs
If valid: replace button with a "✓ Message Sent!" state (bg-green-500) for 3 seconds,
then reset the form and restore the button

─── [9] FOOTER ──────────────────────────

- bg-surface py-12 border-t border-slate-100
- Centered flex-col items-center gap-6
- Line 1: font-mono text-[10px] uppercase tracking-[0.2em] text-slate-400
  "© 2026 Hoda El-Gen · Built with React & too much coffee"
- Line 2: flex gap-12 of mono links (GitHub, LinkedIn, Twitter) in text-slate-400 hover:text-primary

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
JAVASCRIPT REQUIREMENTS (all in one <script> at bottom of body)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. TYPEWRITER ROTATOR
   Array: ["the Web", "React.js", "Node.js", "TypeScript", "Next.js"]
   Cycle every 2200ms. Fade out (opacity 0, 300ms) → swap text → fade in (opacity 1, 300ms).

2. SCROLL SPY
   Use IntersectionObserver on all sections (about, projects, experience, skills, contact).
   When a section enters viewport at threshold 0.4, add .active to its matching nav link,
   remove .active from all others.

3. COUNTER ANIMATION
   On DOMContentLoaded, animate the three stat numbers from 0 to their targets (3, 8, 12)
   over 1800ms using requestAnimationFrame with easeOutCubic:
   easeOutCubic = t => 1 - Math.pow(1 - t, 3)
   Display with "+" suffix at all times during animation.

4. SCROLL REVEAL
   Use IntersectionObserver on all elements with class .reveal.
   When intersecting, add class .visible (which transitions opacity and translateY to normal).
   threshold: 0.15, add staggered delays using data-delay attribute if present.

5. MOBILE NAV TOGGLE
   Hamburger button toggles a dropdown. Close dropdown when any nav link is clicked.
   Toggle aria-expanded on the button.

6. FORM VALIDATION & SUBMIT
   As described in Contact section above.

7. DEVICON FALLBACK
   For every <img> with a Devicons CDN src, add an onerror handler that replaces
   the broken image with a 22x22 SVG placeholder showing the first 2 letters of
   the alt text in teal on a #e8f8f5 background circle.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
QUALITY RULES — NON-NEGOTIABLE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- Single HTML file. All CSS in <style>. All JS in one <script> at end of <body>.
- No external JS libraries (no jQuery, no GSAP). Vanilla JS only.
- Tailwind utility classes for layout/spacing. Custom CSS only for animations and
  things Tailwind cannot express.
- Every <img> must have alt text and an onerror fallback (see JS rule #7).
- Every section must have its correct id attribute for scroll-spy to work.
- All interactive elements must have :hover and :focus-visible states.
- No hardcoded pixel values in inline styles — use Tailwind or CSS variables.
- The page must look correct at 375px (mobile), 768px (tablet), and 1280px (desktop).
- Accent color is exclusively teal (#00bfa6 / #006b5c). No purple, no blue gradients,
  no decorative blobs. Only one faint teal radial glow in the hero corner.
- Tech icons MUST come from the Devicons CDN URLs listed above.
- The mock Kanban board in the featured project card must be built in pure HTML/CSS,
  no canvas, no images.
- The mock code block in the DevBlog card must use actual code syntax with a dark
  bg-slate-900 container and green monospace text.
- The final output must be a single complete <!DOCTYPE html> ... </html> document,
  ready to open in a browser with zero additional files needed.

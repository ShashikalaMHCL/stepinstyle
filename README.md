# Step in Style

Website for **stepinstyle.com** — a Fitness and Dance Studio.

## What’s included

- **Single-page site** with smooth scrolling and responsive layout
- **Sections:** Hero, Collection, Promo banner, About, Newsletter/Contact, Footer
- **Design:** Cormorant Garamond + Outfit, warm neutrals and accent tones, no build step
- **Behavior:** Sticky header with scroll state, mobile menu, current year in footer

## Run locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
# Python 3
python3 -m http.server 8080

# Then open http://localhost:8080
```

## Project structure

```
stepinstyle/
├── index.html    # Markup
├── styles.css    # Layout and design
├── script.js     # Header, menu, smooth scroll
└── README.md
```

## Deploy for public usage

The site is static (HTML/CSS/JS only), so you can host it on any of these free options.

### Option 1: Netlify (easiest — no Git required)

1. Go to [netlify.com](https://www.netlify.com) and sign up (free).
2. Drag and drop the **entire `stepinstyle` folder** onto the Netlify dashboard (“Deploy manually” / “Drag and drop your site output folder”).
3. Netlify gives you a live URL (e.g. `random-name-123.netlify.app`). Done.
4. **Custom domain (stepinstyle.com):** In Netlify: Site settings → Domain management → Add custom domain → follow the DNS steps.

### Option 2: GitHub Pages (free, good if you use Git)

1. Create a new repo on GitHub (e.g. `stepinstyle`).
2. Push your project:
   ```bash
   cd /Users/smanjappa/projects/stepinstyle
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/stepinstyle.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages** → Source: **Deploy from branch** → Branch: `main`, folder: **/ (root)** → Save.
4. Site will be at `https://YOUR_USERNAME.github.io/stepinstyle/`. You can add a custom domain in Pages settings.

### Option 3: Vercel (free, fast)

1. Go to [vercel.com](https://vercel.com) and sign up.
2. Install Vercel CLI: `npm i -g vercel` (if you have Node).
3. From the project folder:
   ```bash
   cd /Users/smanjappa/projects/stepinstyle
   vercel
   ```
   Or connect your GitHub repo in the Vercel dashboard and deploy from there.
4. You get a URL like `stepinstyle-xxx.vercel.app`. Custom domain in Project Settings → Domains.

### After deployment

- **HTTPS:** All three options provide HTTPS by default.
- **stepinstyle.com:** Buy the domain from any registrar (Namecheap, Google Domains, etc.), then point its DNS to the host (Netlify/Vercel/GitHub give you the exact records).
- **Newsletter form:** The form currently has `action="#"`. To collect emails, connect it to a service (e.g. Netlify Forms, Mailchimp, Formspree) and set that as the form `action` and method.

## Customization

- **Colors:** Edit CSS variables in `:root` in `styles.css` (e.g. `--color-accent`, `--color-bg`)
- **Copy:** Update headings and body text in `index.html`
- **Newsletter:** Point the form `action` to your backend or email service when ready

# Toukir Ahmed — Personal Portfolio (`about_me`)

A clean, responsive personal portfolio and CV website built with semantic HTML5, modern CSS, and lightweight vanilla JavaScript—ready to host on GitHub Pages with zero build step.

## Highlights

- **Responsive Multi-Page Layout**: Connected `Home`, `Hobbies`, and `Contact` pages with a sticky header and mobile drawer menu.
- **Light & Dark Theme**: Automatic system preference detection with a persistent theme toggle.
- **Performance & Accessibility**: Optimized avatar asset (`images/toukir-avatar.jpg`), proper Google Fonts loading, semantic landmarks, and reduced-motion support.
- **Interactive Contact Page**: One-click email copy with toast feedback and a validated contact form that pre-fills your email client.

## Project Structure

```text
about_me/
├── index.html          # Main landing page (hero, skills, CTA)
├── hobbies.html        # Hobbies & personal interests
├── contact_me.html     # Direct contact channels & message form
├── css/
│   └── styles.css      # Design tokens, responsive grid, light/dark themes
├── js/
│   └── main.js         # Theme toggle, mobile menu, scroll reveal, form & copy helpers
└── images/
    ├── toukir-avatar.jpg
    ├── icon.ico
    └── ...
```

## Local Preview

Open `index.html` directly in your browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment (GitHub Pages)

1. Push the repository to GitHub on the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

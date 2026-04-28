# Ignacio González Secadas — Portfolio

Personal portfolio built with [Astro](https://astro.build).

## Stack

- **Framework**: Astro 4
- **Language**: TypeScript
- **Styling**: Vanilla CSS with CSS custom properties
- **Fonts**: DM Serif Display · DM Sans · DM Mono (Google Fonts)

## Getting Started

```bash
# Install dependencies
npm install

# Start dev server (http://localhost:4321)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Customization

All personal content is co-located with each component:

| File | What to edit |
|---|---|
| `src/components/Hero.astro` | Name, badge, CTA links |
| `src/components/About.astro` | Bio text, location, status |
| `src/components/Projects.astro` | Project list |
| `src/components/Skills.astro` | Skills and percentages |
| `src/components/Contact.astro` | Email, LinkedIn, GitHub handles |
| `src/components/Footer.astro` | Social links |
| `src/styles/global.css` | Colors, fonts, spacing via CSS variables |

## Deployment

Works out of the box with Netlify, Vercel, Cloudflare Pages, or any static host.

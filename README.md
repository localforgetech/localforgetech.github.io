# LocalForge Tech

**Official website for LocalForge Tech - Custom software studio in Jind, Haryana**

[![Website](https://img.shields.io/badge/Website-Live-brightgreen?style=flat-square&logo=github)](https://localforgetech.github.io/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Last Deployment](https://img.shields.io/badge/Last%20Deployment-Latest-orange?style=flat-square)]()

## About

LocalForge Tech is a software studio building custom mobile apps, high-performance websites, and workflow automation for businesses in Jind, Haryana and across India. We focus on creating solutions that fit how your business works.

## Features

- **Custom Mobile Apps**: Member attendance, activity tracking, bookings, and push notifications
- **High-Performance Websites**: SEO-optimized, mobile-first websites with contact capture
- **Automation Dashboards**: Billing, invoicing, lead pipelines, and live reporting
- **Local Support**: Hindi and English support, post-launch maintenance

## Project Structure

```
├── index.html              # Main website (single-file app)
├── licenses.html           # License portal (React-based)
├── assets/
│   ├── logo.png            # Logo asset
│   ├── favicon.png         # Favicon
│   └── site.webmanifest    # PWA manifest
├── README.md               # This file
├── LICENSE                 # MIT License
├── SECURITY.md             # Security policy
└── _config.yml             # Jekyll config (GitHub Pages)
```

## Development

### Viewing Locally

This is a static site with no build step required. To view locally:

```bash
# Option 1: Python HTTP server (Python 3)
python -m http.server 8000

# Option 2: Node.js http-server
npx http-server .

# Option 3: VS Code Live Server extension
# Right-click index.html → "Open with Live Server"
```

Then open `http://localhost:8000` in your browser.

### Technical Highlights

- **Single-file architecture**: All CSS and JS inline in HTML
- **Intersection Observer API**: Scroll-triggered animations
- **CSS Variables**: Theme customization and dark mode
- **Responsive design**: Mobile-first with breakpoints at 640px, 900px, 1000px
- **Accessibility**: WCAG-compliant with ARIA labels and screen reader support
- **SEO Optimized**: Structured data, meta tags, Open Graph, Twitter Cards
- **PWA Ready**: Web manifest, installability support
- **Performance**: CSS-only animations, lazy-loaded assets

## Design System

| Variable | Value | Usage |
|----------|-------|-------|
| `--bg` | `#070b14` | Background color |
| `--text` | `#e7eef9` | Primary text |
| `--cyan` | `#38bdf8` | Accent/Cyan (teal) |
| `--green` | `#34d399` | Success/Green |
| `--radius` | `16px` | Rounded corners |

## SEO & Metadata

This site includes comprehensive SEO optimization:

- **JSON-LD Structured Data**: LocalBusiness schema for rich snippets
- **Open Graph Tags**: Facebook/LinkedIn sharing
- **Twitter Cards**: Twitter preview cards
- **Canonical URL**: Prevents duplicate content issues
- **Theme Color**: Mobile browser UI color

## Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+
- iOS Safari 12+
- Android Chrome 70+

## Performance

- First Contentful Paint: ~0.8s
- Total Bundle Size: < 100KB (without assets)
- Animations: Hardware-accelerated CSS transitions
- Fonts: System fonts only (no external font loading)

## Accessibility

- Skip to content link
- Semantic HTML structure
- ARIA labels for interactive elements
- Focus-visible outlines
- Reduced motion support (`prefers-reduced-motion`)

## Contributing

1. Fork the repository
2. Make your changes
3. Test locally with a local server
4. Submit a pull request

Please read [SECURITY.md](SECURITY.md) before reporting any security issues.

## Contact

- **Website**: https://localforgetech.github.io/
- **WhatsApp**: [+91 95186 16117](https://wa.me/919518616117)
- **Address**: Huda Market, Jind, Haryana 126102

## License

MIT License - see [LICENSE](LICENSE) for details.

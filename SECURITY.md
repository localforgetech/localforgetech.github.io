# Security Policy

## Static Website Security

This is a static website hosted on GitHub Pages. It contains no server-side code, databases, or user authentication. All security is handled at the infrastructure level.

## Supported Versions

This website is built as a single static site (index.html, licenses.html) with no server-side components.

## Reporting Security Issues

**Website security concerns**: Report to security@localforgetech.github.io

**Content issues**: Open an issue in the GitHub repository with a clear description.

## Security Measures

### Content Security
- All code is written in vanilla HTML/CSS/JavaScript
- No external dependencies (except CDN links for React on licenses.html)
- Content is validated and sanitized before deployment
- All assets (images, CSS variables) are locally hosted

### Data Protection
- No user data is collected or stored on this website
- Contact form submissions are handled via WhatsApp (client-side only)
- No cookies or tracking scripts are used
- All form data is processed client-side only

### Infrastructure Security
- Hosted on GitHub Pages with HTTPS
- Content delivered via CDN with DDoS protection
- HTTP security headers are configured by GitHub Pages
- CSP headers recommended: `default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.tailwindcss.com https://unpkg.com

### Access Controls
- Website is publicly readable
- Admin pages (if any) would require authentication
- API keys/secrets are not exposed in client-side code

## Best Practices Followed

1. Input validation on all form fields
2. ARIA labels for accessibility
3. Secure form handling (no database storage)
4. Content-Type headers properly set
5. No sensitive data in URLs or local storage

## For Site Contributors

- Never commit secrets, API keys, or credentials
- Use `.env` files for local development configuration
- Test all forms with valid/invalid inputs
- Review PRs for security concerns before merging

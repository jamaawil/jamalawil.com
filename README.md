# jamalawil.com
The main page for the consulting gigs.

Static site (home, `/webinar/`, `/thank-you/`) rebuilt from the `jamalawil-child`
WordPress child theme, deployed via Netlify.

## Structure
- `index.html` — home / webinar hub
- `webinar/index.html` — masterclass sales page
- `thank-you/index.html` — post-registration confirmation
- `assets/` — self-hosted fonts, OG image
- `netlify.toml` — security headers (HSTS, CSP, etc.), matching the original theme's `send_headers` hook

## Still to configure
The ConvertKit form action, Reserve/Checkout button, and Luma calendar link are
still placeholders (`#`) — same as they were on the live WordPress site. Update
the `action="#"` and `href="#..."` attributes in the three HTML files once those
integrations are ready.

# Hosting-level security checklist

The static HTML pages enforce an early CSP meta tag and referrer policy. The policy permits same-origin scripts/styles, local/data images, and on speedtest.html only, HTTPS calls to speed.cloudflare.com. Native form submission is blocked; the enquiry form uses a user-initiated WhatsApp navigation.

GitHub Pages configuration (not changed by this source update): verify domain ownership, confirm Enforce HTTPS, remove obsolete DNS records only after reviewing current DNS. Keep the existing CNAME.

If moving to a host or proxy that supports custom HTTP response headers, add the following after testing:

- X-Content-Type-Options: nosniff
- X-Frame-Options: DENY
- Content-Security-Policy: frame-ancestors 'none' (header only; existing meta CSP continues applying)
- Referrer-Policy: strict-origin-when-cross-origin
- Permissions-Policy: camera=(), microphone=(), geolocation=()
- Strict-Transport-Security: max-age=86400 (only after verifying HTTPS on the domain; increase gradually, do not enable includeSubDomains/preload without separate review)

Do not add duplicate or conflicting headers; confirm the response headers on every public page. Test the WhatsApp link, calculator, clipboard, and speed-test endpoint after any external hosting changes. Renew the security.txt expiry before 25 June 2027.

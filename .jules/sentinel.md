
## 2024-07-07 - Missing HTTP Security Headers
**Vulnerability:** Missing HTTP security headers (HSTS, X-Frame-Options, X-Content-Type-Options) exposing the static site to clickjacking and MIME-type sniffing.
**Learning:** Netlify static sites require a `_headers` file in the root directory to configure HTTP security headers.
**Prevention:** Always include a `_headers` file with secure defaults (like X-Frame-Options: DENY) when deploying static sites to Netlify.

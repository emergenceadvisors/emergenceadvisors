## 2024-05-18 - Missing Input Limits on Public Forms
**Vulnerability:** Missing input lengths limits (`maxlength`) on public-facing HTML forms. This can lead to excessively large payloads being sent to the backend, causing potential Denial of Service (DoS) or database string truncation issues.
**Learning:** Even simple static sites using third-party form handling (e.g. Netlify forms) are susceptible to simple resource exhaustion vectors and abuse if limits are absent.
**Prevention:** Always enforce logical constraints client-side (e.g., `maxlength`, `min`, `max`, `pattern`) as defense-in-depth, based on reasonable expected lengths for the field data, even if server-side handles ultimate validation.

## 2024-06-28 - Third-Party Form Handler Exfiltration Risk
**Vulnerability:** Form data submitted to unauthorized third-party endpoint (`formsubmit.co`), causing a data exfiltration and privacy security risk.
**Learning:** Hardcoded third-party API endpoints for form processing bypass native secure infrastructure (like Netlify Forms) and expose user data to unvetted external services.
**Prevention:** Always use native platform form handling (e.g. Netlify's `data-netlify="true"`) and submit via POST to the root `/` to ensure data remains within authorized boundaries.

## 2024-07-02 - Missing HTTP Security Headers
**Vulnerability:** Missing HTTP security headers (e.g., X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security) on Netlify-hosted static site.
**Learning:** Netlify does not add security headers by default. They must be explicitly configured via a `_headers` file in the publish directory.
**Prevention:** Always include a `_headers` file with basic security headers for Netlify-hosted sites to ensure defense-in-depth against clickjacking, MIME-sniffing, and downgrade attacks.

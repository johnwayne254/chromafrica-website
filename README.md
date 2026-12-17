# ChromAfrica Instrumentation Services — website redesign

A responsive, multi-page static website built for ChromAfrica Instrumentation Services.

## Pages
- `index.html` — corporate homepage and service overview
- `about.html` — company overview and approach
- `services.html` — analytical services, instrumentation and quality support
- `training.html` — scientific training topics
- `contact.html` — contact details and enquiry preparation
- `privacy.html` — starter privacy notice
- `404.html` — branded not-found page

## Preview locally
1. Clone the repository.
2. Open the folder in VS Code.
3. Run `index.html` with the Live Server extension, or use any static web server.
4. No framework, package installation or build step is required.

## Website features
- Responsive desktop, tablet and mobile layouts
- Mobile navigation with keyboard Escape support
- Skip-to-content link, visible keyboard focus and reduced-motion support
- Search metadata, XML sitemap, robots.txt and favicon
- Dedicated pages and consistent navigation
- Contact form that prepares an email in the visitor's default mail application
- Branded 404 page

## Enquiry form limitation
The contact form currently opens the visitor's email application with a prepared message to `info@chromafrica.co.ke`. It does not submit to a server, save enquiries or provide a central CRM inbox. A production form backend/CRM must be selected and connected before launch if website-based submissions are required.

## Content and image replacement
All current photos are temporary stock-image placeholders. Replace them with approved ChromAfrica photos when ready. Verify all company descriptions, service scope, address, telephone, email and any partner references before publishing. Do not add unverified client logos, certifications, accreditations, testimonials or performance claims.

## SEO and domain
The sitemap and robots file currently use `https://www.chromafrica.com`. Confirm the preferred canonical host (www or non-www) before connecting the custom domain. No CNAME file or DNS changes are included.

## GitHub Pages deployment
A workflow is included at `.github/workflows/pages.yml`. It deploys the static site from `main` when changes are pushed to that branch, or when manually triggered. Before the first deployment:
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Merge the approved redesign into `main` when ready to publish.
4. Confirm the GitHub Pages URL works before connecting or changing the custom domain.
5. Add the domain under Pages settings and configure DNS only after verifying the domain's current hosting and DNS records.

## Production checklist
- [ ] Replace temporary stock photography with approved company photos
- [ ] Verify company details, services, training topics and claims
- [ ] Confirm preferred website domain and canonical host
- [ ] Decide whether to retain the email-client enquiry form or connect a form service/CRM
- [ ] Review and approve privacy notice and other legal content
- [ ] Test all pages and links on current desktop and mobile browsers
- [ ] Check image licensing, accessibility, metadata and page performance
- [ ] Configure GitHub Pages and test its generated URL
- [ ] Plan the DNS cutover and rollback before replacing the current live website

## Branch safety
The redesign is maintained on `redesign/advanced-corporate` and proposed through a pull request. The existing `main` branch and domain configuration are not changed by this work.

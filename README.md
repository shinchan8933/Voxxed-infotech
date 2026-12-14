# Voxxed Infotech
Static HTML/CSS/JS. No npm required.

## GitHub Pages
Upload all files including assets and .nojekyll to repository root. Settings > Pages > Deploy from a branch > main / root > Save. GitHub Pages has no form backend: inquiries open the visitor’s email application.

## Netlify
Import GitHub repository, blank build command, publish directory `.`, enable form detection and redeploy. Native form submission is enabled on netlify.app hosts. For a custom Netlify domain change the hostname condition in assets/app.js to recognize your domain. Test a real submission.

## Before launch
Replace the current Netlify URL in HTML canonical/OG/schema, robots and sitemap if using another production URL. The V monogram is a new placeholder, replace with authorized official logo. LinkedIn is a company search link; replace with confirmed profile. Verify email, phone, WhatsApp, privacy notice and service claims. No fabricated metrics or testimonials.

Preview: python -m http.server 8080

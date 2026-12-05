# NeurIQ support and privacy website

Static support/privacy pages for the native NeurIQ iPhone and iPad app. The site contains no native application source, signing assets, credentials, user assessment data, tracking scripts, accounts or contact forms.

The email contact is `greendtb23@gmail.com`. The app uses a paid-download model with all current collections included and no subscription or in-app purchase. The homepage accurately says that the App Store release is in preparation.

## Local preview

Run `python3 -m http.server 5173 --bind 127.0.0.1` in this directory and open the localhost address. The site needs no package installation or build service. The preview server is for development only; it is not the production hosting route.

## Production hosting

Public repository: [Greendtb/neuriq-support](https://github.com/Greendtb/neuriq-support). GitHub Pages publishes the root of the `main` branch with HTTPS enforced. `.nojekyll` keeps this a plain static site. No custom domain or paid hosting is configured. The site remains hosted independently of the Mac or any local preview process, subject to GitHub's hosting policies and the repository remaining available.

- [Overview](https://greendtb.github.io/neuriq-support/)
- [App support](https://greendtb.github.io/neuriq-support/support/)
- [Native privacy policy](https://greendtb.github.io/neuriq-support/privacy/)

GitHub's initial deployment succeeded on December 5, 2026. Canonical/Open Graph metadata and sitemap entries use the Pages URL returned by GitHub. A project-path `robots.txt` is included; crawler policy is determined by the origin-root `/robots.txt`, which this project repository does not control. The sitemap exposes only the three public content pages.

Before using future revisions in App Store Connect, check the deployed support/privacy routes and a missing route from a public connection. Publishing this website does not publish or approve the native app.

Do not replace this site with the native app's repository or copy private app/account files into it.

## References

- [GitHub Pages overview and host IP logging](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [GitHub Pages branch publishing](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

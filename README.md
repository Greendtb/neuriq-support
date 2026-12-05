# NeurIQ support and privacy website

Static support/privacy pages for the native NeurIQ iPhone and iPad app. The site contains no native application source, signing assets, credentials, user assessment data, tracking scripts, accounts or contact forms.

The email contact is `greendtb23@gmail.com`. The app uses a paid-download model with all current collections included and no subscription or in-app purchase. The homepage accurately says that the App Store release is in preparation.

## Local preview

Run `python3 -m http.server 5173 --bind 127.0.0.1` in this directory and open the localhost address. The site needs no package installation or build service. The preview server is for development only; it is not the production hosting route.

## Planned production hosting

Proposed repository: `Greendtb/neuriq-support`. Publish the root of the `main` branch using GitHub Pages. `.nojekyll` keeps this a plain static site. No custom domain or paid hosting is required for the proposed github.io address. The site remains hosted independently of any local preview process, subject to GitHub's hosting policies and the repository remaining available.

Publication has not been performed by preparing these files. Before enabling Pages, review the exact public copy and the email address. After GitHub reports the actual Pages URL, add matching canonical/Open Graph URLs, sitemap and robots metadata. Verify the deployed support/privacy routes and an unknown route from a public connection before using the URLs in App Store Connect.

Do not replace this site with the native app's repository or copy private app/account files into it.

## References

- [GitHub Pages overview and host IP logging](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [GitHub Pages branch publishing](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

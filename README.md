# The Haven

A static landing page for The Haven at 213 N Main St, Spring Grove, PA. The site uses plain HTML and CSS, with no build or package installation.

## Preview and edit

Open `index.html` in a browser. Update the copy in `index.html`, the design in `styles.css`, and the logo in `assets/haven-logo.svg`. The SVG contains the original visible path and fill from the supplied artwork.

The public copy describes the music, performance, and meeting spaces as a vision. Add dates, hours, and contact or booking details when confirmed.

## Publish with GitHub Pages

1. Keep the site files in the repository root, including `.nojekyll` and `CNAME`, and push changes to `main`. A public repo supports GitHub Pages on GitHub Free.
2. Verify `thehavensg.org` under the GitHub account or organization that will own the repo, using the TXT record GitHub gives you.
3. Open the repo’s **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`. Set or confirm `thehavensg.org` under **Custom domain**.
4. At your DNS provider, point the domain to GitHub Pages. Replace conflicting parking records for the same hosts and keep unrelated mail and verification records.

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `yacnetadmin.github.io` |

If adding IPv6, use all four AAAA records in GitHub’s custom domain guide.

5. When the DNS check and certificate provisioning finish, enable **Enforce HTTPS** and test the apex and `www` addresses.

- [GitHub Pages custom domain setup](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [Verify a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)

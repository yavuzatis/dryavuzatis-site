# Dr. Yavuz Atış — Website

Static website prepared for GitHub Pages.

## Publish
1. Create a public GitHub repository (for example `dryavuzatis-site`).
2. Upload all files in this folder to the repository root. Keep `index.html`, `CNAME`, `.nojekyll`, and the two image assets together.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. In the Pages custom domain field, enter `dryavuzatis.com` and save. The `CNAME` file is already included.
5. After DNS is configured at the domain registrar, wait for GitHub to verify the domain, then enable **Enforce HTTPS**.

## DNS for the apex domain
At the domain DNS provider, configure the following A records for `@`:
- 185.199.108.153
- 185.199.109.153
- 185.199.110.153
- 185.199.111.153

For `www`, add a CNAME pointing to the exact GitHub Pages hostname shown in repository Settings → Pages (usually `USERNAME.github.io`). Do not guess the username; use the value shown by GitHub.

Remove conflicting A/AAAA/CNAME records for the same hostnames. DNS changes can take time to propagate.

## Update the website
Edit `index.html` or replace the image files in the repository and commit the changes. GitHub Pages will publish the update automatically.

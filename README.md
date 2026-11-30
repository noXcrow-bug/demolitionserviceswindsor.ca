# demolitionserviceswindsor.ca: static site (GitHub Pages)

Plain HTML/CSS rebuild of the old Squarespace site. Same pages, same URLs, no monthly fee.

## Put it on GitHub Pages
1. On github.com, create a new **public** repository, e.g. `demolitionserviceswindsor.ca`.
2. Upload everything in this folder (drag and drop the contents, including the `assets` folder, `CNAME` and `.nojekyll`) and commit.
3. Go to **Settings → Pages**. Under **Source**, pick **Deploy from a branch**, then choose `main` / `(root)` and save.
4. In the same Settings → Pages screen, set **Custom domain** to `demolitionserviceswindsor.ca`. Once DNS works, tick **Enforce HTTPS**.

## Point the domain at GitHub
Make these changes wherever the domain's DNS is managed (right now that's Squarespace → Domains):
- Delete the existing Squarespace A records and CNAMEs.
- Add **A** records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
- Add a **CNAME** for `www` pointing to `<your-github-username>.github.io`.

## Contact form
Squarespace forms stop working once the site leaves Squarespace. To keep the form:
1. Create a free form at formspree.io using the email address you want inquiries sent to.
2. Copy the form ID (the part after `/f/`).
3. In `contact/index.html`, replace `YOUR_FORM_ID` with that ID.

Until you do this, the form tells visitors to call (226) 280-3633.

## Editing
Each page is one file: `index.html`, `demolition-services/index.html`, and so on. You can edit text right on GitHub (open the file and click the pencil icon). Photos are in `assets/img/`, and the gallery photos are in `assets/img/gallery/`.

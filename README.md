# Tika Lestari Personal Website

Simple static personal website built with plain HTML, CSS, and minimal JavaScript for GitHub Pages.

## Files

- `index.html` - homepage
- `about.html`, `now.html`, `projects.html`, `resume.html`, `contact.html` - top-level pages
- `posts/` - writing and note pages
- `styles.css` - all styling and responsive layout
- `script.js` - mobile navigation and current footer year
- `assets/tika-profile.jpg` - profile image
- `assets/Tika_Lestari_Resume.pdf` - current resume PDF
- `CNAME` - custom domain configuration for `tikalestari.com`

## Edit Your Content

Update the relevant HTML page for the content you want to change:

- Homepage: `index.html`
- Bio: `about.html`
- Posts: files inside `posts/`
- Current updates: `now.html`
- Projects: `projects.html`
- Contact links: `contact.html`

To update your resume, replace:

```text
assets/Tika_Lestari_Resume.pdf
```

Keep the same filename if you do not want to update any links.

## Host on GitHub Pages

1. Create a GitHub repository, for example `tikalestari.github.io` or `personal-website`.
2. Upload these files to the repository root.
3. In GitHub, open the repository settings.
4. Go to **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select your main branch and the root folder.
7. Save.

GitHub will publish the site after a short build. If the repository is named `tikalestari.github.io`, the default GitHub Pages URL will be:

```text
https://tikalestari.github.io
```

## Connect Namecheap Domain

This project includes a `CNAME` file containing:

```text
tikalestari.com
```

In your GitHub Pages settings, set the custom domain to:

```text
tikalestari.com
```

Then in Namecheap, open your domain DNS settings and add these records.

For the root domain:

```text
Type: A Record
Host: @
Value: 185.199.108.153

Type: A Record
Host: @
Value: 185.199.109.153

Type: A Record
Host: @
Value: 185.199.110.153

Type: A Record
Host: @
Value: 185.199.111.153
```

For `www`:

```text
Type: CNAME Record
Host: www
Value: tikalestari.github.io
```

After DNS updates, it can take up to 24 hours to fully propagate. Once GitHub shows the domain is configured, enable **Enforce HTTPS** in the Pages settings.

# Sidon's Travels

A one-page travel site in plain HTML and CSS. No frameworks, no JavaScript, no build step.

```
my-site/
├── index.html   # all content: Visited, Recommendations, Contact
├── styles.css   # all styling
├── images/      # put your photos here
└── .nojekyll    # tells GitHub Pages to serve files as-is
```

## Edit the content

Open `index.html` and change:

- **Visited**: each trip is an `<article class="card">` block. Copy one to add a trip.
- **Recommendations**: each tip is an `<article class="rec">` block.
- **Contact**: replace `you@example.com` (it appears twice) and the Instagram/GitHub links.
- **Hero stats**: the country/continent/city counts near the top.

To use a photo on a card, put it in `images/` and replace the gradient `div` with
`<img class="card-media" src="images/your-photo.jpg" alt="Short description">`.
Keep photos under about 300 KB each (resize to around 1200 px wide) so the page loads fast.

## Preview locally

Open `index.html` in a browser, or run `python -m http.server` inside `my-site/` and visit http://localhost:8000.

## Deploy to GitHub Pages

1. Create a repository on GitHub (for example `travels`, or `<username>.github.io` for a root site).
2. Upload the **contents** of `my-site/` to the repository root, so that `index.html` sits at the top level:
   ```bash
   cd my-site
   git init
   git add .
   git commit -m "Travel site"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://<username>.github.io/<repo>/`.

All links in the site are relative, so it works both at a root domain and under a repository subpath.

## Contact form

GitHub Pages only serves static files, so the form uses `mailto:` and opens the visitor's email app.
To receive messages without that step, sign up for a free form service such as [Formspree](https://formspree.io),
then change the form's opening tag to `<form action="https://formspree.io/f/YOUR_ID" method="POST">`.

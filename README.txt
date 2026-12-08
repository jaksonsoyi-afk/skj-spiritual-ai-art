# SKJ Spiritual AI Art — Website Starter

This is a static website starter for your devotional AI-art gallery.

## Preview
Open `index.html` in a browser. The download buttons add a visible “SKJ Spiritual AI Art” watermark to the downloaded PNG.

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a **public** repository named `skj-spiritual-ai-art` (or another name you like).
3. Upload `index.html` and the complete `images` folder. Keep the folder structure unchanged.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. After GitHub publishes it, the address will look like `https://YOUR-GITHUB-USERNAME.github.io/skj-spiritual-ai-art/`.
7. Add that link to your Instagram bio.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Add more images
1. Copy each new artwork into the `images` folder (for example `krishna-flute-01.jpg`).
2. Open `index.html` in a text editor.
3. Find the `const artworks = [` section near the bottom.
4. Add an entry like this inside the array:
   `{title:"श्री कृष्ण — बांसुरी",category:"krishna",file:"images/krishna-flute-01.jpg",desc:"श्री कृष्ण की दिव्य कला"},`
5. Upload the changed `index.html` and new image to the same GitHub repository.

Allowed category values: `mahadev`, `krishna`, `hanuman`, `ram`, `mata`.

## Important notes
- This is a static gallery: downloads happen in the visitor's browser; no login or database is used.
- The watermark is applied to the downloaded copy. Keep original artwork files in your own backup.
- Only upload artwork you created or have permission to distribute.
- GitHub Pages is intended for project/personal sites, not an online store or commercial transaction site. Check its usage policy before using the site commercially.

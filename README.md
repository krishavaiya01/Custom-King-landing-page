# Custom King NYC — Landing Page

This is a static HTML, CSS and JavaScript website. It does not require npm or a package.json.

## Run locally

From this folder, run:

```powershell
python -m http.server 5500
```

Then open http://localhost:5500

Keep the `assets` folder beside the HTML files. The `assets/ref` folder contains required product images, banners, thumbnails and videos.

## Upload the complete project to GitHub

The previous `.gitignore` excluded `assets/ref/`, which prevented the product images and videos from being committed. That ignore rule has been removed.

From this folder, run:

```powershell
git add -A
git status
git commit -m "Include complete website assets and fix image publishing"
git push origin main
```

If Git says there is nothing to commit, check that `git status` shows no ignored asset files. If the repository had already tracked an older version, the updated commit will publish the complete assets.

## Important

Do not delete or rename `assets/ref/`. HTML and JavaScript reference files inside this folder using paths such as `assets/ref/03-solitaire-front.webp`.

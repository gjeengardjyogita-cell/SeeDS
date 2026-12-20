# C/C++ Data Structure Simulator

A browser-based practice tool for linked lists. Students write real C or C++
(`struct`, `malloc`/`new`, `free`/`delete`, `->`, functions, loops) and step
through it line by line while a memory diagram shows nodes, pointers, `head`
and `NULL`. Includes ready-made traversal, search, insertion and deletion
(beginning / end / middle) with a complexity explanation for each.

It is a single static file (`index.html`) with no build step and no dependencies.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for example `ds-simulator`).
2. Upload everything in this folder, including the hidden `.github` folder, to the `main` branch.
3. Open **Settings > Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Open the **Actions** tab and wait for "Deploy to GitHub Pages" to turn green.
5. Your site is live at `https://<your-username>.github.io/<repo-name>/`.

Every later push to `main` redeploys automatically.

### Simplest alternative (no Actions)
Delete the `.github` folder, then in **Settings > Pages** choose
**Deploy from a branch**, branch `main`, folder `/ (root)`.

## Run locally
Double-click `index.html`. No server is needed.

## Command-line upload
```bash
git init
git add .
git commit -m "Add simulator"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

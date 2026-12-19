# taehyung.cloud

Personal website for Taehyung, built with plain HTML, CSS, and JavaScript and hosted on **GitHub Pages**.

## Project Structure

- `index.html` — Page structure and content
- `styles.css` — Light/dark theme, layout, and responsive styles
- `script.js` — Theme toggle, mobile menu, scroll reveal, and email copy button
- `CNAME` — Custom domain configuration (`taehyung.cloud`) for GitHub Pages

## Local Preview

Open `index.html` directly in your browser, or run a quick local static server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `taehyung.cloud`).
2. Connect and push this repository:
   ```powershell
   git remote add origin https://github.com/<YOUR_USERNAME>/taehyung.cloud.git
   git push -u origin main
   ```
3. In your GitHub repository, go to **Settings → Pages**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `/ (root)`
   - **Custom domain**: `taehyung.cloud` (auto-detected from `CNAME`)
   - Enable **Enforce HTTPS** once DNS propagation completes.

## Gabia DNS Setup

In **Gabia → My Gabia → DNS Management (`taehyung.cloud`)**, add the following records:

| Type | Host | Value / Location |
| :--- | :--- | :--- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `CNAME` | `www` | `<YOUR_USERNAME>.github.io.` |

> Note: Gabia requires a trailing dot (`.`) at the end of CNAME targets.

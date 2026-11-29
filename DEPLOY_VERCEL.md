# Deploy the Jarvis website on Vercel

The website is plain static HTML, CSS and JavaScript. It does not need a Node.js server, database, environment variables or a build command. Installer files are served from GitHub Releases, not copied into the Vercel deployment.

## 1. Create your GitHub repository

Create a public repository named `jarvis` under your GitHub account and push the contents of this folder to its `main` branch. The website is configured for `Shabbir-369/jarvis` by default.

If you choose a different owner or repository name, edit `site-config.js`:

```js
window.JARVIS_SITE_CONFIG = {
  githubRepo: "YOUR_GITHUB_USERNAME/YOUR_REPOSITORY"
};
```

## 2. Import it into Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import your public `jarvis` GitHub repository.
3. Keep the root directory as `./`.
4. Choose **Other** as the framework preset (or allow Vercel to detect a static site).
5. Leave the build command and output directory empty.
6. Deploy.

Vercel will serve the root `index.html`. Every push to the production branch will redeploy the website.

## 3. Build downloadable installers

The repository already includes a GitHub Actions release workflow at `.github/workflows/release.yml`. It builds:

- macOS: Apple silicon and Intel `.dmg` installers.
- Windows: x64 `.exe` installer.
- Linux x64 (beta): `.AppImage`, `.deb` and `.rpm` packages.

The workflow uses the version in `showcase/tauri/src-tauri/tauri.conf.json`. That version is currently `0.2.12`, so the first release tag for this source snapshot must be `v0.2.12`:

```bash
git tag v0.2.12
git push origin v0.2.12
```

Then open **GitHub → Actions → Release** and monitor the build. When it succeeds, GitHub creates a **draft** release. Open **GitHub → Releases**, review the generated installer assets, and publish the draft. The website checks the latest *published* release and automatically enables the matching download links.

For the next release, update the app version in `showcase/tauri/src-tauri/tauri.conf.json`, commit that change, create a tag with the exact same version (for example `v0.2.13`), and push the tag.

## 4. Notes about signing and Linux

- The release workflow can build without Apple signing credentials, but an unsigned/ad-hoc signed macOS app may show Gatekeeper warnings. Proper Developer ID signing and notarization require your own Apple credentials and the corresponding GitHub Actions secrets.
- Linux builds are explicitly marked beta in the workflow and target x86_64 systems with a recent glibc baseline. Check the workflow notes and test the packages on your target distributions before sharing them widely.
- The website does not build or host the application binaries. GitHub Releases stores the installers, and Vercel only hosts the landing page.

## 5. Check the download page

After publishing a release, open your Vercel URL and scroll to **Downloads**. The page requests the latest public GitHub release and matches the known asset filenames. If a platform build is missing, its link falls back to the Releases page instead of pretending an installer exists.

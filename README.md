# ZK Smart Tools Hub

A self-contained static website containing 14 browser-based utilities. No dependencies, server, API keys, external scripts, or mandatory login. Open `index.html` in a modern browser to use locally.

## Publish with GitHub Pages
1. Create a **new public** GitHub repository named `zk-smart-tools` (do not overwrite the medical billing repository).
2. Upload `index.html` and this README to its root, then commit.
3. In Settings > Pages, select Deploy from a branch, choose `main` and `/ (root)`, then Save.
4. Open the URL provided by GitHub after a successful deployment.

If you use the existing `zkmedicalbilling` account, the usual project URL would be `https://zkmedicalbilling.github.io/zk-smart-tools/` after configuration; this URL is not created or verified yet. Public GitHub Pages repositories can host this static prototype without paid hosting, subject to GitHub's terms and limits.

## Scope and privacy
- Files and user inputs are processed locally in the browser. No analytics or external scripts. Only the display theme is saved locally. The external medical billing link is optional navigation.
- Use sample or non-sensitive data. Browser extensions, shared devices, downloads, and clipboard may still expose information. No compliance certification is claimed.
- CSV is supported; export XLSX to CSV first. PDF output uses the browser print dialog (Save as PDF), not direct PDF editing/merging. No QR generator, AI, user database or backend is included in this release.
- Interface is English; Urdu support is a potential future enhancement.

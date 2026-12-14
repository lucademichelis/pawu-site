# Pawu — Official Website (GitHub Pages)

Static website for **Pawu** styled with the Pawu Bento Box pastel design system (Periwinkle `#8580EB`, Cream `#F6F4E7`, Lime Green `#B5C742`, Dark Teal `#1D6472`, and `Nunito` rounded typography).

## Included Files
- `index.html` — Landing / Marketing URL
- `support.html` — Support URL (`supportpawu@gmail.com` + FAQ)
- `privacy.html` — Privacy Policy URL (Firebase, Gemini AI via Firebase AI Logic, Apple/Superwall, Mixpanel)
- `terms.html` — Terms of Use URL (Apple Standard EULA + Guideline 3.1.2 subscription terms + veterinary disclaimer)
- `styles.css` — Shared Bento Soft-UI stylesheet (light & dark mode)
- `assets/pawu-logo.png` — Transparent-corner 512x512 app icon
- `assets/apple-touch-icon.png` — 180x180 iOS touch icon
- `assets/favicon.png` — 64x64 browser favicon

## Quick Checklist Before Deploying
1. Upload all files and the `assets/` folder to the root of a public GitHub repository (e.g., `pawu-site`).
2. Enable **Settings → Pages → Branch: `main` / `/ (root)`**.
3. Check Section 3 of `privacy.html` to confirm every listed third-party SDK matches your v1.0 build.
4. Once approved on the App Store, replace `href="#"` on the Download button in `index.html` with your live App Store URL.

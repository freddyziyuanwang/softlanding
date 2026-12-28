# Soft Landing

*Leave a little lighter.*

Soft Landing is a personal creative technology project exploring how interactive design can give people a gentle, low-pressure way to express everyday emotions. The public edition is a static, browser-based experience with two original solo activities.

## Public experience

- **Feelings Pizza** — choose ingredients that represent emotions, write an optional private note on a slice, watch animated sprinkling and baking, and reveal a note only when you choose to tap the baked slice.
- **Let It Clash** — give two thoughts a shape, then collide the blocks and watch the words disappear.

The design uses a minimal white canvas, Georgia typography, translucent frosted-glass controls, realistic food imagery, tactile feedback on supported devices, and responsive layouts. Animation respects the browser's reduced-motion preference.

## Original concept and current scope

The original prototype also explored a one-time, anonymous peer-listening room that would match two available visitors. It implemented browser-generated encryption keys, a temporary message relay, session expiry, and basic rate-limiting, blocking and category-only reporting. The prototype had no live moderation and was not a professional support service.

**The listening room is deliberately not included in this public GitHub Pages edition.** The decision was made to keep the initial release focused on self-guided expression while considering privacy, moderation, safeguarding and potential legal responsibilities. It also removes the need for a backend on GitHub Pages. There is no peer matching, live chat, chat API, or server-side database in this repository. No launch date is promised for the original chat concept.

## Privacy and limitations

- No account, signup, or analytics service is built into this edition.
- Text entered into the games is held temporarily in page memory; the application does not upload it or intentionally persist it in browser storage.
- Resetting an activity, returning to the homepage, or leaving the page clears its contents. Users should still exercise care on shared devices.
- The hosting provider may collect operational information: [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) explains that visitor IP addresses are logged for security purposes.
- Soft Landing is a creative reflection tool, not a mental health treatment, professional counselling service or emergency service. The site links to external support resources.

## Implementation

Vanilla HTML, CSS and JavaScript; browser-local state; CSS animation; embedded WebP imagery. There are no build dependencies or secret keys. No server is needed to open the static edition.

## Run locally

Open `index.html` in a modern browser. For a local HTTP preview, run `python3 -m http.server 8000` from the project folder and open `http://localhost:8000`.

## Deploy on GitHub Pages

1. Create a repository named `softlanding` on GitHub and choose **Public** if using GitHub Free.
2. Upload `index.html`, `README.md`, and, if visible in your file manager, `.nojekyll` to the repository root. Commit the files.
3. Under **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for GitHub to finish deployment. The published URL will be displayed in Pages settings. For a repository with this name under the author's account, the expected URL is `https://freddyziyuanwang.github.io/softlanding/`.
5. Test both activities on desktop and mobile before sharing.

See [GitHub Pages publishing source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for detailed settings.

## Project status

Static public edition prepared for deployment. The original server-backed prototype is not part of this release.

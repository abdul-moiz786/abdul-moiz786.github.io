# Abdul Moiz — Learning & teaching

A small, static personal learning site designed for GitHub Pages. The homepage introduces the learning library, and the first course is MATH 230 Probability.

## Publish on GitHub Pages

1. Upload the contents of this folder to the root of a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Select **Deploy from a branch**, choose the `main` branch and `/ (root)`, then save.
4. GitHub Pages will provide the site URL after deployment.

## Add a course later

Create a folder under `courses/` (for example, `courses/course-name/`), add an `index.html`, then add a course card in the homepage `index.html` that links to it. Keep course assets in that course folder or in `assets/`.

## Personal details to review

- The homepage uses “Abdul Moiz” from the name visible in the provided course notes. Edit the title, intro, and footer if you prefer different wording.
- The contact link is intentionally blank until you add an email address. Replace `mailto:` in `index.html` when ready.
- Profile picture is stored at `assets/profile.webp`.
- The course notes preserve instructor/course information and acknowledgments from your supplied file. Review those details and any sharing permissions before publishing.

## Files

- `index.html` — homepage
- `style.css` — responsive visual design
- `courses/math230-probability/index.html` — original course notes
- `assets/profile.webp` — supplied portrait

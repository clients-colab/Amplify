# Amplify site (landing page + quiz pages)

Upload everything in this folder to the root of the GitHub repo, keeping the `assets/` folder.

| File | Page |
|---|---|
| `index.html` | Amplify landing page (home) |
| `quiz.html` | V6 Check landing page. All "Get My V6 Score" buttons on the site go here. |
| `take-quiz.html` | Quiz page. Paste the HighLevel quiz embed code inside `<div class="qembed" id="quiz">`, replacing the placeholder. |

`assets/` holds the shared stylesheet (`amplify.css`), the quiz-page styles (`quiz.css`), images and the two loop videos.

## Still to fill in
- `#login` (Login links): the client login URL.
- `#privacy` and `#terms` (quiz page footers): the policy URLs.
- On index.html, the pricing buttons ("Pay once", "3 payments"), "Book a call" and "Save my seat" point to the page's own `#next` section until the checkout and booking links are ready.

## Publishing on GitHub Pages
Repo > Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. To use automa8it.com, add the domain under "Custom domain" and point the DNS at GitHub Pages.

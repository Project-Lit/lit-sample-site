# Repository rules

This is a throwaway static test site for Lit staging proof.

- The site lives in `site/`. It is plain HTML and CSS, with no build step.
- One article is one file in `site/articles/<slug>.html`. Copy `site/articles/welcome.html` for the layout.
- Add every new article to the list in `site/index.html`, newest first, with its date.
- Use relative links only. The site is served from `/lit-sample-site/`.
- Work on a new branch and open one pull request against `main`. Never merge it yourself.
- Each pull request gets a preview at `https://project-lit.github.io/lit-sample-site/pr-preview/pr-<number>/`. A bot comments the link on the pull request once it is live.
- Never invent facts, quotes, figures or people. List anything you could not confirm in the pull request body.

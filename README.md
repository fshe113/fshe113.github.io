# Frank She — portfolio

A single static page (`index.html`) plus `resume.pdf`. No build step.

## Publish on GitHub Pages

1. Create a repo named `<your-username>.github.io` (or any name, for a `/repo-name` URL).
2. Push `index.html` and `resume.pdf` to the `main` branch.
3. In the repo, go to Settings → Pages → Build and deployment, choose "Deploy from a branch", `main`, `/ (root)`.

## Editing

- Experience: edit the `xp` array in the `<script>` at the bottom of `index.html`. Months are 1-based.
- Contact form: posts through FormSubmit to the address in the form's `action`. The first submission sends an activation email to that address.
- Everything else is plain HTML.

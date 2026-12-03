# Contributing

Thank you for helping improve Interactive Video Labs. Contributions can make
the website clearer, improve these guides, or help people get started with the
SDKs.

## Before making a change

1. Find the relevant repository: this repository contains the organization
   website and its guides; SDK and framework changes belong in their own
   repositories.
2. For a substantial change, open an issue first to discuss the need and scope.
3. Keep documentation aligned with the published package and its current
   examples. When behavior is version-specific, link to the authoritative
   package documentation instead of guessing.

## Editing this website

- Update Markdown guides in `docs/` and add a link to each new guide in
  `docs/index.html`.
- Update `README.md` when setup or repository navigation changes.
- Keep media references relative to the site, and describe sample clips
  accurately.
- Use semantic headings and links, and review keyboard access and small-screen
  layouts when changing the homepage.

To preview the homepage and its local assets, run this from the repository root:

```sh
python -m http.server 8000
```

Open `http://localhost:8000` in a browser. Use a Markdown preview or the
rendered GitHub file view to review Markdown source files. Before submitting,
check that new guide links resolve and that the patch has no whitespace errors:

```sh
git diff --check
```

## Proposing a change

Open a pull request in the repository that owns the change. Explain the problem
it solves, link related issues or source documentation, and include the steps
you used to check it. For SDK work, follow the contributing instructions in the
relevant SDK repository.

Return to the [documentation home](index.html).

# Notes

Source of a small public notes site, built with
[MkDocs](https://www.mkdocs.org/) and the
[Material theme](https://squidfunk.github.io/mkdocs-material/), and
published with GitHub Pages.

## Writing

- Pages are Markdown files under `docs/`. Add each new page to `nav` in
  `mkdocs.yml`.
- Preview while editing: `mkdocs serve`, then open http://127.0.0.1:8000.
  With uv instead of an installed MkDocs:
  `uv run --with-requirements requirements.txt mkdocs serve`.
- Drafts and raw notes go in `private/`, which is git-ignored.

## What must not be published

User names and host names, also inside paths, e-mail addresses, command
output and prompts. Write placeholders instead: `<username>`, `<hostname>`,
`/home/<username>`. In running text, put placeholders in backticks:
Markdown treats a bare `<hostname>` as an HTML tag and drops it.

File, directory and pool names are fine if they contain neither.

## Leak checks

[gitleaks](https://github.com/gitleaks/gitleaks) checks every commit, with
two sets of rules:

| File | Published | Checks for |
|---|---|---|
| `.gitleaks.toml` | yes | secrets (gitleaks' built-in rules), Fermilab host names and e-mail addresses, home directories, private and Fermilab IP addresses |
| `.gitleaks.private.toml` | no (git-ignored) | your own user name and host names; extends `.gitleaks.toml` |

Setup, once per clone:

```
pre-commit install
cp .gitleaks.private.toml.example .gitleaks.private.toml   # then fill in the names
```

A commit that matches a rule is refused, with the file and line. Fix the
text and commit again. If a match is not sensitive, extend the rule's
allowlist instead of bypassing the hook.

The publishing workflow scans the whole history again with the public
rules. It can't use the private rules, so the pre-commit hook is the one
that protects your own names. Once something is pushed, it stays in the git
history even if a later commit removes it.

## Publishing

1. Create an empty public repository on GitHub and push `main` to it.
2. In the repository: Settings, Pages, Build and deployment, Source:
   "GitHub Actions".
3. Set `site_url` and `repo_url` in `mkdocs.yml`.

Every push to `main` then runs `.github/workflows/pages.yml`: leak check,
`mkdocs build --strict`, deployment.

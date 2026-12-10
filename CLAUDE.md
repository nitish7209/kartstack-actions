# kartstack-actions

Part of the kartstack project, a DevOps learning shop. See the README for what this repo does.

## Rules for this repo
- Shared workflows end in `-wc.yml`. Repo-only workflows do not.
- Every workflow starts with `permissions: {}`. Each job asks only for what it needs.
- Pin every third-party action to a full commit SHA, with the version in a comment. zizmor and actionlint must pass.
- Every new input gets a default, so nobody is broken by a release.
- PR title decides the release: `fix` is patch, `feat` is minor, `feat!` is major. A merge moves the `v1` tag.
- Repeated logic goes into a shared workflow or a composite action under `.github/actions/`. Never copy it.
- YAML: two-space indent, one topic per file, quote strings that look like numbers or booleans.

## Full rules and layout
- Coding rules: https://github.com/nitish7209/kartstack-docs/blob/main/RULES.md
- Folder layout: https://github.com/nitish7209/kartstack-docs/blob/main/STRUCTURE.md
- Design and plans: https://github.com/nitish7209/kartstack-docs

## Always
- No secrets in git. Never log secrets. Commit only `.env.example` with fake values.
- Commit titles: `type(scope): Subject` with an uppercase subject. One task, one commit.
- Ask the owner before pushing or doing anything that costs money.
- Explain things in simple English. The owner writes the code, Claude writes the failing test and reviews.

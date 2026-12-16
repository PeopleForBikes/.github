# Labels

[labels.yml](labels.yml) defines the organization's labels, and is the only
place to define them: a new label is added to this file first, including any
label Dependabot creates, such as an ecosystem label, which goes in the "Bots"
section.

The default [issue forms](ISSUE_TEMPLATE) apply `feedback/question`, `kind/bug`
and `kind/feature`. GitHub applies a label only if it exists both in this
repository and in the repository where the issue is filed.

## Sync the labels to a repository

Labels exist per repository: to create or update them in a repository, copy
[labels.yml](labels.yml) into its `.github` folder, then run one of these
commands from the repository's root.

On an existing repository, create and update the labels the file defines, and
keep the others:

```sh
gh label-sync sync --file .github/labels.yml --force
```

On a new repository, also delete every label the file does not define, to
remove GitHub's default labels:

```sh
gh label-sync sync --file .github/labels.yml --force --delete-unmanaged
```

`--delete-unmanaged` removes the deleted labels from the issues and pull
requests that carry them. On an existing repository, use the second command only
once the maintainers are sure that no legacy label it would delete is still in
use or will be needed again.

## Labels with a behavior

Some labels are matched by name, exactly, outside of `labels.yml`. Renaming one
here means renaming it there too:

- [Kodiak](kodiak.md) does not merge a pull request labeled
  `status/do-not-merge` or `ai/needs-human`.
- The [check-labels](workflows/workflows.md#check-labels) workflow checks the
  combinations of the `ai/assisted`, `ai/authored`, `ai/needs-human`,
  `review/human` and `status/do-not-merge` labels on pull requests.

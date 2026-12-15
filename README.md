# .github

Organization-wide configuration files, [health files] and reusable workflows.

The [issue forms](.github/ISSUE_TEMPLATE) are the defaults for every repository
of the organization that has no `.github/ISSUE_TEMPLATE` folder of its own.
They apply the organization's standard labels (`feedback/question`, `kind/bug`,
`kind/feature`), defined in [labels.yml](.github/labels.yml). GitHub applies a
label only if it exists both here and in the repository where the issue is
filed.

## Kodiak

[.kodiak.toml](.github/.kodiak.toml) is the organization's [Kodiak]
configuration. Kodiak reads it for every repository that has no `.kodiak.toml`
or `.github/.kodiak.toml` of its own, and only while Kodiak is installed on this
repository. A repository's own file replaces it entirely: the two are not
merged, so a repository keeps one only when it needs different settings.

Kodiak does not merge a pull request labeled `status/do-not-merge` or
`ai/needs-human`, or whose title starts with `WIP:`. It matches label names
exactly: rename a label in [labels.yml](.github/labels.yml) here too.

## Labels

[labels.yml](.github/labels.yml) defines the organization's labels, and is the
only place to define them: a new label is added to this file first, including
any label Dependabot creates, such as an ecosystem label, which goes in the
"Bots" section. Labels exist per repository: to create or update them in a
repository, copy the file into its `.github` folder, then run from the
repository's root:

```sh
gh label-sync sync --file .github/labels.yml --force [--delete-unmanaged]
```

`--delete-unmanaged` deletes every label the file does not define, and removes
it from the issues and pull requests that carry it. It is required on a new
repository, to remove GitHub's default labels. On an existing repository, add
it only once the maintainers are sure that no legacy label it would delete is
still in use or will be needed again.

[kodiak]: https://kodiakhq.com/docs/config-reference
[health files]: https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#supported-file-types

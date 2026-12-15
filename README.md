# .github

Organization-wide configuration files, [health files] and reusable workflows.

The [issue forms](.github/ISSUE_TEMPLATE) are the defaults for every repository
of the organization that has no `.github/ISSUE_TEMPLATE` folder of its own.
They apply the organization's standard labels (`feedback/question`, `kind/bug`,
`kind/feature`), defined in [labels.yml](.github/labels.yml). GitHub applies a
label only if it exists both here and in the repository where the issue is
filed.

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

[health files]: https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#supported-file-types

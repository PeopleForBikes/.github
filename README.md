# .github

Organization-wide configuration files, [health files] and reusable workflows.

The [issue forms](.github/ISSUE_TEMPLATE) are the defaults for every repository
of the organization that has no `.github/ISSUE_TEMPLATE` folder of its own.
They apply the organization's standard labels (`feedback/question`, `kind/bug`,
`kind/feature`), defined in [labels.yml](.github/labels.yml). GitHub applies a
label only if it exists both here and in the repository where the issue is
filed.

More details:

- [Labels](.github/labels.md): the organization's labels, and how to sync them
  to a repository.
- [Kodiak](.github/kodiak.md): the organization's default Kodiak configuration.
- [Reusable workflows](.github/workflows/workflows.md): every workflow, its
  inputs, the permissions it needs and what it expects from the calling
  repository, the pull request label check included.

[health files]: https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#supported-file-types

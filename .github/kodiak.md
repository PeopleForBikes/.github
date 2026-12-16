# Kodiak

[.kodiak.toml](.kodiak.toml) is the organization's [Kodiak] configuration.
Kodiak reads it for every repository that has no `.kodiak.toml` or
`.github/.kodiak.toml` of its own, and only while Kodiak is installed on this
repository. A repository's own file replaces it entirely: the two are not
merged, so a repository keeps one only when it needs different settings.

Kodiak does not merge a pull request labeled `status/do-not-merge` or
`ai/needs-human`, or whose title starts with `WIP:`. It matches label names
exactly: rename a label in [labels.yml](labels.yml) here too, and in the
[check-labels](workflows/workflows.md#check-labels) workflow.

Kodiak waits for the required status checks of the default branch before
merging: make the `check-labels` job a required check to block the merge of a
pull request whose labels break its rules.

[kodiak]: https://kodiakhq.com/docs/config-reference

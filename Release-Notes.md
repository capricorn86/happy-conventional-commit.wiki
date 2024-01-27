Outputs release notes based on commits and tags (versions) in the repository.

By default it will output release notes for commits between the two latest tags (versions).

## Usage

**Basic Usage**
```bash
happy-release-notes
```

**Pipe to file**

```bash
happy-release-notes > release-notes.md
```

**Between two versions**

```bash
happy-release-notes --author=githubUsername --from=v0.0.1 --to=v0.0.3
```

## Arguments

| Argument                                  | Description                                                                             | Default         |
| ----------------------------------------- | --------------------------------------------------------------------------------------- | --------------- |
| --from={version}                          | The version to generate release notes from.                                             | Second latest version.  |
| --to={version}                            | The version to generate release notes to.                                               | Latest version.                |
| --versionHeader                           | Set to show version header. Useful when generating release notes for multiple releases. |                 |
| --author={githubUsername \| nameAndEmail} | Set to show author for each entry.                                                      |                 |


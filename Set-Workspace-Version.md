Sets version on all packages in a workspace.

Dependencies to packages within the workspace will also be set to the version. Dev and peer dependencies will not be updated.

## Usage

```bash
happy-set-workspace-version --version=1.0.0
```

## Arguments

| Argument                                  | Description                                                                             | Default         |
| ----------------------------------------- | --------------------------------------------------------------------------------------- | --------------- |
| --version={version}                          | The version to set.                                            |   |
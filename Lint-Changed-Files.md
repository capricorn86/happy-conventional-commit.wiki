Lint changed files before committing them.

## Usage


**Basic Usage**

```bash
happy-lint-changed-files
```

**With Husky**

1. Install [Husky](https://www.npmjs.com/package/husky)
2. Create the file ".husky/pre-commit"
3. Add the following to the file ".husky/pre-commit":
   ```bash
   #!/bin/sh
   . "$(dirname "$0")/_/husky.sh"
   node ./node_modules/.bin/happy-lint-changed
   ```

### Configuration

Configurations are defined in `package.json`.

#### Rules

```json
{
  "happyLintChanged": {
    "rules": [
      {
        "command": "eslint --ignore-path .lintignore --max-warnings 0 --fix",
        "regex": "^[a-zA-Z0-9_].*\\.(cjs|mjs|js|jsx|ts|tsx|json)$"
      }
    ]
  }
}
```

_The rules defaults to the same as in the example above._

Validates the message inside a Git commit file.

This is useful in combination with a tool like [Husky](https://www.npmjs.com/package/husky).

## Usage


**Basic Usage**

```bash
happy-validate-commit-message --commitFile={commitFile}
```

**With Husky**

1. Install [Husky](https://www.npmjs.com/package/husky)
2. Create the file ".husky/commit-msg"
3. Add the following to the file ".husky/commit-msg":
   ```bash
   #!/bin/sh
   . "$(dirname "$0")/_/husky.sh"
   node ./node_modules/.bin/happy-validate-commit-message --commitFile=$1
   ```

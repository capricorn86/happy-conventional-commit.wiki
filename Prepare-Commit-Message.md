Prepares commit message.

This is useful in combination with a tool like [Husky](https://www.npmjs.com/package/husky).

## Usage


**Basic Usage**

```bash
happy-prepare-commit-message --commitFile={commitFile} --commitType={commitType}
```

**With Husky**

1. Install [Husky](https://www.npmjs.com/package/husky)
2. Create the file ".husky/commit-msg"
3. Add the following to the file ".husky/prepare-commit-msg":
   ```bash
   #!/bin/sh
   . "$(dirname "$0")/_/husky.sh"
   node ./node_modules/.bin/happy-prepare-commit-message --commitFile=$1 --commitType=$2
   ```

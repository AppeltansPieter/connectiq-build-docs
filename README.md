# Connect IQ build docs
This action builds the documentation for a Monkey C barrel.

## Inputs

| Name        | Required |Type      | Default  | Description        |
|-------------|----------|----------|----------|--------------------|
| sdkVersion  | ✘       | `string` | `latest` | Connect IQ SDK version to use (e.g., 9.3.1, or latest) |
| jungleFile  | ✔       | `string` | `./monkey.jungle` | Path to the monkey.jungle file (relative to workspace) |
| sourceFolder | ✔      | `string` | `./source` | Path to the folder containing the Monkey C code. |
| outputPath  | ✔       | `string` | `./bin/Output.barrel` | Path where to store the documentation (relative to workspace) |
| additionalFindArgs | ✘    | `string` | `''`    | Additional flags passed to the `find` command |
| accessControl | ✘     | `string` | `protected` | Specify the symbol access control. Valid values are public, protected (default), hidden, or private. |
| additionalArgs | ✘    | `string` | `''`    | Additional flags passed to monkeydoc |

## Example usage

```yaml
- name: Build documentation
  uses: 'AppeltansPieter/connectiq-build-docs@v1'
  with:
    jungleFile: './monkey.jungle'
    sourceFolder: './source'
    outputPath: './docs/'
    additionalFindArgs: "-name './source/Internal -prune'"
```
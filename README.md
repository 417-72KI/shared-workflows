# shared-workflows

This repository contains shared workflows for GitHub Actions that can be reused across multiple repositories.

## Workflows and Usage
To use a shared workflow from this repository in your own repository, you can reference it in your GitHub Actions workflow file using the `uses` keyword.

### Pull Requests for Swift Package
```yaml
...
jobs:
  pr:
    uses: 417-72KI/shared-workflows/.github/workflows/swift-package-pr.yml@main
    with:
      matrix-path: .github/workflows/matrix.yml
...
```

#### Notes
The repository using this workflow must have a `matrix.yml` file at `.github/workflows/matrix.yml` defining the matrix for the workflow.

```yaml
macos_runners:
  xcode-27: # ref: https://github.com/actions/runner-images/blob/main/images/macos/xcode-27-arm64-Readme.md
    xcode:
      "27.2":
        destination:
          - platform=macOS
          - platform=iOS Simulator,name=iPhone 18 Pro
  macos-26: # ref: https://github.com/actions/runner-images/blob/main/images/macos/macos-26-arm64-Readme.md
    xcode:
      "26.6":
        destination:
          - platform=macOS
          - platform=iOS Simulator,name=iPhone 17 Pro
linux_runner:
  swift_versions:
    - "6.4"
    - "6.3"
    - "6.2"
    - "6.1"
```
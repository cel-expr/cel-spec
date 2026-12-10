# BCR Publishing Templates

This directory contains templates used by the [Publish to BCR](https://github.com/bazel-contrib/publish-to-bcr) GitHub Action to automatically publish new versions of cel-spec to the [Bazel Central Registry (BCR)](https://github.com/bazelbuild/bazel-central-registry).

## Files

- **metadata.template.json**: Contains repository metadata including homepage, maintainers, and repository location
- **source.template.json**: Template for generating the source.json file that tells BCR where to download release archives
- **presubmit.yml**: Defines build and test tasks that BCR will run to verify each published version

## How it works

When a new non-prerelease GitHub Release is published (or when the workflow is
triggered manually via `workflow_dispatch` with a `vX.Y.Z` tag):
1. The GitHub Actions workflow `.github/workflows/publish_to_bcr.yml` is triggered
2. The workflow uploads a deterministic release tarball (`cel-spec-vX.Y.Z.tar.gz`)
   to the GitHub Release and uses these templates to generate a BCR entry
3. A branch is pushed to `cel-expr/bazel-central-registry` and a 1-click link
   to open the BCR pull request is printed in the workflow summary
4. Once merged, the new version becomes available to Bazel users via bzlmod

## Template Variables

The following variables are automatically substituted:
- `{OWNER}`: Repository owner (`cel-expr`)
- `{REPO}`: Repository name (`cel-spec`)
- `{VERSION}`: Version number extracted from the tag (e.g., `0.26.1` from `v0.26.1`)
- `{TAG}`: Full tag name (e.g., `v0.26.1`)

## More Information

- [Publish to BCR documentation](https://github.com/bazel-contrib/publish-to-bcr)
- [BCR documentation](https://bazel.build/external/registry)

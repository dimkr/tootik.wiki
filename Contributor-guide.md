# CI Pipelines

## [build.yml](https://github.com/dimkr/tootik/blob/main/.github/workflows/build.yml)

This pipeline runs static analysis, runs all tests, builds a static executable and uploads it as a build artifact.

## [ci.yml](https://github.com/dimkr/tootik/blob/main/.github/workflows/ci.yml)

This pipeline runs build.yml on every push, to ensure that tootik is not broken. The build artifact can be downloaded for manual testing, if needed.

## [release.yml](https://github.com/dimkr/tootik/blob/main/.github/workflows/release.yml)

This pipeline runs build.yml when a new tag is pushed, creates a GitHub release named after the tag and attaches the static executable.
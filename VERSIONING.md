# Versioning Policy

Voipano SDKs follow Semantic Versioning (SemVer): MAJOR.MINOR.PATCH.

- PATCH: Backward-compatible fixes, including security fixes.
- MINOR: Backward-compatible functionality.
- MAJOR: Breaking changes to the public SDK API or supported behavior.

A breaking change must be clearly described in the release notes.

SDK package versions are independent from the Voipano Public API version.

## Release requirements

- Relevant automated tests must pass.
- Dependency security checks must be reviewed.
- New versions must have an appropriate Git tag.
- Significant changes must be documented in CHANGELOG.md and release notes.
- A Git commit does not necessarily represent a new package release.
- Published package versions must never be silently replaced.

Dependabot pull requests require review before merging.

## Laravel release process

Laravel SDK releases are managed through Git tags.

1. Review compatibility, tests, and dependency security.
2. Update CHANGELOG.md for the new version.
3. Create and push a version tag in the form vMAJOR.MINOR.PATCH.
4. Publish corresponding GitHub release notes.
5. Verify the tagged version is available on Packagist.

Package: voipano/laravel

Compatibility commitments apply to the documented public SDK API.
Runtime and Laravel framework requirements are documented in composer.json.

A future change to supported runtime or framework versions that breaks
existing supported installations requires an explicit compatibility review.

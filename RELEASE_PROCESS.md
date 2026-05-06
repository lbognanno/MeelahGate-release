# Release Process

## About This Repository

This is the public release repository for MeelahGate. It contains compiled executables that are automatically mirrored from the private source repository.

## Automated Release Mirroring

Releases are created automatically through GitHub Actions:

1. **Source**: Private MeelahGate repository
2. **Trigger**: When a version tag is pushed (e.g., `v1.0.0`)
3. **Process**:
   - Source code is compiled into executables
   - Release created in private repository
   - Cleaned release (without internal references) mirrored here
4. **Content**: Executable files only - no source code

## What's Included in Releases

- Windows executable (.exe)
- Packaged as a ZIP file for easy download
- Version information matching the tag

## Version Tags

Releases use semantic versioning:
- `v1.0.0` - Stable release
- `v1.0.0-beta` - Pre-release/beta version
- `v1.0.0-rc1` - Release candidate

## Privacy

Source code remains in the private repository. This public repository contains only the compiled executables for end users to download.

## Downloading

Visit the [Releases](https://github.com/lbognanno/meelahgate-release/releases) page to download the latest version.

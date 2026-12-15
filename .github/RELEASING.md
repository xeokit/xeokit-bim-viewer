# Release Process

Manual GitHub Actions workflow for releasing xeokit-bim-viewer to NPM.

## Quick Steps

1. **Prepare Release**
   - Update the version in `package.json` and `package-lock.json` (`npm version <version> --no-git-tag-version`)
   - Add release notes to the top of `CHANGELOG.md`, under a `# [v<version>](<compare link>)` header
   - Commit and push changes

2. **Trigger Release**
   - Go to **Actions** → **Release** workflow
   - Click **Run workflow**
   - Enter the branch to release from (default: `master`)
   - Click **Run workflow**

## What the Workflow Does

1. Checks out the specified branch (HEAD)
2. Installs dependencies (`npm ci`)
3. Builds the project (`npm run build`)
4. Commits and pushes dist files
5. Publishes to NPM
6. Creates GitHub release with changelog notes

## Release Types

- **Master branch**: Normal release, NPM tag `latest`
- **Other branches**: Pre-release, NPM tag `next`

## Authentication

- **NPM**: [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), no token needed.
  The trusted publisher of `@xeokit/xeokit-bim-viewer` on npmjs.com must point to the
  `xeokit/xeokit-bim-viewer` repository and the `release.yaml` workflow.
- **GitHub**: `GITHUB_TOKEN`, auto-provided by GitHub

## Troubleshooting

- **Build fails**: Verify code builds locally first
- **NPM publish fails**: Check the trusted publisher settings on npmjs.com, then re-run the workflow
- **GitHub release creation fails**: The version is already on NPM, so don't re-run the workflow.
  Create the GitHub release `v<version>` manually

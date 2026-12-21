# Change Log

## [Unreleased]

## [v1.19.2]

- Increase required CLI version to 3.29.1

## [v1.19.1]

- Increase required CLI version to 3.28.3
- Update extension icon to the new Cycode brand logo

## [v1.19.0]

- Bumped `sanitize-html` to version 2.18.1
- Bumped `prettier` to version 3.9.9
- Bumped `cycodelabs/cimon-action` to version 1.0.2
- Fixed vulnerabilities in transitive dependencies: `brace-expansion`, `fast-uri`, `js-yaml`, `serialize-javascript`, `source-map-js`
- Removed transitive `deepmerge` (no longer used by `sanitize-html`)
- Increase minimal VS Code version to 1.95.0 (the extension host must provide Node.js 18+ for the global `fetch` used to download the CLI; VS Code 1.95 ships Node.js 20)
- Bumped `@types/vscode` to version 1.95.0
- Added "diff" scan mode to the Scan view: compare two revisions, or your working directory against one, and scan only the changes (requires Cycode CLI 3.25.0 or later)

## [v1.18.0]

- Bumped `@eslint/js` to version 9.39.5
- Bumped `eslint` to version 9.39.5
- Bumped `@typescript-eslint/parser` to version 8.70.0
- Bumped `@typescript-eslint/eslint-plugin` to version 8.70.0
- Bumped `typescript-eslint` to version 8.70.0
- Bumped `@types/node` to version 26.5.1
- Bumped `mocha` to version 12.0.1
- Bundled `diff2html` locally (v3.4.56) instead of loading it from CDN
- Removed `decompress`
- Removed `@types/decompress`
- Change automatic scanning for untrusted workspaces: Scan On Save is disabled in Restricted Mode
- CLI related settings (`cliPath`, `cliAutoManaged`, `additionalParameters`, `apiUrl`, `appUrl`) can be set only in user settings, not in workspace settings
- Added sanitization of rendered detection details
- Verify downloaded CLI files on macOS before first use
- Reject downloaded macOS CLI archives that contain files not listed in the checksum file
- Replace the macOS CLI only after the new version is extracted and verified, so a failed update keeps the previous CLI
- Increase minimal VS Code version to 1.66.0 (the extension host must provide Node.js 16.9+, VS Code 1.65 and older use Node.js 14). Building the extension requires Node.js 22.12+
- Added unit tests
- Added a 7-day cooldown for new package versions (pnpm `minimumReleaseAge`)
- Fixed swapped ignore by rule/path options
- Removed unused `shelljs`, `@types/shelljs` and `semver`

## [v1.17.6]

- Increase required CLI version to 3.21.0

## [v1.17.5]

- When performing a scan for all scan types, one notification will be shown instead of one per scanner 

## [v1.17.4]

- Increase required CLI version to 3.12.2

## [v1.17.3]

- Increase required CLI version to 3.12.0

## [v1.17.2]

- Increase required CLI version to 3.11.1

## [v1.17.1]

- Remove Sentry integration
- Increase required CLI version to 3.9.3

## [v1.17.0]

- Increase required CLI version to 3.6.0

## [v1.16.0]

- Add detection sorting by line number in addition to severity

## [v1.15.0]

- Add proper support for disabled modules
- Add tree view filtering by severity
- Fix auth required state of status bar

## [v1.14.0]

- Add the "Ignore this violation" button for violation card of SCA
- Add support of `.gitignore` files for a file excluding from scans

## [v1.13.1]

- Improve suggested AI fix rendering in violation cards
- Fix extension state on startup
- Fix Code Actions creation

## [v1.13.0]

- Add AI remediations for IaC and SAST
- Add code highlighting for Violation Cards

## [v1.12.0]

- Add support for Swift Package Manager in SCA
- Increase default sync scans timeout

## [v1.11.2]

- Add support for Theia IDE
- Add auto publishing the extension to the Open VSX Registry
- Fix false positive status bar changes
- Fix CLI output handling

## [v1.11.1]

- Fix CliError parsing

## [v1.11.0]

- Add extension loading screen
- Add toolbar actions: Run All, Expand All, Collapse All, Clear Results
- Rework extension sidebar. Now it vertically splits the screen and always shows the tree view on top
- Rework sidebar views to be more dynamic with proper action states
- Huge code refactoring

## [v1.10.0]

- Add sync flow for Secrets and IaC
- Fix scan on save for individual files

## [v1.9.4]

- Fix empty IaC scan results on Windows
- Fix missed markdown blocks on violation cards
- Fix settings icon appearing outside views of the extension
- Fix scan on save of outside workspace files

## [v1.9.3]

- Rework scan results handling

## [v1.9.2]

- Fix CodeLens updating

## [v1.9.1]

- Integrate Sentry

## [v1.9.0]

- Add SAST support

## [v1.8.0]

- Add "Ignore this violation" for violation card of secrets
- Make CWE and CVE clickable on violation cards
- Leave "Open violation card" as only one quick fix action

## [v1.7.0]

- Add experimental SAST support
- Add code actions to open violation card
- Add policy display name as the title of SAST detections
- Improve UX of violation cards by clarifying fields
- Improve UX of tree view by using relative paths
- Fix "quick fix" duplications

## [v1.6.0]

- Add Infrastructure as Code (IaC) support
- Add Secrets Violation Card
- Add IaC Violation Card
- Add icons for file nodes in the tree view
- Add a full path of file nodes in the tree view

## [v1.5.0]

- Migrate to the new architecture that auto-manages the CLI

## [v1.4.0]

- Add the on-demand scan of an entire project for Secrets

## [v1.3.0]

- Add new SCA flow which decreases execution time

## [v1.2.2]

- Fix detections count in SCA notifications
- Fix work on Windows

## [v1.2.1]

- Disable "SCA Scan on Open" setting
- Disable progress bar for scans on save
- Fix communication with CLI
- Fix quick fix ignore functionality for SCA

## [v1.2.0]

- Add Company Guidelines
- Fix the severity of detected secrets

## [v1.1.0]

- Add Elixir support for SCA

## [v1.0.1]

- Mark SCA as beta
- Remove "play" (start scan) button from filename and violation items in the tree view

## [v1.0.0]

The first stable release with the support of Secrets, SCA, TreeView, Violation Card, and more.

[v1.17.1]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.17.1

[v1.17.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.17.0

[v1.16.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.16.0

[v1.15.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.15.0

[v1.14.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.14.0

[v1.13.1]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.13.1

[v1.13.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.13.0

[v1.12.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.12.0

[v1.11.2]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.11.2

[v1.11.1]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.11.1

[v1.11.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.11.0

[v1.10.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.10.0

[v1.9.4]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.9.4

[v1.9.3]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.9.3

[v1.9.2]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.9.2

[v1.9.1]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.9.1

[v1.9.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.9.0

[v1.8.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.8.0

[v1.7.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.7.0

[v1.6.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.6.0

[v1.5.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.5.0

[v1.4.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.4.0

[v1.3.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.3.0

[v1.2.2]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.2.2

[v1.2.1]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.2.1

[v1.2.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.2.0

[v1.1.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.1.0

[v1.0.1]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.0.1

[v1.0.0]: https://github.com/cycodehq/vscode-extension/releases/tag/v1.0.0

[Unreleased]: https://github.com/cycodehq/vscode-extension/compare/v1.17.1...HEAD

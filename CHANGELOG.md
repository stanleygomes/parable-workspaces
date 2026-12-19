# Change Log

All notable changes to the "parable-workspaces" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [Unreleased]

## [1.9.3] - 2026-12-19

- Merge pull request #45 from stanleygomes/fix/npm-audit
- fix(deps): corrige vulnerabilidades do npm audit
- chore: exclude CHANGELOG.md from prettier
- ci: disable vercel git deployments
- style(editor): add braces to single-line ifs
- Merge pull request #39 from stanleygomes/ci/pin-ubuntu-runner
- Merge pull request #38 from stanleygomes/release/v1.9.2
- ci: pin runners to ubuntu-26.04


## [1.9.2] - 2026-10-19

- Merge pull request #37 from stanleygomes/test/unit-and-e2e-coverage
- docs: describe test mocks, e2e sandbox and coverage gate
- test(e2e): exercise commands and persistence in a sandbox
- test: cover core and infra with unit tests
- fix(test): compile e2e suites so they actually run
- Merge pull request #36 from stanleygomes/fix/security-audit
- Merge pull request #35 from stanleygomes/fix/context-menu-viewport-overflow
- fix(deps): resolve npm audit vulnerabilities and format documentation
- fix(view): prevent context menu from overflowing viewport
- Merge pull request #27 from jeremydavidson/feature/add-test-runners
- fix: skipped artifact uploads under act local runs
- fix: pinned Node typings for the workspace TypeScript project
- fix: typed co-located tests in the IDE via a build tsconfig split
- fix: clarified coverage summary path buckets and e2e metrics
- fix: added brief folder coverage summaries and visible report dirs
- fix: quieted e2e logs and used Extension Host coverage reports
- fix: compiled e2e suites by narrowing TypeScript test excludes
- test: co-located unit tests and published coverage reports
- ci: run unit and e2e tests in the build workflow
- chore: fix CHANGELOG prettier formatting
- chore: add Vitest unit tests and VS Code Mocha e2e runners


## [1.9.0] - 2026-06-30

- docs: update project architecture documentation to reflect refactored directory structure and responsibilities
- chore: update project dependencies in package-lock.json
- refactor: reformat script injection in index.html for improved readability and template consistency
- refactor: improve code formatting for service null-checks and CSS, and add a dependency audit check to CI pipeline
- refactor: standardize module imports and fix code style throughout the project
- refactor: reorganize project directory structure and update import paths
- feat: modularize workspace UI logic and implement controller-based view management
- docs: add JSDoc comment for ViewProvider class to clarify workspace sidebar responsibilities
- feat: add SortWorkspacesService and migrate view filter state management to ViewState
- refactor: improve formatting in DeleteWorkspaceService and document ViewMessageHandler class
- feat: centralize workspace deletion confirmation logic within DeleteWorkspaceService
- chore: rename commands
- refactor: reorganize and clean up CSS structure with modular grouping and updated component styles
- refactor: modularize workspace view provider logic into dedicated message handling, state management, and query classes
- refactor: replace WebviewHelper with HtmlTemplateBuilder to simplify webview content generation
- refactor: relocate WorkspacesViewProvider and remove redundant code comments
- refactor: remove redundant createOpenConfigFile factory and inline command registration
- refactor: restructure UI infrastructure, migrate webview templates, and remove local emoji dataset
- refactor: modularize workspace services and introduce infrastructure layers for editor interaction and state management
- refactor: migrate helper modules to the core directory structure
- refactor: remove legacy test config and add descriptive comments to extension activation logic
- refactor: implement dependency injection container and modularize command registration
- refactor: modularize workspace storage by extracting file system and state management logic into dedicated classes
- chore: remove unused workspace configuration and dependencies, and add .nvmrc specifying Node 24
- chore: remove custom storage path configuration
- refactor: move configuration file opening logic to a dedicated service class
- refactor: remove legacy backup and sync webview services in favor of direct workspace configuration access
- refactor: update import path for WebviewMessage to reflect DTO move
- refactor: extract string replacement logic to StringHelper and add nonce generation to WebviewHelper
- refactor: decouple EmojiHelper from fs module by utilizing FileHelper and removing fallback emojis
- refactor: remove landpage directory and related build artifacts
- docs: update marketplace install instructions and clean up whitespace in documentation
- ci: add ESLint and Prettier checks to build workflow and clean up agent documentation
- refactor: remove test suite and associated documentation
- refactor: replace date-fns with Intl.RelativeTimeFormat in DateHelper and add comprehensive test suite

## [1.7.0] - 2026-05-29

- feat: add configurable workspace storage path and implement dynamic path updates
- Merge pull request #12 from stanleygomes/release/v1.6.0
- Merge branch 'master' into release/v1.6.0
- Merge pull request #11 from stanleygomes/release/v1.5.0
- docs: update readme
- chore(release): v1.5.0

## [1.6.0] - 2026-05-22

- docs: author on readme
- refactor: migrate workspace storage location to user config directory and implement data migration from legacy path
- feat: implement backup and restore functionality with JSON and ZIP export/import services
- Please provide the list of files or the specific changes you would like me to summarize.
- chore: fix prettier
- chore: sort recent opened in quick access by date

## [1.5.0] - 2026-05-17

- fix: hide workspace banner when empty and reformat repository code for consistency
- feat: implement styled emoji and initials badge for workspace items
- feat: add toggleable filter row for workspace management settings
- feat: add option to open workspaces in a new window via context menu
- Merge pull request #10 from stanleygomes/release/v1.4.0

## [1.4.0] - 2026-05-17

- docs: update README with new quick access shortcut, workspace creation commands, and keyboard shortcut table
- feat: replace quick access with global keyboard shortcut and dedicated command for workspace switching
- chore: change extension screenshot
- Merge pull request #9 from stanleygomes/release/v1.3.0

## [1.3.0] - 2026-05-14

- docs: update README with OpenVSX link and replace fire emoji with heart
- docs: add Azure Dev link and remove redundant markdown code blocks in README
- docs: update project description and add emoji to README title
- chore: update project description in package.json
- docs: update extension description in package.json
- chore: bump version to 1.2.0
- chore: update ignore patterns and add build and packaging scripts to package.json
- fix: resolve favicon path by accessing .src property in root layout
- feat: implement customizable workspace text colors and add visual color badges to UI
- feat: implement workspace coloring functionality and decouple workspace edit services
- docs: update product description and metadata to reflect rebranding to Parable Workspaces
- feat: rebrand project to Parable Workspaces, update assets, and replace logo with PNG format
- feat: implement QuickPickService to enable workspace selection via command palette
- feat: add workspace sorting functionality with persistent settings support
- feat: add workspace emoji customization and status bar display
- feat: add SettingsService and persist favorites filter state in global storage
- feat: add favorites filter toggle to workspace view
- feat: add support for favoriting workspaces with UI toggles and priority sorting
- refactor: remove icon and clear name for workspace manager view in package.json
- feat: add banner to prompt saving unsaved workspaces in the UI
- feat: add refresh workspaces command to workspace view menu
- refactor: decompose monolithic WorkspaceService into granular, single-responsibility domain services
- refactor: abstract filesystem operations into FileHelper and update WorkspaceRepository to use it
- feat: add workspace change event emitter and auto-refresh for UI provider with activation on startup
- feat: add NotificationService to prompt saving workspaces and localize UI strings to English
- refactor: remove redundant whitespace in package.json and workspace path display in index.html
- chore: remove sql.js dependency and associated build scripts and type definitions
- refactor: rename codex notes view container and components to workspace manager and remove unused settings class
- refactor: replace workspace backup and sync UI with a list-based export interface
- refactor: remove legacy note management services and repositories in favor of workspace-based architecture
- refactor: migrate project entity to multi-folder workspace model and update repository storage logic
- feat: rebrand project to Parable Workspaces and add workspace management service and repository with cloud sync support
- feat: implement QuickSearchService to enable note searching via command and quick access prefix
- feat: replace date filter chips with a dropdown and update filter layout styling
- feat: migrate import/export functionality to a dedicated Backup & Sync webview panel
- fix: correct path to WebviewMessage type definition
- refactor: encapsulate note serialization logic into a dedicated NoteMapper and extract WebviewMessage interface
- chore: configure Prettier and enforce code style across the repository
- feat: implement webview templating system and update Notes explorer UI
- style: move context menu display property to CSS and clean up select styling
- feat: add primary button to empty notes state to trigger note creation
- refactor: streamline build configuration, update dependencies, and clean up UI elements
- docs: remove installation section from README table of contents
- chore: update tsconfig.json to include source files and exclude unnecessary directories
- chore: rename output package to codex-notes and add compilation step to CI workflows
- feat: redesign landing page with terminal-inspired aesthetic and command-based installation UI
- docs: update screenshot image source path in README
- refactor: removed jebrains plugin code
- chore: link cursor
- docs: update attribution from NazarethLabs to Lumen HQ

## [1.0.0] - 2026-05-13

### Added

- Initial migration from Codex Notes to **Parable Workspaces**.
- Incremental migration infrastructure (Hybrid SQLite/JSON support).
- New `WorkspaceRepository` using VS Code `globalState` for automatic Cloud Sync.
- Commands to save the current folder as a project and list saved projects.
- Full project rebranding (README, Roadmap, CLAUDE.md).

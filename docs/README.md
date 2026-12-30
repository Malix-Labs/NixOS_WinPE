# [@Malix-Labs](https://github.com/Malix-Labs) Own [Repository Template](https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)

After creating a repository from the [@Malix-Labs](https://github.com/Malix-Labs) [repository template](https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template), this file is to be cleared.
It is accessible online at <https://github.com/Malix-Labs/Template#readme>

## Usage

1. [ ] [Create a repository from this template](https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template#creating-a-repository-from-a-template)
2. [ ] Search "`github.com/Malix-Labs/<REPOSITORY>`" and replace all "`<REPOSITORY>`" by the Repository name
3. [ ] Apply [GitHub settings & rulesets](https://github.com/Malix-Labs/Template-Infra) (either via Terranix + OpenTofu or `nix run github:Malix-Labs/Template-Infra -- Malix-Labs/<REPOSITORY>`)

Companion repositories:

- [Malix-Labs/Template-Nix](https://github.com/Malix-Labs/Template-Nix): reusable `flake-parts` formatting, linting, and devShell defaults
- [Malix-Labs/Template-Infra](https://github.com/Malix-Labs/Template-Infra): reusable Terranix + OpenTofu modules and single-repo bootstrapper for GitHub settings and rulesets
- [Malix-Labs/remplate](https://github.com/Malix-Labs/remplate): single-root Git template syncing CLI & reusable GitHub Workflow

## Features

### Branching

Inspired by [Trunk-Based Development](https://trunkbaseddevelopment.com/) / [GitHub Flow](https://docs.github.com/get-started/using-github/github-flow)

- **Default (`main`/`master`)**: the single source of truth, fully protected
- **Issues (`issue/*`)**: short-lived branches for individual issues
- **Archives (`archive/**/*`)**: branches for archival purposes
- **Releases (`release/*`)**: branches for preparing a release
	- **Releases' Issues (`release/*/issue/*`)**: issue work scoped under a specific release
	- **Releases' Archives (`release/*/archive/**/*`)**: archival work scoped under a specific release

### Tags

Optimized for [Continuous Deployment (CD)](https://wikipedia.org/wiki/Continuous_deployment)

The default branch (`main`/`master`) must always be deployable.

Using [Semantic Versioning (SemVer)](https://semver.org/) _(current: [v2](https://semver.org/spec/v2.0.0.html))_:

- **Versioned projects** (CLIs, libraries, APIs, reusable actions): set `templateNix.release.enable = true;` in `flake.nix` to enable automated SemVer bumps, `CHANGELOG.md` updates, tags, and releases (via `cocogitto` + `git-cliff` + `CIX#release`).
- **Unversioned projects** (websites, web apps, standalone documentation): keep the default (`templateNix.release.enable = false`) and deploy directly from the default branch without tags or releases.

Non-SemVer Tags are not encouraged (at least not for long-lived purposes) but allowed

### GitHub Releases

For versioned projects, each SemVer Tag on the default branch is published as a GitHub Release with release notes generated from `CHANGELOG.md` via `git-cliff`.

Because GitHub suppresses downstream `push` workflows for tags pushed with `GITHUB_TOKEN`, repos that trigger deployments or publishes on `v*` tags have two options with `CIX/.github/workflows/release.yml`:

- **Option A (GitHub App token, recommended):** pass `with.environment` (containing `APP_ID`, `CLIENT_ID`, `USER_ID` variables and `PRIVATE_KEY` secret) and `secrets: inherit` so tag pushes fire `on: push: tags: ['v*']` workflows natively.
- **Option B (no GitHub App):** chain downstream `workflow_call` jobs off `release.yml`'s `released` and `tag` outputs (`needs: release`, `if: needs.release.outputs.released == 'true'`).

### Deployments

Optimized for [Continuous Deployment (CD)](https://wikipedia.org/wiki/Continuous_deployment)

Each GitHub Release is meant to be deployed

Deployments are meant to be executed from a pipeline (preferably GitHub Workflow) triggered by the GitHub Deployments

### [Rulesets](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets)

Managed declaratively via [Malix-Labs/Template-Infra](https://github.com/Malix-Labs/Template-Infra):

| Type | Name | Status | Bypass | Targets | Rules |
| --- | --- | --- | --- | --- | --- |
| Branch | Archives | Active | <ul><li>Repository admin _(Role)_ - Always allow</li><li>Maintainer _(Role)_ - Always allow</li><li>Dependabot _(App • github)_ - Always allow _(opt-in)_</li></ul> | <ul><li>+ `archive/**/*`</li><li>+ `release/*/archive/**/*`</li></ul> | <ul><li>Restrict updates</li><li>Restrict deletions</li><li>Block force pushes</li></ul> |
| Branch | Issues | Active | <ul><li>Repository admin _(Role)_ - Always allow</li><li>Maintainer _(Role)_ - Always allow</li><li>Dependabot _(App • github)_ - Always allow _(opt-in)_</li></ul> | <ul><li>+ `issue/*`</li><li>+ `release/*/issue/*`</li></ul> | <ul><li>Restrict creations</li><li>Restrict deletions</li><li>Block force pushes</li></ul> |
| Branch | Production - Constructive | Active | <ul><li>Repository admin _(Role)_ - Always allow</li><li>Maintainer _(Role)_ - Allow for pull requests only</li><li>Dependabot _(App • github)_ - Always allow _(opt-in)_</li></ul> | <ul><li>+ Default</li><li>+ `release/*`</li></ul> | <ul><li>Restrict creations</li><li>Require signed commits</li><li>Require a pull request before merging<ul><li>Required approvals: 0</li><li>Dismiss stale pull request approvals when new commits are pushed</li><li>Require review from Code Owners</li><li>Require approval of the most recent reviewable push</li><li>Require conversation resolution before merging</li></ul></li><li>Require code scanning results<ul><li>CodeQL - High or higher - Errors</li></ul></li></ul> |
| Branch | Production - Destructive | Active | <ul><li>Repository admin _(Role)_ - Always allow</li></ul> | <ul><li>+ Default</li><li>+ `release/*`</li></ul> | <ul><li>Restrict deletions</li><li>Block force pushes</li></ul> |
| Tag | Semantic Versioning - Constructive | Active | <ul><li>Repository admin _(Role)_</li><li>Maintainer _(Role)_</li><li>Dependabot _(App • github)_ _(opt-in)_</li></ul> | <ul><li>+ `v[0-9]*`</li></ul> | <ul><li>Restrict creations</li><li>Restrict updates</li><li>Require signatures</li></ul> |
| Tag | Semantic Versioning - Destructive | Active | <ul><li>Repository admin _(Role)_</li></ul> | <ul><li>+ `v[0-9]*`</li></ul> | <ul><li>Restrict deletions</li><li>Block force pushes</li></ul> |

### [GitHub Issue Types](https://docs.github.com/issues/tracking-your-work-with-issues/using-issues/managing-issue-types-in-an-organization)

Configured at the account/organization level:

| Name | Description | Color |
| --- | --- | --- |
| Bug | Undesirable Behavior | Orange |
| Feature | New Functionality | Green |
| Update | | Yellow |
| Enhancement | Work on Existing Functionality | Blue |
| Deprecation | | Red |

### GitHub Issue Fields

Configured at the account/organization level (Public, Single Select, pinned to all issue types):

| Field | Options |
| --- | --- |
| Effort | Extreme, Hard, Medium, Easy, Trivial |
| Priority | Urgent, High, Medium, Low, Minor |

### [GitHub Milestones](https://docs.github.com/issues/using-labels-and-milestones-to-track-work/creating-and-editing-milestones-for-issues-and-pull-requests)

- "v1.0.0"

### [GitHub Issue and Pull Request Template](https://docs.github.com/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)

### [GitHub Project Template](https://docs.github.com/issues/planning-and-tracking-with-projects/managing-your-project/managing-project-templates-in-your-organization#copying-a-project-as-a-template)

The best starting [GitHub project template](https://docs.github.com/issues/planning-and-tracking-with-projects/managing-your-project/managing-project-templates-in-your-organization#copying-a-project-as-a-template) for any project scale

### [GitHub Discussions Sections & Categories](https://docs.github.com/discussions/managing-discussions-for-your-community/managing-categories-for-discussions)

#### Sections

| Name | Emoji | Categories |
| --- | --- | --- |
| Development | 🧑‍💻 | None |
| Usage | ✔️ | None |

#### Categories

| Name | Emoji | Description | Format | Section |
| --- | --- | --- | --- | --- |
| Announcements | 📣 | | Announcement | None |
| General | 💬 | | Open-ended discussion | None |
| Questions | ❔ | | Question / Answer | None |
| Poll | 🗳️ | | Poll | None |

### [GitHub Discussion Category Form](https://docs.github.com/discussions/managing-discussions-for-your-community/creating-discussion-category-forms)

### GitHub Actions

- **CI (`build.yml`, `check.yml`, `hestia-gc.yml`)**: Nix build, flake checks, and cache GC via [Malix-Labs/CIX](https://github.com/Malix-Labs/CIX)
- **Template Sync (`remplate.yml`)**: Daily upstream template sync via [Malix-Labs/remplate](https://github.com/Malix-Labs/remplate)

Planned:

- On issue create:
	- [ ] [Create a branch named as the issue ID and link it to the created issue](https://docs.github.com/issues/tracking-your-work-with-issues/creating-a-branch-for-an-issue)
		- On first commit push to this branch:
			- [ ] Create a [draft pull request](https://docs.github.com/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review) to the [parent issue](https://docs.github.com/issues/managing-your-tasks-with-tasklists/about-tasklists#about-tasklists-and-issue-hierarchy:~:text=You%20can%20create-,parent,-and%20child%20relationships) if any, else `main`
- On push to `main`:
	- [ ] Create a [draft release](https://docs.github.com/repositories/releasing-projects-on-github/managing-releases-in-a-repository#:~:text=release%20later%2C%20click-,Save%20draft,-.%20You%20can%20then) with a tag annotated with the latest semver tag incremented by one patch

### GitHub Files

Fully featured with GitHub community health and configuration files (account/org-wide defaults can be hosted in a `.github` repository such as [Malix-Labs/.github](https://github.com/Malix-Labs/.github)).

### GitHub Settings

Managed declaratively via [Malix-Labs/Template-Infra](https://github.com/Malix-Labs/Template-Infra) (non-default settings applied on top of GitHub's defaults):

- **Features**: Discussions enabled, Wiki disabled
- **Pull Requests**: Merge commit title `PR_TITLE` with blank body, auto-merge enabled, always suggest updating PR branches, automatically delete head branches
- **Security**: Vulnerability alerts (Dependabot alerts) enabled

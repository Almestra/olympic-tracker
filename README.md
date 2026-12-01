# Olympic Participation Tracker

## Context

The **Olympic Participation Tracker** is an application designed to record and analyze countries' participation in the Olympic Games. It provides statistics on medals obtained by each country, helping users gain insights into historical performance. Although the application is currently in its early development stages, we aim to create a robust and user-friendly tool for Olympic enthusiasts.

## Technical Context

The application is built using **Angular 20.3** and relies on **npm** for package management. Angular offers a powerful framework for creating dynamic web applications, and npm simplifies the process of managing dependencies and scripts.

Summary:

- **NodeJS**: Tested with version 26.13.1
- **NPM**: Tested with version 11.20.0
- **NGINX**: Tested with version 1.30.8

## Getting Started

### Install dependencies

Run `npm i` in local development to install NodeJS dependencies. If you are installing the app on a CI environment prefer to use `npm ci`. you can also change npm cache directory to your working directory as following

```bash
npm ci --cache .npm --prefer-offline
```

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

### Build

Run `npm run build` to build the project. The build artifacts will be stored in the `dist/` directory.

### Test

To run tests and ensure the application's functionality, use the following command:

```bash
npm test
```

Our test suite covers critical components, ensuring stability and reliability.

The CI runs the tests with a script, which also works locally (Chrome is required):

```bash
./run-tests.sh
```

It detects the project type, installs the npm packages if they are missing, runs the tests and copies the JUnit reports to `test-results/`. Exit codes: `0` tests passed, `1` tests failed or no report, `2` unknown project type, `3` missing dependency.

### Packaging

To package the application for distribution, run:

```bash
npm pack
```

This will create a distributable package containing the compiled code and necessary assets.

### Deploy on nginx

The Docker image builds the application and serves it on nginx, with the config located in the `nginx` folder. This one configures the root application folder in the `/app` folder. To start it on `http://localhost`:

```bash
docker compose up -d
```

Add `--build` to take a change into account. Each version is also published on the GitHub Container Registry:

```bash
docker run --rm -p 80:80 ghcr.io/almestra/olympic-tracker:1.0.0
```

To deploy on another nginx server, build the app and copy the content of `dist/olympic-games-starter/browser` to its root folder.

### Publishing to GitLab Registry

To publish the application to a GitLab registry, follow these steps:

1. **Change Application Scope**:
   - Change the application scope for your new gitlab group. For example, if your repository url is `https://gitlab.com/your-gitlab-group-slug/olympic-games-starter` change the application name to `@your-gitlab-group-slug/olympic-games-starter`
   ```json
   {
      "name": "@your-gitlab-group-slug/olympic-games-starter",
      ...
   }
   ```
2. To publish, you need to create a file named `.npmrc` with the following content :

   ```ini
   @your-gitlab-group-slug:registry=https://gitlab.com/api/v4/projects/${GITLAB_PROJECT_ID}/packages/npm/
   //gitlab.com/api/v4/projects/${GITLAB_PROJECT_ID}/packages/npm/:_authToken="${GITLAB_TOKEN}"
   ```

3. **Set Environment Variables**:
   - Ensure that the following environment variables are specified:
     - `GITLAB_PROJECT_ID`: The ID of your GitLab project.
     - `GITLAB_TOKEN`: Your GitLab deploy token.
4. **Execute the Publish Command**:
   ```bash
   npm publish
   ```
   This will publish the package to your GitLab registry.

## Continuous Integration

`.github/workflows/ci.yml` is the same file in this repository and in [workshop-organizer-api](https://github.com/Almestra/workshop-organizer-api): it finds out the project type from the files present.

| Job | Runs on | What it does |
| --- | --- | --- |
| Commit messages | pull requests | checks the message of each commit with commitlint |
| Test | pull requests, `main` | runs `run-tests.sh` and publishes the JUnit reports (artifact and job summary) |
| Build | pull requests, `main` | builds the Docker image; on `main`, publishes it as `main-<short SHA>` |
| Release | `main` | works out the next version with semantic-release and publishes it |
| Release image | `main`, after a release | builds the image from the release tag and publishes it as `1.2.3` and `latest` |

### Versions of the GitHub Actions

The workflow refers to the actions by their major tag (`actions/checkout@v7`): it stays readable, and fixes arrive without any change here.

A tag can be moved, though. In March 2025, the tags of `tj-actions/changed-files` were redirected to code that printed CI secrets in the logs (CVE-2025-30066). The risk is accepted here: the repository stores no secret, and each job only gets the rights it needs, for the duration of the run.

In a company, the code would be locked. GitHub recommends a [lockfile](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles), generated by `gh actions-lock`. Without it, an action can be pinned to a full commit SHA:

```yaml
uses: mikepenz/action-junit-report@a16be3a69023e9bd7e748ede768b3282ea7b30ce # v6.7.1
```

To find the SHA of a version:

```shell
gh api repos/mikepenz/action-junit-report/commits/v6.7.1 --jq .sha
# or, without gh (for an annotated tag, take the line ending with ^{}):
git ls-remote https://github.com/mikepenz/action-junit-report "v6.7.1*"
```

## Versions and Releases

Commits follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), and the CI checks their messages. To check them before each commit too, turn on the hook, once per clone: `git config core.hooksPath .githooks`. Pull requests are merged with "Rebase and merge", so their commits land on `main` as they are. The commits since the last tag decide the next version:

| Commit | Rule type | Next version |
| --- | --- | --- |
| `build:` | custom | patch |
| `fix:`, `perf:` | default | patch |
| `revert:` with `This reverts commit <sha>.` | default | patch |
| `feat:` | default | minor |
| Other types, such as `ci:`, `docs:` and `refactor:` | none | no release |

Whatever its type, a commit with `!` after the type or a `BREAKING CHANGE:` footer makes a major version. This default rule is repeated in `.releaserc.yml`: otherwise the custom `build` rule would win, and a breaking build change would only be a patch.

The release job then updates `package.json`, `package-lock.json` and `CHANGELOG.md`, commits them, adds the Git tag `v1.2.3` and publishes the GitHub release. Its settings are in `.releaserc.yml`.

Its tools are downloaded with `npx`: only their major version is fixed, and the versions published less than seven days ago are ignored. Adding them to `package.json` would freeze them all, but also add about 400 packages to each test and each image build.

## Known Limitations

These versions come with the application. They are kept on purpose: the goal was to package it and automate its delivery, not to change it.

| Component | Status in December 2026 |
| --- | --- |
| Angular 20.3.7 | long-term support ended on 28 November 2026; known vulnerabilities, some of them high, are fixed in later 20.3 versions |
| Karma 6.4 | deprecated by its authors |
| npm packages | `npm audit` reports other vulnerabilities, in development tools that are not shipped in the image |

The CI builds the Docker image without a cache: all the npm packages are downloaded each time.

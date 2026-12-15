---
Title: Testing GitHub Actions Workflows Locally: A Step-by-Step Guide with act
Date: 2026-05-08 22:45
Modified: 2026-12-15 22:45
Category: Geliştirme Araçları
Tags: github actions, act, docker, devops, git
Slug: github-actions-yerelde-test-etme-act
Authors: yuceltoluyag
Summary: Test your GitHub Actions workflows without committing and pushing for every change. Learn how to run GitHub Actions locally on Docker with act, choose runners, manage secrets, and apply the process to a real Pelican project.
Image: images/github-actions-yerelde-test-etme-act-lg.webp
Lang: en
toot: https://mastodon.social/@yuceltoluyag/116592318710524886
bluesky: https://bsky.app/profile/did:plc:lu4xdq66ovwpakyavsmdvqbc/post/3mm3giuby3s2v
Status: published
---


When preparing a GitHub Actions workflow or changing an existing YAML file, do we have to commit every time and wait for GitHub to show the result?

Sometimes it really feels that way. A small YAML error, a misspelled command, or a missing dependency causes the workflow to fail. Then another commit, another push, more waiting... Before long, Git history is filled with messages such as `test`, `test-2`, `fix-workflow`, and `please-work`.

There is a way to reduce this cycle: **[nektos/act](https://github.com/nektos/act){: target="_blank" rel="noopener noreferrer"}**.

`act` is an open-source tool that lets us run GitHub Actions workflows on our local computer. It creates runner containers through Docker and executes the workflow steps in that environment. This lets us perform an important test before sending every small change to GitHub.

This guide covers the basics, from installing `act` and selecting a runner to using secrets and running a specific job. In the final section, I show how I tested my Pelican-based blog's GitHub Pages workflow on Arch Linux.

## What is `act`, and how does it work?

`act` reads the GitHub Actions YAML files in the `.github/workflows` directory to identify the workflows and jobs to run. It then prepares the required containers through the Docker API and executes the relevant steps.

An important detail is that `act` does not reproduce the environment used by GitHub Actions exactly on your computer. GitHub-hosted runners operate on virtual machines, while `act` mostly relies on Docker containers.

In other words, the goal is not to recreate all of GitHub's infrastructure locally; it is to quickly test a significant part of a workflow and catch errors earlier.

For example, if a workflow contains steps such as:

- Installing Python or Node.js,
- Installing dependencies,
- Running test commands,
- Building the project,
- Checking files and configuration

you can test them locally before pushing to GitHub.

## Before you begin: Docker is required

To use `act` on Linux, you need Docker Engine. Having only the Docker command-line tool installed is not enough; you also need access to a running Docker daemon.

If you have not yet installed Docker on Arch Linux, take a look at my [Arch Linux Docker Installation](/en/arch-linux-docker-kurulumu/) guide.

Check whether Docker is running with this command:

```bash
docker info
```

If the command also displays information about the Docker server, a connection has been established. If only client information is displayed or you receive a daemon connection error, check the Docker service and access permissions first.

!!! warning "Caution! Docker socket and user permissions"
    Access to the Docker daemon socket can provide extensive privileges in most installations. Adding a user directly to the `docker` group should therefore not be treated as an ordinary permission adjustment. First check that Docker is actually running, that the correct Docker context is selected, and that the socket in use is accessible.

## Installing act

The installation method varies by operating system. If you use Arch Linux, `act` is available in the official repositories.

### Arch Linux

```bash
sudo pacman -S act
```

After installation, you can check the version:

```bash
act --version
```

In my installation, the version provided by the package manager was `0.2.99`.

### macOS and Windows

On macOS, you can use Homebrew; on Windows, package managers such as WinGet and Chocolatey are available. For current installation options, check the [official act installation documentation](https://nektosact.com/installation/index.html){: target="_blank" rel="noopener noreferrer"}.

## First run: Getting to know `act`

After installation and confirming the Docker connection, navigate to your project's root directory:

```bash
cd /workfolder/your-project
```

Then run:

```bash
act
```

If you do not specify an event, `act` runs the `push` event by default. In other words, it attempts to execute the workflows and appropriate jobs associated with that event.

On the first run, you are asked to select the runner image to use. This choice matters because the tools included in the image, its size, and its preparation time directly affect the experience.

### Runner images: Large, Medium, and Micro

`act` offers different Docker image options for GitHub-hosted runner labels. Generally, you will encounter three sizes:

| Option | Image | Purpose |
|---|---|---|
| Micro | `node:16-buster-slim` | Very basic and limited tasks |
| Medium | `catthehacker/ubuntu:act-latest` | Everyday workflow tests |
| Large | `catthehacker/ubuntu:full-latest` | Tasks requiring a broader set of tools and dependencies |

The contents and sizes of these images can change over time. Therefore, do not treat fixed download or disk-space figures you encounter online as exact values.

**Micro** is a fairly limited image. You may need to install the tools your workflow requires yourself.

**Medium** is a more balanced option for everyday use. However, do not assume that every tool available on a GitHub-hosted runner is already included in this image.

**Large** provides a more comprehensive environment. In return, it may require more disk space and download time.

My recommendation is to start with Medium. If your workflow needs a missing system tool or a custom dependency, you can adjust the image selection and installation steps accordingly.

### Selecting the runner image from the command line

If you do not want to select an image every time you run it, use the `-P` parameter:

```bash
act -P ubuntu-latest=catthehacker/ubuntu:act-latest
```

Here, `ubuntu-latest` is the `runs-on` value in your workflow file. The value on the right specifies the Docker image to use for that platform.

If your workflow contains different runner labels, you may need to define an appropriate image for each platform.

## Selecting workflows and jobs

Large projects can contain multiple workflows and jobs. Running all of them every time causes unnecessary time loss and greater resource consumption.

`act` lets you run a specific event, workflow, or job.

### Viewing the workflow list

To see the workflows and job IDs in your project, run:

```bash
act --list
```

Short form:

```bash
act -l
```

This command lets you see the workflow files and the events that trigger them.

### Running a specific event

For example, to run only workflows associated with the `push` event:

```bash
act push
```

To test a pull request event:

```bash
act pull_request
```

For manually triggered workflows:

```bash
act workflow_dispatch
```

`act` uses the event type to determine which workflows to run.

### Running a specific workflow file

If your project has multiple workflows, you can select a file directly with the `-W` parameter:

```bash
act push -W .github/workflows/build.yml
```

This lets you test only the specified file without running the other workflow files.

### Running a specific job

Sometimes you want to test only one job rather than the entire workflow.

For example, if the job ID is `build`:

```bash
act -j build
```

Here, `build` is the job ID defined under the `jobs` section in the YAML file. Do not confuse it with the descriptive title displayed in the `name` field.

You can also combine workflow and job selection:

```bash
act workflow_dispatch \
  -W .github/workflows/pelican.yml \
  -j deploy
```

This command runs only the `deploy` job in the specified workflow file through the manual trigger event.

## Using secrets and variables locally

If you use sensitive information such as API keys, access tokens, or passwords in GitHub Actions, it is generally supplied through GitHub Secrets.

When you run `act` on your local computer, it cannot automatically retrieve secret values from your GitHub account. You must supply the required values locally.

### Creating a `.secrets` file

You can create a file named `.secrets` in your project's root directory:

```env
MY_TOKEN=example-test-token
API_KEY=example-api-key
```

Then run:

```bash
act --secret-file .secrets
```

This allows expressions such as `${{ secrets.MY_TOKEN }}` in GitHub Actions to resolve during local testing.

However, there is an important security detail: whenever possible, use dummy or restricted test values instead of real production keys.

Add `.secrets` to `.gitignore` so you do not send it to the Git repository:

```gitignore
.secrets
```

!!! warning "Caution! Do not send the secrets file to Git"
    The `.secrets` file may contain sensitive information. You must ensure it is listed in `.gitignore` and was not accidentally committed. If a real key is accidentally pushed to the repository, deleting the file is not enough; you must revoke and replace the affected key.

### Providing a secret from the command line

You can also use the `-s` parameter for a single value:

```bash
act -s MY_TOKEN=example-test-token
```

You can also use `act -s MY_TOKEN` to use the value of an environment variable or enter it securely through the terminal.

Writing sensitive values directly on the command line can add them to the shell history. For this reason, avoid using real secret values openly on the command line.

### Repository variables

To provide repository variables used in GitHub Actions in the `${{ vars.MY_VARIABLE }}` format locally, use the `--var` or `--var-file` options:

```bash
act --var MY_VARIABLE=example-value
```

To load them from a file:

```bash
act --var-file .vars
```

The format of this file is a key-value structure similar to `.env`.

## Setting default options with `.actrc`

If you do not want to type long commands every time, you can keep your `act` settings in an `.actrc` file.

The user-level configuration file on Linux is:

```text
~/.actrc
```

For example:

```text
-P ubuntu-latest=catthehacker/ubuntu:act-latest
```

After this, when you run the `act` command, this runner image can be used by default.

Each option in `.actrc` occupies a separate line. Options provided on the command line can also override the defaults in the configuration file.

!!! warning "Be careful with project-level .actrc files"
    A `.actrc` file in a project root may contain options that can access sensitive resources if it comes from an untrusted repository. In current `act` releases, applying risky options from project configuration requires explicit approval with `--trust-project-actrc`. Do not trust an unfamiliar project's `.actrc` file without reviewing it.

## Debugging: Why is the workflow failing?

When you run `act`, if a step fails, first determine which job and step it stopped at. The error message in the output usually shows where the problem is.

To get more detailed output, use the `-v` parameter:

```bash
act -v
```

If you only want to validate the workflow structure and check it without starting containers:

```bash
act --validate
```

or:

```bash
act -n
```

`--validate` performs a check that validates workflow files, while `-n` indicates dry-run mode. Neither proves that the actual job steps ran successfully.

### If a Docker connection cannot be established

If you receive an error such as:

```text
Couldn't get a valid docker connection
```

first check the Docker daemon connection:

```bash
docker info
```

To see the Docker context:

```bash
docker context show
```

If Docker Engine is not running, inspect the service status. The Docker service running alone is not enough; the user you are using must be able to access the correct Docker socket.

Environment variables such as `DOCKER_HOST` or different Docker contexts can also affect where the connection is routed.

Instead of making random permission changes before solving the problem, determine which Docker daemon you are trying to connect to.

## Testing on a real project: Running my Pelican blog with `act`

Theoretical examples are nice, but we understand a tool's real value when we test it on our own project.

I also tested the GitHub Actions workflow for my Pelican-based blog, which runs on Arch Linux, with `act`.

The relevant workflow file in my project is:

```text
.github/workflows/pelican.yml
```

The purpose of this workflow is to prepare the Python environment, install dependencies, install the required language packages, and build the site with Pelican. In the final stage, it prepares an artifact for GitHub Pages and publishes the site.

First, I checked the workflow list visible to `act`:

```bash
act --list
```

Then I ran only the `deploy` job from the `pelican.yml` file.

### The command I used

```bash
act workflow_dispatch \
  -W .github/workflows/pelican.yml \
  -j deploy \
  -P ubuntu-latest=catthehacker/ubuntu:act-latest
```

The parameters in the command perform the following tasks:

- `workflow_dispatch`: Selects the manual trigger event.
- `-W .github/workflows/pelican.yml`: Specifies the workflow file to run.
- `-j deploy`: Runs only the `deploy` job.
- `-P ubuntu-latest=...`: Specifies the Docker image to use instead of GitHub's `ubuntu-latest` runner label.

I used the Medium-class `catthehacker/ubuntu:act-latest` image.

### Which steps did the workflow go through?

The following steps completed successfully during the local test:

1. **Checkout:** Project files were transferred to the working environment.
2. **Setup Python:** The Python 3.12 environment was prepared.
3. **Install dependencies:** Python dependencies from `requirements.txt` were installed.
4. **Install language packs:** Turkish and English language packages were installed.
5. **Inject Turkish language files:** Turkish language files for Docutils were copied into the relevant Python package directory.
6. **Build site:** Turkish and English site outputs were generated with Pelican.

The final step was particularly important because I wanted to see not only that the YAML file could be read but that the actual content also passed through the build process.

### Build result

In the test output, Pelican processed the following content:

| Language | Articles | Drafts | Pages |
|---|---:|---:|---:|
| Turkish | 126 | 0 | 4 |
| English | 125 | 1 | 4 |

These are the actual build results I saw in the terminal during the local test.

At the end, `act` gave this message:

```text
Job succeeded
```

In other words, checkout, Python setup, dependencies, language packages, and the Pelican build were completed successfully in the local environment.

### Why did I skip the GitHub Pages deployment?

There is a small but important detail here.

The workflow's final two steps upload and deploy the artifact for GitHub Pages:

```yaml
- name: Upload Pages artifact
  uses: actions/upload-pages-artifact@v5
  with:
    path: output
    include-hidden-files: true

- name: Deploy to GitHub Pages
  id: deployment
  uses: actions/deploy-pages@v5
```

These steps require GitHub's own runtime environment and OIDC authorization mechanism. Because `act` does not provide GitHub's OIDC token service during a local run, the deployment step can fail with an `ACTIONS_ID_TOKEN_REQUEST_URL` error.

My solution was to skip these two steps during the local test.

During a local run, `act` provides the `ACT` environment variable. We can use this variable to add conditions to workflow steps:

```yaml
- name: Upload Pages artifact
  if: ${{ !env.ACT }}
  uses: actions/upload-pages-artifact@v5
  with:
    path: output
    include-hidden-files: true

- name: Deploy to GitHub Pages
  if: ${{ !env.ACT }}
  id: deployment
  uses: actions/deploy-pages@v5
```

Thus, these two steps are skipped when running with `act`; when a real workflow runs on GitHub Actions, the `ACT` variable is absent, so the normal deployment flow continues.

!!! note "A local test is not the same as a real deployment"
    In this test, I validated the Pelican build and the workflow's preparation steps. I did not test GitHub Pages artifact upload, OIDC authorization, or live deployment locally. A successful `act` test does not mean that deployment on GitHub will definitely succeed.

This experience showed me that `act` is particularly useful for checking steps such as building, installing dependencies, and testing before sending them to GitHub. However, when GitHub-specific services and permissions come into play, additional validation in the real environment is necessary.

## Differences between act and GitHub Actions

Although `act` and GitHub Actions use the same workflow files as their basis, their environments and capabilities are not exactly the same.

| Feature | act | GitHub Actions |
|---|---|---|
| Runtime environment | Usually Docker containers | GitHub-hosted or self-hosted runner |
| Feedback | Local terminal output | GitHub Actions interface |
| Commit/push requirement | Not needed for local testing | Depends on how the workflow is triggered |
| Resource usage | Resources of the local computer | Runner resources |
| GitHub services | Some features may be limited or behave differently | Integrated with the GitHub platform |
| OIDC and deployment | The token service in the GitHub environment is unavailable locally | Supported with appropriate permissions |

Based on this table, it would be incorrect to give `act` an accuracy rate as a percentage. Compatibility depends on the actions used by the workflow, service containers, permissions, and the runner environment.

`act` is not an alternative to GitHub Actions; it is a complementary tool that shortens the feedback cycle during development.

## Conclusion: You do not have to commit for every small change

When using GitHub Actions, having to commit and push after every change can unnecessarily prolong the development process.

With `act`, you can run a significant part of your workflows in a local Docker environment and identify missing dependencies or command errors before sending them to GitHub.

In my test on my Pelican blog, Python setup, dependency installation, language packages, and the site build were completed successfully. I excluded GitHub Pages deployment from the local test because of its OIDC requirement.

In short, `act` is one of the useful tools to keep on hand when developing GitHub Actions. You only need to understand the limits of local testing and remember to validate GitHub-specific steps in the real environment.

## Related articles

- [GitHub Commit Guide](/en/github-commit-atma-rehberi/)
- [Arch Linux Docker Installation](/en/arch-linux-docker-kurulumu/)
- [Creating a Git SSH Key](/en/git-ssh-key-olusturma/)

## Sources

- [nektos/act GitHub repository](https://github.com/nektos/act){: target="_blank" rel="noopener noreferrer"}
- [Official act installation documentation](https://nektosact.com/installation/index.html){: target="_blank" rel="noopener noreferrer"}
- [act usage guide](https://nektosact.com/usage/index.html){: target="_blank" rel="noopener noreferrer"}
- [act runner images documentation](https://nektosact.com/usage/runners.html){: target="_blank" rel="noopener noreferrer"}
- [catthehacker Docker images](https://github.com/catthehacker/docker_images){: target="_blank" rel="noopener noreferrer"}

[^1]: `act` is an open-source local GitHub Actions runner developed by nektos. You can access the project's source code [on GitHub](https://github.com/nektos/act){: target="_blank" rel="noopener noreferrer"}.

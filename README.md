# LyreLabs workspace

This repository pins a set of compatible revisions of the LyreLabs applications, packs, examples and documentation. Each directory is a separate Git repository. The relative submodule URLs use the same GitHub organization and transport as the parent checkout.

**Version 1.0.0** · [Install all applications from LyreLabs](https://github.com/lyrelabs-app/lyrelabs#install-all-applications)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="showcase/project-gallery-dark.png">
  <img src="showcase/project-gallery-light.png" alt="LyreLabs project gallery with starter projects for the installed applications">
</picture>

## Clone and build for development

Use a GitHub account with read access to the parent and all 19 submodules. Install Node.js 24 or newer, npm, tar and unzip.

```sh
git clone --recurse-submodules git@github.com:lyrelabs-app/lyrelabs-monorepo.git
cd lyrelabs-monorepo/lyrelabs
npm ci
npm run sync-packs
npm run build:full
```

For an existing clone, run `git submodule update --init --recursive` from the parent directory. Keep the directory names unchanged. The application lockfiles and pack profiles resolve local dependencies by these names.

## Repositories

| Repository | Responsibility |
| --- | --- |
| [lyrelabs](https://github.com/lyrelabs-app/lyrelabs) | Combined workbench and cross-application tests |
| [core](https://github.com/lyrelabs-app/core) | Shared workspace, Flow engine, SDK and build tools |
| [cadlyre](https://github.com/lyrelabs-app/cadlyre) | Parametric design and geometry |
| [circlyre](https://github.com/lyrelabs-app/circlyre) | Circuit design and numerical modelling |
| [codelyre](https://github.com/lyrelabs-app/codelyre) | Programming, notebooks and debugging |
| [data](https://github.com/lyrelabs-app/data) | Datasets and annotation |
| [explyre](https://github.com/lyrelabs-app/explyre) | Behavioural experiments |
| [mlyre](https://github.com/lyrelabs-app/mlyre) | Machine learning and evaluation |
| [scilyre](https://github.com/lyrelabs-app/scilyre) | Scientific viewers and analysis |
| [simlyre](https://github.com/lyrelabs-app/simlyre) | Simulation, physics and robotics |
| [texlyre](https://github.com/lyrelabs-app/texlyre) | Collaborative writing and typesetting |
| [ide-extension_puter-everything](https://github.com/lyrelabs-app/ide-extension_puter-everything) | Additional IDE editors and viewers |
| [chelys](https://github.com/lyrelabs-app/chelys) | Desktop and headless service host |
| [infrastructure](https://github.com/lyrelabs-app/infrastructure) | Shared collaboration servers and application backends |
| [upptime](https://github.com/lyrelabs-app/upptime) | Availability checks and service status |
| [chelys-recipes](https://github.com/lyrelabs-app/chelys-recipes) | Chelys services and execution recipes |
| [examples](https://github.com/lyrelabs-app/examples) | Versioned projects, datasets and source files |
| [lyrelabs-python](https://github.com/lyrelabs-app/lyrelabs-python) | Python metrics and task output client |
| [lyrelabs.github.io](https://github.com/lyrelabs-app/lyrelabs.github.io) | Documentation and offline guides |

## Update the workspace

Commit or stash local changes inside each affected repository first. To follow the revisions selected by the team, run these commands at the root.

```sh
git pull --ff-only
git submodule sync --recursive
git submodule update --init --recursive
git submodule status --recursive
```

## Publish a component change

A recursive clone checks out each pinned commit with a detached HEAD. Before editing a component, create a branch inside it with a command such as `git -C core switch -c improve-imports`. Commit and push that branch in the component repository. After merging the change, update the parent to the merged revision.

```sh
git -C core fetch origin
git -C core switch --detach origin/main
git add core
git diff --cached --submodule=log
git commit -m "Update core to include the import changes"
git push --recurse-submodules=check
```

For a change across repositories, publish every component first and update the affected pins together in one parent commit. Each component retains its own license and history.

## Private builds

Local builds use the sibling checkouts. GitHub Actions jobs that fetch other private repositories require a read-only `LYRELABS_READ_TOKEN` secret with contents access to those repositories. The application workflows check out the dependency branches. Documentation builds prefer sibling checkouts and fetch the configured branches when those checkouts are missing. Use this parent checkout to reproduce the pinned versions.

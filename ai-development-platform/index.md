<!-- meta: description = Learn about the AI Development Platform and how to request access to its Claude Code plugins for OroCommerce delivery. -->

<a id="ai-development-platform"></a>

# OroCommerce AI Development Platform

Build, extend, test, maintain, and upgrade OroCommerce applications with AI agents that understand OroCommerce.

The OroCommerce AI Development Platform (ADP) brings AI-assisted and agentic development into your everyday OroCommerce development workflow. It combines the capabilities of Claude Code with OroCommerce-specific knowledge, development practices, and a ready-to-use development environment.

Whether you are working on a new feature, investigating a production issue, reviewing code, or upgrading an existing application, the platform helps you move from an idea to a working, tested solution.

It is designed to support developers throughout the entire development lifecycle, not just during code generation.

## Why use the AI Development Platform

General-purpose AI coding tools are powerful, but developing an OroCommerce application requires more than knowing PHP, Symfony, JavaScript, or SQL.

It requires understanding how OroCommerce works: its architecture, extension points, configuration, layouts, migrations, frontend components, and development conventions.

The AI Development Platform provides AI agents with this knowledge and an environment where they can implement changes, run applications, and verify their work.

## What It Includes

The platform consists of two parts:

* **The plugins** — Claude plugins that contain Oro’s conventions for each kind of work. The kinds of work are planning, implementation, design, review, browser testing, troubleshooting, upgrades, and the orchestration of a full development cycle.
* **The environment** — A set of containers that you install once with `ws`, the command-line launcher of the platform. Claude Code and your Oro applications run together in one container. The container includes the PHP, Node, and browsers that each Oro version needs, and several applications and versions can run at once. Databases, search, and queues run in shared containers beside it, with a separate database for each application. Your tokens stay in another container that Claude cannot reach. Every plugin is already loaded.

The platform includes eleven plugins. Ten of them cover one kind of work each, as listed in the following section. The `orocommerce-foundation` plugin sets up the conventions of a project and checks whether your environment is ready. The `orocommerce-utility` plugin exports a Claude Code session to a Markdown file.

## What You Can Do with It

Find the job that you need to do and start with the plugin in the second column:

| Job                                                                                     | Start Here                 |
|-----------------------------------------------------------------------------------------|----------------------------|
| Turn rough notes into a ticket, or a ticket into an implementation plan                 | `orocommerce-discovery`    |
| Implement a backend or frontend change                                                  | `orocommerce-development`  |
| Apply the colors, logo, and icons of a brand to a storefront theme                      | `orocommerce-design`       |
| Review a diff or a pull request                                                         | `orocommerce-review`       |
| Check a change in a real browser                                                        | `orocommerce-testing`      |
| Find why something is broken or slow                                                    | `orocommerce-maintenance`  |
| Take a ticket from plan to tested change in one run                                     | `orocommerce-orchestrator` |
| Upgrade a project or a package to the next Oro version                                  | `orocommerce-upgrade`      |
| Rebuild a storefront theme on the new parent theme, as part of an upgrade or on its own | `orocommerce-upgrade`      |
| Run several Oro applications and versions side by side                                  | `orocommerce-workspace`    |

The following guides walk through complete jobs:

* [Work on a Client Project](setup-and-usage/client-project.md#ai-development-platform-setup-and-usage-client-project)
* [Upgrade a Project](setup-and-usage/project-upgrade.md#ai-development-platform-setup-and-usage-project-upgrade), which also covers the theme rebuild
* [Upgrade a Package](setup-and-usage/package-upgrade.md#ai-development-platform-setup-and-usage-package-upgrade)

## Where It Runs

You can use the plugins in the environment of the platform, or install them into Claude on your own machine.

| Aspect                | In the AI Development Platform (Recommended)                                                                                                    | On Your Machine                                                                                                             |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Oro applications      | The platform installs and runs the applications for you, with several versions side by side. Each application has its own address and database. | You install and run the application yourself, with your own PHP, database, and services.                                    |
| What Claude can reach | Your workspaces and their databases. Claude cannot reach your tokens, your home folder, or Docker.                                              | Everything that your user account can reach, including every folder, your Secure Shell (SSH) keys, your tokens, and Docker. |
| Approval prompts      | Most actions run without a prompt. `git push` asks first. Commands that discard work or drop a database are refused.                            | Keep the prompts on and approve each command that Claude runs.                                                              |
| Plugins               | All plugins.                                                                                                                                    | All plugins except `orocommerce-workspace` and `orocommerce-upgrade`, which need the platform.                              |
| Setup                 | Run `ws setup` once. The first image build takes tens of minutes.                                                                               | Run `/plugin install` in Claude Code. There is nothing to build.                                                            |

Use the platform for upgrades, theme rebuilds, several applications at once, or Claude working without prompts. Use your machine for planning, implementation, and review in a setup that you already have, when you are ready to approve each command.

In the platform, Claude reaches the internet only through one container, the gate. The gate logs every host that Claude connects to. It blocks no public host, and it refuses addresses on your private network unless you open one.

In both places, Claude Code sends your prompts and the code, files, and command output that it reads to Anthropic as model context. The terms of your claude.ai plan cover that data.

One platform runs OroCommerce 5.0, 5.1, 6.0, 6.1, 7.0, and 7.1 applications. It detects the PHP, Node, and service versions that each application needs.

## Requirements

To run the platform, you need:

* Linux, macOS, or Windows with Windows Subsystem for Linux 2 (WSL2)
* Docker with the Compose and Buildx plugins, which you can run without `sudo`
* Git and bash
* About 15 GB of free disk space and `sudo` rights for the setup
* A paid claude.ai plan

#### NOTE
A free claude.ai account cannot sign in.

To install the plugins on your machine, you need a Claude app and a paid claude.ai plan.

## Current Status

The AI Development Platform is in an active pilot under the OroMomentum program. The pilot is available to a limited group of Oro partners and customers. The platform is an early, fast-moving release. Oro is opening it up specifically so that partner feedback can shape how it develops.

## Getting Access

Access to the AI Development Platform is granted through the OroMomentum program. The platform repository, `oroinc/ai-dev-platform`, is private. Oro shares the relevant repositories with the GitHub accounts that your team provides.

#### HINT
To request access, submit the join form on the <a href="https://hive.oroinc.com/orocommerce-momentum/" target="_blank">OroMomentum program page</a>. You can also contact your Oro representative directly.

## Next Steps

To continue, see the following pages:

* [Get Started](setup-and-usage/get-started.md#ai-development-platform-setup-and-usage-get-started) — Go from zero to a first run in about an hour, plus the first image build.
* [Architecture Overview](concepts/architecture.md#ai-development-platform-concepts-architecture) — Learn what runs where and what Claude can reach.
* [Glossary](concepts/glossary.md#ai-development-platform-concepts-glossary) — Check the terms that these pages use.

* [Concepts](concepts/index.md)
  * [Glossary](concepts/glossary.md)
  * [Architecture Overview](concepts/architecture.md)
* [Setup and Usage](setup-and-usage/index.md)

  ## Table of Contents

  - [ai-development-platform/setup-and-usage/get-started](ai-development-platform/setup-and-usage/get-started)
  - [ai-development-platform/setup-and-usage/client-project](ai-development-platform/setup-and-usage/client-project)
  - [ai-development-platform/setup-and-usage/project-upgrade](ai-development-platform/setup-and-usage/project-upgrade)
  - [ai-development-platform/setup-and-usage/package-upgrade](ai-development-platform/setup-and-usage/package-upgrade)
  - [ai-development-platform/setup-and-usage/moving-from-docker](ai-development-platform/setup-and-usage/moving-from-docker)
  - [ai-development-platform/setup-and-usage/traps-and-limits](ai-development-platform/setup-and-usage/traps-and-limits)
* [Reference](reference/index.md)
  * [Plugin Reference](reference/plugins/index.md)
  * [ws Command Reference](reference/ws-commands.md)
  * [Configuration](reference/configuration.md)
  * [Customizing the AI Development Platform](reference/customizing.md)
  * [Skill Catalog](reference/skill-catalog.md)

<!-- Frontend -->

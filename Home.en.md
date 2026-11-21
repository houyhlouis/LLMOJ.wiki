# LLMOJ Wiki

[简体中文](https://github.com/houyhlouis/LLMOJ/wiki/Home) | English | [Repository](https://github.com/houyhlouis/LLMOJ)

LLMOJ is an online judge based on LibreOJ, with AI tools for problem setting. New here? Start with [Installation](https://github.com/houyhlouis/LLMOJ/wiki/Installation). To find a particular setting, see the [Configuration overview](https://github.com/houyhlouis/LLMOJ/wiki/Configuration).

## Installing and maintaining

| Page | Contents |
| --- | --- |
| [Installation](https://github.com/houyhlouis/LLMOJ/wiki/Installation) | Installation scripts, every option, and retrying a failed installation |
| [Upgrade](https://github.com/houyhlouis/LLMOJ/wiki/Upgrade) | Upgrading while keeping configuration and data; compatibility and rollback |
| [Feature upgrades](https://github.com/houyhlouis/LLMOJ/wiki/Community-Upgrade) | The database changes of LLMOJ's features, and applying them to a custom installation |
| [HTTPS](https://github.com/houyhlouis/LLMOJ/wiki/HTTPS) | Domains, TLS certificates and external reverse proxies |
| [Docker sources](https://github.com/houyhlouis/LLMOJ/wiki/Docker-Sources) | Docker package sources and registry mirrors |
| [Operations](https://github.com/houyhlouis/LLMOJ/wiki/Operations-Configuration) | Nginx, MariaDB, Redis, MinIO and systemd after installation; health checks, backups and counts |
| [Runbook](https://github.com/houyhlouis/LLMOJ/wiki/Runbook) | What to do when doctor warns, a metric crosses its line, or users report a problem; the diagnostic bundle |
| [Capacity](https://github.com/houyhlouis/LLMOJ/wiki/Capacity) | How a small site performed under a measured load, before and after this release |
| [ARM64 servers](https://github.com/houyhlouis/LLMOJ/wiki/ARM64) | Installing on arm64 (AArch64), what differs for C and C++, and judge machines of both architectures |

## Using LLMOJ

| Page | Contents |
| --- | --- |
| [Contest rules](https://github.com/houyhlouis/LLMOJ/wiki/Contest-Rules) | Scoring and feedback in NOI / OI, IOI, ICPC and Strict IOI contests; code drafts on contest problem pages; virtual participation |
| [Problem authoring](https://github.com/houyhlouis/LLMOJ/wiki/Problem-Authoring) | The statement, test data, the judge settings of the four problem types, testing, sharing and publishing |
| [Study lists and discussions](https://github.com/houyhlouis/LLMOJ/wiki/Study-Lists-and-Discussions) | Personal study lists; who may post in discussions, public and hidden posts |
| [Permissions](https://github.com/houyhlouis/LLMOJ/wiki/Permissions) | Who may do what: site permissions, privileges, groups and teams, and which rule wins |
| [Teams](https://github.com/houyhlouis/LLMOJ/wiki/Teams) | Private teams: joining by ID, reviews, groups and shared resources |
| [Solutions](https://github.com/houyhlouis/LLMOJ/wiki/Solutions) | Solutions on problem pages, My discussions and AI solutions |
| [Submissions](https://github.com/houyhlouis/LLMOJ/wiki/Submissions) | Submission previews, test data versions and earlier results |
| [Hacks](https://github.com/houyhlouis/LLMOJ/wiki/Hacks) | Hacking submissions, the problem STD and hack results |
| [Self Eval](https://github.com/houyhlouis/LLMOJ/wiki/Self-Evaluation) | Hidden pretests in NOI / OI contests and their quota |
| [Statement downloads](https://github.com/houyhlouis/LLMOJ/wiki/Statement-Downloads) | A statement as Markdown; a contest's problems as a ZIP (PDF, samples and attachments) |
| [Fake moderation](https://github.com/houyhlouis/LLMOJ/wiki/Submission-Moderation) | Voiding cheating submissions while keeping the evidence |
| [Registration approval](https://github.com/houyhlouis/LLMOJ/wiki/Registration-Approval) | Registration settings and delegated reviews |
| [Two-factor sign-in](https://github.com/houyhlouis/LLMOJ/wiki/Two-Factor-Sign-In) | Authenticator apps, passkeys, recovery codes and confirming sensitive changes |
| [Keyboard and screen readers](https://github.com/houyhlouis/LLMOJ/wiki/Accessibility) | Using the site without a mouse, live updates, zooming on phones |

The member list (`/u`) opens from **View all** in the **Top Users** panel on the home page, for users with the `ViewUsers` privilege.

## Judging

| Page | Contents |
| --- | --- |
| [Distributed judging](https://github.com/houyhlouis/LLMOJ/wiki/Distributed-Judging) | Architecture, the judge queue, draining and revoking judge machines |
| [Remote judges](https://github.com/houyhlouis/LLMOJ/wiki/Remote-Judge) | Setting up a separate judge machine and checking it |
| [Judge configuration](https://github.com/houyhlouis/LLMOJ/wiki/Judge-Configuration) | Judge settings, the sandbox and its self-test, capacity and resizing |

## AI

| Page | Contents |
| --- | --- |
| [AI](https://github.com/houyhlouis/LLMOJ/wiki/AI) | Each user's models and search services, permissions, AI jobs, and the site's AI pause and limits |
| [AI environment](https://github.com/houyhlouis/LLMOJ/wiki/AI-Environment) | AI directories, the local sandbox connection, keys and environment variables |

## Reference

| Page | Contents |
| --- | --- |
| [Configuration overview](https://github.com/houyhlouis/LLMOJ/wiki/Configuration) | Where each setting lives |
| [Backend configuration](https://github.com/houyhlouis/LLMOJ/wiki/Backend-Configuration) | Backend settings: accounts, security, database, mail, storage, contests and display |
| [Frontend configuration](https://github.com/houyhlouis/LLMOJ/wiki/Frontend-Configuration) | Building the frontend locally; optional CDN settings |
| [Environment](https://github.com/houyhlouis/LLMOJ/wiki/Environment) | Environment variables for running, installing and building; maintenance scripts |
| [Publishing](https://github.com/houyhlouis/LLMOJ/wiki/Publishing) | Applying updates with GitHub Desktop, publishing this wiki, and releases |
| [Dependencies](https://github.com/houyhlouis/LLMOJ/wiki/Dependencies) | Supported Node.js, pnpm, library and browser versions, what's held back, the self-contained frontend build, the inventory and the advisory check |
| [Development](https://github.com/houyhlouis/LLMOJ/wiki/Development) | Running the backend and frontend from a checkout with a disposable database, Redis and MinIO; sample data and tests |
| [Using the API](https://github.com/houyhlouis/LLMOJ/wiki/API) | Signing in, errors and request IDs, pages of results, proof of work, uploads and live judging updates |

A full installation (`--role all`) runs the website, storage and a local judge, and can use remote judge machines too. A website-only installation (`--role web`) builds no local judging environment: remote judges handle submissions, and those of judge protocol 9 that announce quality policy 2 and receipt version 1 also run the programs of AI validation and test data generation (see [Distributed judging](https://github.com/houyhlouis/LLMOJ/wiki/Distributed-Judging)).

LLMOJ runs on Ubuntu 24.04 and 26.04, on amd64 and arm64; what has been tested, where and when, is listed in [Tested platforms](https://github.com/houyhlouis/LLMOJ/wiki/Installation#tested-platforms). Its own code is under the MIT license; upstream components keep their licenses.

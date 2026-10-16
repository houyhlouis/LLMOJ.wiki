# LLMOJ Wiki

[简体中文](https://github.com/houyhlouis/LLMOJ/wiki/Home) | English | [Repository](https://github.com/houyhlouis/LLMOJ)

LLMOJ is an AI-assisted online judge based on LibreOJ. Start with [Configuration overview](https://github.com/houyhlouis/LLMOJ/wiki/Configuration) to find a setting, or the installation guide for a new deployment. After changing CPU or RAM capacity, follow [Judge configuration and resizing](https://github.com/houyhlouis/LLMOJ/wiki/Judge-Configuration) to update execution slots, CPU affinity, and systemd units together.

Open the member list (`/u`) using **View all** at the top-right of the site's **Top Users** panel. Members no longer appears in the top navigation. The button is shown only to users with the `ViewUsers` privilege.

| Topic | Page |
| --- | --- |
| Private teams from your profile, ID-based admission, review and resources | [Teams](https://github.com/houyhlouis/LLMOJ/wiki/Teams) |
| Solutions inside problem pages, My discussions and verified AI classification | [Solutions](https://github.com/houyhlouis/LLMOJ/wiki/Solutions) |
| Submission previews, live feedback, permissions and full-page links | [Submissions](https://github.com/houyhlouis/LLMOJ/wiki/Submissions) |
| Zero-score cheating moderation, retained evidence and rejudge recovery | [Fake moderation](https://github.com/houyhlouis/LLMOJ/wiki/Submission-Moderation) |
| Scoring and feedback for NOI / OI, IOI, ICPC and Strict IOI | [Contest rules](https://github.com/houyhlouis/LLMOJ/wiki/Contest-Rules) |
| Submission-detail Hacks, STD code editor, results and filters | [Hacks](https://github.com/houyhlouis/LLMOJ/wiki/Hacks) |
| Optional NOI Self Eval, make/std editors, formal SPJ and whole-contest quotas | [Self-evaluation](https://github.com/houyhlouis/LLMOJ/wiki/Self-Evaluation) |
| Database and judge-task migration for community and contest features | [Community upgrade](https://github.com/houyhlouis/LLMOJ/wiki/Community-Upgrade) |
| Website registration settings and delegated review | [Registration approval](https://github.com/houyhlouis/LLMOJ/wiki/Registration-Approval) |
| Authenticator codes, passkeys, recovery codes and confirming sensitive changes | [Two-factor sign-in](https://github.com/houyhlouis/LLMOJ/wiki/Two-Factor-Sign-In) |
| Preserve configuration/data while upgrading; compatibility and rollback | [Upgrade](https://github.com/houyhlouis/LLMOJ/wiki/Upgrade) |
| Installation entry points, every flag, and retries | [Installation](https://github.com/houyhlouis/LLMOJ/wiki/Installation) |
| Backend YAML: accounts, security, database, mail, storage, contests, and presentation | [Backend-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Backend-Configuration) |
| Judge YAML, CPU/RAM resizing, service units, verification, and rollback | [Judge-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Judge-Configuration) |
| Per-user AI models, search, permissions, and jobs | [AI](https://github.com/houyhlouis/LLMOJ/wiki/AI) |
| AI directories, sandbox communication, key persistence, and environment | [AI-Environment](https://github.com/houyhlouis/LLMOJ/wiki/AI-Environment) |
| Runtime, installation, and build environment variables; maintenance tool arguments | [Environment](https://github.com/houyhlouis/LLMOJ/wiki/Environment) |
| Local frontend builds and optional CDN/bootstrap settings | [Frontend-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Frontend-Configuration) |
| Nginx, MariaDB, Redis, MinIO, systemd, and post-install changes | [Operations-Configuration](https://github.com/houyhlouis/LLMOJ/wiki/Operations-Configuration) |
| Distributed workflow diagrams and node responsibilities | [Distributed-Judging](https://github.com/houyhlouis/LLMOJ/wiki/Distributed-Judging) |
| Remote judge setup and connection checks | [Remote-Judge](https://github.com/houyhlouis/LLMOJ/wiki/Remote-Judge) |
| Docker package sources and registry mirrors | [Docker-Sources](https://github.com/houyhlouis/LLMOJ/wiki/Docker-Sources) |
| Domains, TLS, and external reverse proxies | [HTTPS](https://github.com/houyhlouis/LLMOJ/wiki/HTTPS) |
| Updating documentation with GitHub Desktop and publishing the Wiki | [Publishing](https://github.com/houyhlouis/LLMOJ/wiki/Publishing) |

The full installation includes the website, storage, and a local judge, with optional remote judges. `--role web` does not build a local rootfs; remote submission judging currently does not replace the local worker required for AI verification and data generation.

Registration approval and the upgrader extend baseline `20dec6f86213e886e79859187b9ef599bd33ec25`; new files must be published together with their release. Deployment and functional validation have been performed on Ubuntu 24.04 amd64; each revision’s test report defines its verified scope. The main project uses MIT; upstream components retain their licenses.

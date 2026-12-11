---
title: BranchFuse privacy policy
permalink: /privacy
---

# BranchFuse privacy policy

Last updated: 11 December 2026

BranchFuse is a plugin for JetBrains IDEs, made by David Gorgi Ibrahim ("we"). This policy explains what happens to your
data when you use it. In short: **BranchFuse has no server. We don't collect, receive or store any of your data.**

## What BranchFuse does with your data

- **Credentials.** The token you enter for a CI service (Bitbucket Cloud, GitHub, GitLab, Azure DevOps, CircleCI,
  Travis CI, Jenkins or TeamCity) is stored only in your IDE's password safe (your system keychain, KeePass, or memory,
  as you choose in the IDE). It's sent only to the service or server it was added for, to authenticate your requests.
  It never appears in settings files, logs or error messages.
- **Your repositories and pipelines.** BranchFuse reads branch, pipeline, workflow, build, job, step, log, test result
  and artifact information from the CI services you add accounts for, to show it in your IDE. It starts, stops or
  reruns a run, or approves a step, only when you click to do so. It talks only to those services' APIs:
  `api.bitbucket.org`, `api.github.com`, `gitlab.com` or your own GitLab server, `dev.azure.com`, `circleci.com`,
  `api.travis-ci.com`, and your own Jenkins or TeamCity server. It also downloads logs and artifacts from the storage
  those services send it to. It never sends your data anywhere else.
- **Pipeline variables, inputs and parameters.** Values you enter when starting a run are sent to the CI service in that
  request. Values you mark as secret are masked wherever BranchFuse shows text, and are stored only in the password
  safe, and only if you choose to keep them in a preset. Some services show inputs and parameters on the run's page, so
  enter secrets only where the service treats them as secret.
- **Settings.** Your account names, the user name or email address and server address some services need, and your
  project settings (chosen account and CI service, the job, project or build configuration it builds with,
  repository, path mappings, presets, recent branches and runs) are stored on your computer in the IDE's configuration
  and project files. Team settings in `.branchfuse.yml` are read from your repository, and written only when you
  export them; they never hold tokens or secret values.
- **Your own use.** Which BranchFuse features you have tried (for the trial note) and the last version whose *What's new*
  you saw are stored on your computer only. They are never sent anywhere.
- **Logs and test results** are kept in memory while the IDE is open and are never written to disk by BranchFuse.

## What we don't do

- We don't run any server for BranchFuse, and BranchFuse sends nothing to us.
- No telemetry, analytics, crash reporting or tracking.
- We don't sell or share data. We never have it.

## Third parties

- **The CI services you use** receive your requests to them, under their own privacy policies: Atlassian (Bitbucket
  Cloud), GitHub, GitLab, Microsoft (Azure DevOps), CircleCI and Travis CI. A Jenkins or TeamCity server receives them
  under the policy of whoever runs it (TeamCity Cloud is run by JetBrains).
- **JetBrains** handles plugin distribution, payment and licensing through JetBrains Marketplace, under the JetBrains
  privacy policy. BranchFuse checks your licence only through the IDE's built-in licensing; it makes no licensing
  requests of its own.

## Your choices

Remove an account in *Settings | Tools | BranchFuse* to delete its token from the password safe. Uninstalling the
plugin stops all requests. You can revoke a token at any time in your account on the CI service.

## Changes

If this policy changes, the new version is published at <https://powerer99.github.io/branchfuse-legal/privacy>
with a new date.

## Contact

David Gorgi Ibrahim — ibrahimdavid08@gmail.com

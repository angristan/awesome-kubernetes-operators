# Contribution Guidelines

Thanks for helping document the stranger side of Kubernetes.

## What Belongs

A project should:

- Be a Kubernetes operator, controller, provider, or unusually Kubernetes-aware tool.
- Manage something funny, surprising, highly specific, or gloriously over-engineered.
- Have enough source code and documentation to understand what it actually does.
- Link to its canonical repository or documentation.
- Be interesting for reasons beyond merely having a funny name.

Operator-adjacent projects are welcome when they interact meaningfully with the Kubernetes API. Ordinary infrastructure operators, generic application installers, raw manifests, and projects that merely run inside Kubernetes do not belong here.

Dormant and archived projects may be included when they have historical or entertainment value.

## Adding a Project

- Submit one project per pull request.
- Add it to the most relevant category, alphabetically by project name.
- Use the format:

  ```markdown
  - [Project](https://example.com) — Objective description ending with a period.
  ```

- Explain what makes the project unusual without copying marketing text.
- Check that the link works and points to the original project.
- Disclose whether you maintain or are affiliated with the project.

New categories are welcome when several strong entries need them. Avoid duplicates, referral links, generated descriptions, star-count claims, and unsupported maintenance or production-readiness claims.

## Updating Existing Entries

Fixes for broken links, inaccurate descriptions, renamed projects, archival, and project moves are encouraged. Include a primary source for non-obvious changes when possible.

Projects may be removed when their source disappears, their description cannot be verified, or they no longer fit the list's unusual focus.

## Safety

Do not test a submission against infrastructure you do not own. Projects that can spend money, control physical devices, expose credentials, execute generated manifests, or destroy resources must be described plainly and should include an appropriate warning in their own documentation.

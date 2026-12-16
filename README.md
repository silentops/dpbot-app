# dpbot-app

Sample application for the Dependabot auto-merge PoC (org `silentops`).

- CI is the reusable workflow in [`dpbot-shared-workflow`](https://github.com/silentops/dpbot-shared-workflow),
  pinned by full commit SHA with the version in a comment (`.github/workflows/ci.yml`).
- Dependabot (`.github/dependabot.yml`) watches that pin. When a new tag of the shared workflow is released it opens a PR
  that changes **only the `uses:` line** of `.github/workflows/ci.yml`: the case the merge policy should allow.
- Required check name on PRs: `ci / checks` (`<caller job id> / <reusable job name>`).

## Develop

```bash
npm test      # node --test, no dependencies to install
```

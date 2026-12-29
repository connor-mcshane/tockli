# Agent instructions

## Deployment

GitHub is the canonical deployment path for this project.

- Work on a feature branch and commit the requested changes there.
- Push the branch to `origin` and merge it into `main` on GitHub (prefer a pull request when one is appropriate).
- The production deployment is performed by `.github/workflows/netlify.yml` after the change reaches `main` and validation passes.
- Verify the GitHub Actions run and the production URL after merging.
- Do not deploy production by pushing to the `.openai/hosting.json` Sites source remote, creating a Sites version, or calling a Sites deployment tool. Those are not substitutes for the GitHub-to-Netlify workflow.

Before merging, run the relevant local checks, normally:

```sh
pnpm run build
pnpm run test
pnpm run test:prod
```

Do not commit credentials, generated deployment archives, or unrelated working-tree files.

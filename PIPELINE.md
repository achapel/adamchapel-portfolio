# Deployment Pipeline

## Workflow

1. **Create a branch** from `main` for all edits (`git checkout -b <branch-name> main`).
2. **Make and test changes** locally on your branch.
3. **Push the branch** to GitHub (`git push -u origin <branch-name>`).
   - Every branch push automatically triggers a **Cloudflare Pages preview deploy** for review.
4. **Merge to `main`** once the preview is verified.
   - Merging to `main` automatically deploys live to **adamchapel.com**.

## Rules

- Always make edits on a branch rather than committing directly to `main`.
- **Never commit `.psd` or other raw source files** (excluded by `.gitignore`); only commit web-ready assets.

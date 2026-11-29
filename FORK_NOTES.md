# Fork notes (Nova8)

This is a fork of [preporato/claude-certification-guide](https://github.com/preporato/claude-certification-guide), MIT licence, (c) 2026 preporato.com. See [LICENSE](./LICENSE).

## Branches

- `main` is an exact copy of upstream. Never commit to it, or the sync below stops working.
- `nova8` holds this fork's own changes (these notes, and any study page added later).

## Syncing with upstream

1. Update the fork's `main` on GitHub from upstream:

   ```bash
   gh repo sync Nova8/claude-certification-guide
   ```

2. Update the local clone and bring the changes into `nova8`:

   ```bash
   git checkout main && git pull
   git checkout nova8 && git merge main
   ```

Because `nova8` changes no upstream file, the merge should not conflict.

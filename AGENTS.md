# Working on sort-by-util

Edit the CommonJS entry point in `index.js` and add regression cases to `test.js`.

The function computes criteria with the shared cb and map helpers, sorts decorated values, then extracts them with pluck-util. Check that ties preserve input order and undefined criteria sort last.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. The suite uses Mocha.

Run `npm run build` separately to verify the Rollup UMD bundle in `umd/`. Make changes in the source and regenerate the bundle.

# Migration evidence (archived)

The raw evidence for accepted packages is not in this tree. It weighed about 1.8 GB and over 68,000 files, mostly device captures, command logs and gate JSON. That made every clone and checkout slow.

It lives unchanged in git history, pinned by the annotated tag `evidence-archive-2026-12`. That tag covers R00, RN01, RN01-r2, RN02 to RN07 and NS01 to NS07.

The manifests in `migration/submissions/` and the verdicts in `migration/reviews/` stay here. Handoffs and reviews still cite paths under `migration/evidence/<package>/`; those paths resolve at the tag.

## Verify a package against its manifest

```sh
git fetch origin tag evidence-archive-2026-12
git worktree add ../evidence-archive evidence-archive-2026-12
cd ../evidence-archive
node migration/tools/manifest-hashes.mjs migration/submissions/NS07-r2.json
```

Run the check from a checkout of the tag, not this branch. Its `.gitattributes` keeps the raw CRLF captures byte-identical, which the hashes depend on.

To read a single file without a checkout:

```sh
git show evidence-archive-2026-12:migration/evidence/NS07/c-freeze/node-version.stdout.log
```

## New packages

Packages accepted after the archive commit their evidence here as usual. Prune it again into a new archive tag once the slice that produced it is merged.

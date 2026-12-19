# Wiki images not rendering (duplicate page names)

_Diagnosed and fixed 2026-12-19_

Wiki: https://github.com/modelint/shlaer-mellor-metamodel/wiki
Local clone: `/Users/starr/SDEV/GitHub/shlaer-mellor-metamodel.wiki`

## Symptom

On some wiki pages, each image appeared as a red link showing its path, such as
`images/state-tn1/5-mb-creation-state.png`. The image files were present and the paths were correct.

Five pages were affected, all with lowercase names:

- `tn-1-Asynchronous-and-Synchronous-Creation-States`
- `tn-1-Half-Table-Study:-Animation-Example`
- `tn-2-Half-Table-Study:-Elevator-Case-Study`
- `tn-3-Half-Table-Study:-Signal-IO-MTC-Example`
- `tn-10-Class-to-Class-Join-Point`

## Cause

Commit `c58eabeb` (2026-01-29) saved a snapshot of the wiki by copying all 692 `.md` files into a
folder inside the wiki, `create-delete-subsys-full-original/`. The `images` folder was not copied.

GitHub wikis ignore folders in page URLs, so each page then had two files competing for one address.
For the `tn-` pages, GitHub used the file in the snapshot folder. The relative image paths matched
nothing there, so GitHub rendered `[[images/...]]` as a link to a missing page.

Capitalized pages were not affected. GitHub appears to use the first match in sort order: `Class.md`
sorts before `create-delete...`, and `tn-...` sorts after it. This is inferred from which pages
failed, not from GitHub documentation.

A less visible effect: browser edits to the affected pages were saved to the snapshot copy, not to
the real top-level page.

## Fix

1. Tagged the snapshot commit as `create-delete-full-original` and pushed the tag.
2. Deleted the `create-delete-subsys-full-original` folder (commit `b791115c`) and pushed.

All 41 images on the five pages rendered afterward. No content was lost: the folder was identical to
the tagged commit when it was deleted.

To see the old create-delete version, run these in the local clone:

```
# one page
git show create-delete-full-original:Create-Delete-Subsystem.md

# everything, in a separate folder outside the wiki
git worktree add ../wiki-create-delete-original create-delete-full-original
```

## Recommendation

**Never keep two pages with the same file name in the wiki, even in different folders.**
Take snapshots with a tag (or a branch), not a folder:

```
git tag -a <snapshot-name> -m "<what this preserves>"
git push origin <snapshot-name>
```

## If it happens again

1. Look for duplicate page names. This prints nothing when all is well:

   ```
   git ls-files '*.md' | sed 's|.*/||' | sort | uniq -d
   ```

2. Make a small edit in the browser, pull, then run `git show --stat=250` to see which file changed.
3. If there are no duplicates, check that the image is committed and that its path matches exactly,
   including upper and lower case.

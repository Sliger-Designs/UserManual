# User manual workflow

Make project changes in `C:/Users/Office_2/Documents/UserManual-public`.
Use `C:/Users/Office_2/Documents/UserManual` as a reference checkout.
Exclude instruction files on `B:/` and `//server2/Engineer`.

## Drafts and revisions

- Keep chassis drafts and review artifacts under
  `_build/unpublished/chassis/<form-factor>/<sku>/`. Use `1u`, `2u`, `3u`,
  `4u`, or `desktop` as applicable.
- Keep accessory drafts and review artifacts under
  `_build/unpublished/accessories/<sku>/`. Preserve the SKU's casing.
- Keep revisions of published manuals under `_build/` while they are in
  progress. Use the draft path above for revision work and review copies.

## Published manuals

- Archive approved releases under
  `releases/<language>/<form-factor>/<sku>/<version>/`. Use lowercase
  language codes and form-factor folders and preserve the SKU's casing.
- Publish each approved revision in a new version folder. Preserve prior
  releases. Routine builds write under `_build/` and leave the release
  archive intact.

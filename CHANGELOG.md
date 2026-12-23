# Changelog — Vardot/drupal-core-patches (`12.0.x`)

All notable changes on the `12.0.x` branch of [`Vardot/drupal-core-patches`](https://github.com/Vardot/drupal-core-patches), newest first.
Each release lists the commits — merged pull requests and the drupal.org issues they reference — since the previous release.
`#N` links to the pull request; 7-digit `#NNNNNNN` refs are drupal.org issues. Generated from git history.

## [Unreleased]

- task: Add a patch for the Drupal Core on Drupal 12: load the CKEditor 5 DLL shim with `core/ckeditor5`, before the contrib plugins that depend on it ([#106](https://github.com/Vardot/drupal-core-patches/issues/106)). Core ships `ckeditor5-dll-shim.js` in `ckeditor5/internal.drupal.ckeditor5`, so a DLL-built contrib plugin that depends on `core/ckeditor5` only can load first and CKEditor 5 does not start. No Drupal core issue yet.
- ci: Run the patch-apply job on PHP 8.5, the minimum for Drupal core 12 ([#102](https://github.com/Vardot/drupal-core-patches/issues/102)). It ran on PHP 8.3, which was never noticed while `12.0.x` had no patches.
- task: Add a patch for the Drupal Core on Issue [#3646074](https://www.drupal.org/i/3646074): [regression] Enabling a module can fail with "The database connection is not serializable" since the old container is reset on rebuild ([#102](https://github.com/Vardot/drupal-core-patches/issues/102)). MR !18276: resets the old container only in the installer again, as in 11.4. Drop once fixed upstream.
- ci: Fix the "Upload the install log" artifact name on PR runs -- `github.ref_name` resolves to `<PR>/merge` on a pull_request run, and the `/` made `actions/upload-artifact@v4` reject the name and fail the job `if: always()` even when every patch applied cleanly (that is what made #58-#61 report red). PR runs now use `pr-<number>`; branch pushes keep the readable `<branch>` name

## [12.0.0.2] - 2026-07-06

- docs: Add `CHANGELOG.md` for the `12.0.x` branch (#11)

## [12.0.0.1] - 2026-06-28

- task: keep it a pure Drupal core patches storage metapackage, not a Composer plugin

## [12.0.0] - 2026-06-28

- Initial tracked release on the `12.0.x` branch.


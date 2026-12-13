# Changelog: Vardot/drupal-core-patches (`11.5.x`)

All notable changes on the `11.5.x` branch of [`Vardot/drupal-core-patches`](https://github.com/Vardot/drupal-core-patches), newest first.
Each release lists the commits (merged pull requests and the drupal.org issues they reference) since the previous release.
`#N` links to the pull request; 7-digit `#NNNNNNN` refs are drupal.org issues. Generated from git history.

## [Unreleased]

- task: Add a patch for the Drupal Core on Issue [#3646074](https://www.drupal.org/i/3646074): [regression] Enabling a module can fail with "The database connection is not serializable" since the old container is reset on rebuild ([#102](https://github.com/Vardot/drupal-core-patches/issues/102)). MR !18276: resets the old container only in the installer again, as in 11.4. Drop once fixed upstream.
- task: Update the patch for Drupal Core on Issue [#3080606](https://www.drupal.org/i/3080606): Reorder Layout Builder sections, for Drupal 11.5.0 ([#99](https://github.com/Vardot/drupal-core-patches/issues/99)). The stored MR !4075 patch failed on 11.5.0 (`layout-builder.css`); now a fresh copy of the current MR diff. All 23 patches apply on 11.5.0.
- task: Add the 11.5.x branch for Drupal Core ~11.5.0 with the patches that apply on 11.5.0-beta1 ([#97](https://github.com/Vardot/drupal-core-patches/issues/97)). Cut from `11.4.x` at `11.4.0.9`; all 23 Drupal core patches apply on 11.5.0-beta1, none dropped or re-rolled. Earlier history is in the `11.4.x` changelog.

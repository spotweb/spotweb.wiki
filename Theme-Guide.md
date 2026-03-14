# Theme Guide

This guide explains how to add a new Spotweb theme without requiring
`we1rdo` or `modern` as a parent theme.

## Principles

-   A full theme is standalone.
-   A full theme does **not inherit** from `we1rdo` or `modern`.
-   The appearance of existing themes should remain unchanged; shared
    logic belongs in the **core**, not inside another theme.

## Theme Structure

Create a new folder under `templates/`, for example:

`templates/mytheme/`

Spotweb expects at minimum:

-   `templates/mytheme/SpotTemplateHelper_Mytheme.php`
-   All required `*.inc.php` templates
-   `templates/mytheme/includes/header.inc.php`
-   `templates/mytheme/includes/footer.inc.php`
-   `templates/mytheme/includes/filters.inc.php`
-   `templates/mytheme/includes/basic-html-header.inc.php`
-   `templates/mytheme/includes/form-messages.inc.php`
-   `templates/mytheme/includes/form-xmlresult.inc.php`

The simplest and safest way to start:

1.  Copy a fully standalone theme such as `templates/modern/` or
    `templates/we1rdo/`.
2.  Rename the folder to your new theme name.
3.  Rename the helper file and helper class.
4.  Only after that start modifying HTML, CSS, and JS.

## Naming

Recommended naming conventions:

-   Folder: `templates/mytheme`
-   Helper file: `templates/mytheme/SpotTemplateHelper_Mytheme.php`
-   Class: `SpotTemplateHelper_Mytheme`
-   Theme key in preferences and permissions: `mytheme`

The theme key is the folder name in **lowercase**.

## Helper Contract

Each standalone theme should at least support these helper methods:

-   `getThemeName()`
-   `getTemplatePreferences()`
-   `getStaticFiles()`
-   `getThemeHeaderCssFiles()`
-   `getThemeHeaderJsFiles()`
-   `getThemeAssetPath()`

Important:

-   Do **not** use hardcoded paths such as `templates/modern/...` or
    `templates/we1rdo/...` in a new theme.
-   In PHP always use `$this->getThemeAssetPath(...)` or
    `$tplHelper->getThemeAssetPath(...)`.
-   In theme JavaScript, use the global variable
    `spotweb_theme_asset_base` for theme assets.

## Adding New Assets

There are two types of assets:

1.  Static bundle via `getStaticFiles()`
2.  Separate extra header assets via `getThemeHeaderCssFiles()` and
    `getThemeHeaderJsFiles()`

Only use separate header assets when bundling through the statics bundle
is intentionally inconvenient.

## Templates a Full Theme Should Provide

The core expects at least these page templates:

-   `comment.inc.php`
-   `createuser.inc.php`
-   `editfilter.inc.php`
-   `editsecgroup.inc.php`
-   `editsecgroupdelete.inc.php`
-   `editsecgroupname.inc.php`
-   `editsettings.inc.php`
-   `editspot.inc.php`
-   `editspotterblacklist.inc.php`
-   `editspotterblacklistdelete.inc.php`
-   `edituser.inc.php`
-   `edituserprefs.inc.php`
-   `jsonresult.inc.php`
-   `listfilters.inc.php`
-   `listgroups.inc.php`
-   `listusers.inc.php`
-   `login.inc.php`
-   `markallasread.inc.php`
-   `newspot.inc.php`
-   `permdenied.inc.php`
-   `postcomment.inc.php`
-   `reportspot.inc.php`
-   `spotinfo.inc.php`
-   `spots.inc.php`
-   `statistics.inc.php`
-   `usermanagement.inc.php`
-   `validatenntp.inc.php`
-   `versioncheck.inc.php`

## Validation

You can validate a theme locally with:

    php bin/validate-theme.php modern
    php bin/validate-theme.php we1rdo
    php bin/validate-theme.php mytheme

The validator checks whether the required theme files are present.

## Release and Deployment

When adding new core classes or theme-related helper classes, it is
still recommended to refresh the Composer autoload files:

    composer dump-autoload -o

Spotweb now also loads `SpotThemes` explicitly in the most important
core files, so an installation will not immediately break if an older
Composer class map was shipped. However, the best release process
remains:

-   ship `vendor/` and `vendor/composer/*` in the exact state you tested
    with
-   run `composer dump-autoload -o` when new classes are added
-   test at least the homepage and a login/session path again afterwards

## Making the Theme Available in Spotweb

Themes are automatically discovered from:

`templates/*/SpotTemplateHelper_*.php`

Keep in mind:

-   A user must still have permission for `spotsec_select_template` with
    the objectid of your theme.
-   If you want existing users to be able to select the new theme, add a
    group permission with an objectid equal to the theme key.

Example objectid:

`mytheme`

## Existing Installations

If you ever remove a theme:

-   Check whether users still reference it in `normal_template`,
    `mobile_template`, or `tablet_template`.
-   Spotweb will fall back to an available theme, preferring `modern` if
    the selected theme no longer exists.

## Testing Advice

At minimum test these pages in WAMP:

    http://localhost/spotweb/
    http://localhost/spotweb/?view=table
    http://localhost/spotweb/?page=editsettings
    http://localhost/spotweb/?page=edituserprefs&userid=1
    http://localhost/spotweb/?page=statistics

Also check:

-   No missing CSS or JS files in the browser
-   No PHP warnings
-   No hard references to another theme directory

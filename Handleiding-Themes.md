# Handleiding Themes

Deze handleiding beschrijft hoe je een nieuw Spotweb-theme toevoegt zonder dat `we1rdo` of `modern` als parent-theme nodig zijn.

---

## Uitgangspunten

- Een volwaardig theme is zelfstandig.
- Een volwaardig theme erft dus niet van `we1rdo` of `modern`.
- Het uiterlijk van bestaande themes blijft onaangeraakt; gedeelde logica zit in core, niet in een ander theme.

---

## Theme-structuur

Maak een nieuwe map onder `templates/`, bijvoorbeeld `templates/mijntheme/`.

Minimaal verwacht Spotweb:

- `templates/mijntheme/SpotTemplateHelper_Mijntheme.php`
- Alle verplichte `*.inc.php` templates
- `templates/mijntheme/includes/header.inc.php`
- `templates/mijntheme/includes/footer.inc.php`
- `templates/mijntheme/includes/filters.inc.php`
- `templates/mijntheme/includes/basic-html-header.inc.php`
- `templates/mijntheme/includes/form-messages.inc.php`
- `templates/mijntheme/includes/form-xmlresult.inc.php`

De eenvoudigste veilige start is:

1. Kopieer een volledig zelfstandig theme, bijvoorbeeld `templates/modern/` of `templates/we1rdo/`.
2. Hernoem de map naar jouw nieuwe themenaam.
3. Hernoem de helper-file en helper-class.
4. Pas daarna pas HTML, CSS en JS aan.

---

## Naamgeving

Aanbevolen naamgeving:

- Map: `templates/mijntheme`
- Helper-file: `templates/mijntheme/SpotTemplateHelper_Mijntheme.php`
- Class: `SpotTemplateHelper_Mijntheme`
- Theme key in preferences en permissies: `mijntheme`

De theme key is de mapnaam in lowercase.

---

## Helper-contract

Elke zelfstandige theme hoort ten minste deze helper-methodes te erven of te ondersteunen:

- `getThemeName()`
- `getTemplatePreferences()`
- `getStaticFiles()`
- `getThemeHeaderCssFiles()`
- `getThemeHeaderJsFiles()`
- `getThemeAssetPath()`

Belangrijk:

- Gebruik geen harde paden zoals `templates/modern/...` of `templates/we1rdo/...` in een nieuw theme.
- Gebruik in PHP altijd `$this->getThemeAssetPath(...)` of `$tplHelper->getThemeAssetPath(...)`.
- Gebruik in theme-JS voor theme-assets de globale variabele `spotweb_theme_asset_base`.

---

## Nieuwe assets toevoegen

Er zijn twee soorten assets:

1. Statics-bundel via `getStaticFiles()`
2. Losse extra header-assets via `getThemeHeaderCssFiles()` en `getThemeHeaderJsFiles()`

Gebruik de losse header-assets alleen als samenvoegen via de statics-bundel bewust onhandig is.

---

## Templates die een volwaardig theme hoort te leveren

De core verwacht minimaal deze pagina-templates:

- `comment.inc.php`
- `createuser.inc.php`
- `editfilter.inc.php`
- `editsecgroup.inc.php`
- `editsecgroupdelete.inc.php`
- `editsecgroupname.inc.php`
- `editsettings.inc.php`
- `editspot.inc.php`
- `editspotterblacklist.inc.php`
- `editspotterblacklistdelete.inc.php`
- `edituser.inc.php`
- `edituserprefs.inc.php`
- `jsonresult.inc.php`
- `listfilters.inc.php`
- `listgroups.inc.php`
- `listusers.inc.php`
- `login.inc.php`
- `markallasread.inc.php`
- `newspot.inc.php`
- `permdenied.inc.php`
- `postcomment.inc.php`
- `reportspot.inc.php`
- `spotinfo.inc.php`
- `spots.inc.php`
- `statistics.inc.php`
- `usermanagement.inc.php`
- `validatenntp.inc.php`
- `versioncheck.inc.php`

---

## Valideren

Je kunt een theme lokaal valideren met:

```bash
php bin/validate-theme.php modern
php bin/validate-theme.php we1rdo
php bin/validate-theme.php mijntheme
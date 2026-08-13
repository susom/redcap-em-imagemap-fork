# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A REDCap External Module ("Image Map", Stanford fork of `ctsit/imagemap`; origin is `susom/redcap-em-imagemap-fork`). It replaces a text/radio/checkbox field with a clickable image (body maps, teeth, pain scales, etc.) via the `@IMAGEMAP=<MAP_NAME>` action tag. There is no build step, no package manager, no test suite, and no linter configured — it's plain PHP + jQuery loaded directly by REDCap.

## Development environment

This directory lives inside a REDCap docker-compose instance at `www/modules-local/image_map_v9.9.9` — the `_v9.9.9` suffix is a local-dev convention so REDCap treats it as an installable module version. Changes to PHP/JS/config take effect on page reload in the local REDCap; `config.json` changes may require re-enabling the module or clearing the EM cache in Control Center.

Testing is manual/E2E in REDCap: import `docs/example_project.xml` or `docs/Instrument Example.zip` into a project, enable the module for that project, and exercise data entry forms and surveys (survey rendering is a distinct code path — always test both). `maps/validated_scale.html` header shows maps are traced with http://www.image-map.net/.

## Architecture

Server side (`ExternalModule.php`) hooks `redcap_every_page_top` and branches on PAGE into three contexts:
1. **Online Designer** (`Design/online_designer.php`) — injects an action-tag helper row into REDCap's `@` action-tag popup (see `onlineDesignerStart` in jsmo.js), linking to `documentation.php`.
2. **Data Entry** (`DataEntry/index.php`) and 3. **Surveys** (`surveys/index.php`) — `injectImageMaps()` scans the current instrument's fields for the `@IMAGEMAP` tag, looks up each map definition, reads the map's `<area>` fragment from `maps/*.html`, base64-inlines the PNG from `img/*`, and hands everything to the client as a `settings` array via the JSMO.

Client side (`js/jsmo.js`) extends the JSMO (`ExternalModules.ImageMap.ExternalModule`). `render()` builds an `<img>`+`<map>` per field and applies the vendored ImageMapster plugin (`js/imageMapster.js` — an unmaintained fork; see `docs/DEVELOPER_README.md` before touching it). Selection state is synced *bidirectionally* with the real REDCap inputs, with distinct logic per field type:
- **text** — value is a sorted comma-separated list of area keys (multi-select)
- **radio** — single select; clicks dispatch native events on REDCap's radio inputs so REDCap's own handlers (branching logic, etc.) fire
- **checkbox** — map areas and checkboxes mirror each other; includes `@NONEOFTHEABOVE` integration (a monkey-patch of REDCap's `noneOfTheAboveAlert` at the bottom of jsmo.js)

The form is hidden (`#form {opacity: 0}`) during render to avoid flicker, then faded in by `start()` — if JS errors out mid-render, the form stays invisible, which is a common symptom of a broken map definition.

## Map definitions live in config.json

All maps are defined under the nonstandard `default-image-maps` key in `config.json` (the bulk of its 77KB), read by `getImageMapParams()`. Each entry: `name`, `alt`, `desc`, `options` (CSV of valid keys), `data_dict_default` (key,label pairs for the data dictionary), `image` (path under `img/`), `width`/`height`, `map` (path under `maps/`), plus optional `hideInput`, `singleSelect`, `fillColor`.

**To add a new map:** add the PNG to `img/`, an HTML fragment of `<area>` tags to `maps/`, and a new entry in `default-image-maps`. ImageMapster matches areas to option codes via the `data-key` attribute (`mapKey: 'data-key'` in jsmo.js) — every `<area>` needs a `data-key` matching a code in `options`. Also document the new map's keys/values in README.md and add it to the `@IMAGEMAP=` list there. Several action-tag names intentionally alias the same image with different behavior (e.g. `CHOIRBODYMAP_MALE` hides inputs, `_OPTIONS` variant shows checkboxes, `PAINMAP_*` are legacy aliases) — follow that pattern for variants.

## Conventions

- PHP must stay compatible with the REDCap EM framework (`framework-version: 14`, REDCap >= 13.7.0 per `compatibility`); recent commits include PHP 8.3 fixes — guard against null/undefined array access (e.g. the `?:[]` guard on `$Proj->forms[...]['fields']`).
- Releases bump `VERSION` and add a Semantic Versioning entry to `CHANGELOG.md` with author attribution.
- Client-side debugging: enable the project setting "Enable console logging" and use `module.log(...)` rather than bare `console.log`.
- The system setting "Use API endpoint for urls" changes how JS URLs are generated (`includeJs()`) for SAML/Shibboleth survey compatibility — keep `includeJs()` for any new script includes.

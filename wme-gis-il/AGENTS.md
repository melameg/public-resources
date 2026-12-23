# Repository Guidelines

## Project Structure & Data

This directory contains `cities2Gis.json`, the GIS layer mapping consumed by Waze Map Editor userscripts through a GitHub raw URL. It is data, not an application: there is no source tree, test suite, asset pipeline, or local server. The JSON has a `cities` map keyed by Waze city ID and a `gis` map defining server URLs and URL-building methods. Other userscript data lives in sibling directories of the repository.

## Editing Conventions

Use two-space JSON indentation and preserve existing field names and string values. Each city needs `gis` and `name`; optional fields include `displayName`, `prefix`, `suffix`, `isEPSG`, and `queryParams`. Keep cities grouped by `gis` value, with numeric city ID order within each group. Append a new council as a group at the end; add cities to an existing group when its `gis` key already exists. Keep the change focused so the diff does not reformat unrelated entries.

For city IDs, match Hebrew names against `cf-nodejs-apps/generated/map-update-requests/cities.json` first, then `../wme-objects-info/cities.json`. Try partial matches when spelling or punctuation differs. Cities in one regional council often share `gis` and `name`; check every matching entry and confirm the update scope with the developer before changing a council URL.

## Validation Commands

There is no build, formatter, linter, or automated test framework. After an edit, run `python3 -m json.tool cities2Gis.json` to verify JSON syntax. Run `git diff --check` to catch whitespace errors and `git diff -- cities2Gis.json` to review the exact data change. There are no coverage requirements or test naming conventions.

## Commits & Pull Requests

Never commit or push `cities2Gis.json` unless the user explicitly asks for that action. A request to add or edit a GIS mapping does not authorize a commit or push.

Recent commits use short, task-specific subjects such as `fix karmiel prefix` and `Add GIS for בית אריה (438)`; no strict prefix is required. Describe the affected city or council and the GIS change in a pull request. Include the city IDs, source of the mapping, and validation performed. Add an issue link when one exists; screenshots are useful only when the editor display is relevant.

## Companion Instructions

Read [`CLAUDE.md`](CLAUDE.md) for detailed field and URL rules before editing this data. Keep any shared instructions in this file and `CLAUDE.md` aligned when either changes.

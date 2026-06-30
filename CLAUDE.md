# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`jlab/epas` is a **standalone Laravel package** (not an application), namespace `Jlab\Epas\` → `src/`.
It maintains a master database of Jefferson Lab *Plant Items* that synchronizes to the ePAS
application hosted by Prometheus. It is published via Composer and dropped into a host Laravel app
by the `EpasServiceProvider` (auto-discovered).

> **Note:** A parent `CLAUDE.md` exists at the repo root above this package (`plant-items/CLAUDE.md`)
> with Laravel Boost guidelines describing Vue 3 / Inertia v3 / Vite / Tailwind. **Those do not
> describe this package.** This package targets an **older frontend stack** (see below). Don't apply
> the Boost frontend conventions here.

## Commands

This is a package, so there is **no `artisan` binary** here. Run tests with PHPUnit directly:

```bash
composer update                      # install deps first
vendor/bin/phpunit                   # run the whole suite
vendor/bin/phpunit --filter=testName # single test by name
vendor/bin/phpunit tests/Model/PlantItemTest.php   # single file
```

Tests run on Orchestra Testbench against an in-memory SQLite database, with Scout forced to the
`array` driver (see `phpunit.xml` and `tests/TestCase.php`). No external DB or Elasticsearch is
needed for the suite.

Frontend assets are compiled with **Laravel Mix** (not Vite) into `public/vendor/jlab-epas/`:

```bash
npx mix            # or: npm run development / npm run production / npm run watch
```

Code style: `.styleci.yml` uses the `laravel` preset (Pint is **not** installed locally).

## Architecture

### PlantItem hierarchy (the core model)
`src/Model/PlantItem.php` is a **self-referential tree** linked by string keys, not row IDs:
- `children()` / `parent()` join `plant_parent_id` ↔ `plant_id`.
- `plant_id` and `plant_parent_id` are force-uppercased via mutators on save.
- `isolationPoints()` is a `belongsToMany` self-relation through the `isolation_points` pivot table.
- The display root of the tree is configurable via `epas.root_plant_item` (default `FM-L-JLAB`).
- Mass assignment is locked to an explicit `$fillable` list specifically so stray spreadsheet
  columns don't become attributes — preserve this when adding fields.

### Data sources & edit restrictions
Each row has a `data_source`. Sources listed in `epas.external_data_sources` (`HCO`, `maximo.db`)
are authoritative-elsewhere. `PlantItemPolicy` forbids **update and delete** of items from external
data sources for everyone (even admins); deletion is also blocked when an item `hasChildren()` (FK
constraint). Write permission otherwise requires the user be in `epas.admins` (by `username`) or
`$user->isAdmin()`.

### HCO integration (Oracle, read-only external)
`Component`, `System`, `Region`, `Category`, `Application` models map onto Oracle `srm_owner.*`
tables and represent the upstream HCO catalog. `Component::toPlantItem()` projects an HCO component
into a `PlantItem` (with `data_source = 'HCO'` and a synthetic `plant_id` of
`HCO_COMPONENT_ID-{id}`). The `plant-items:sync-with-hco` console command inserts/updates/deletes
PlantItems to match HCO, comparing only `attributesOfConcern`. `plant-items:compare-with-hco`
reports differences without writing. These code paths require a live Oracle connection and are not
exercised by the default test suite.

### Search
`PlantItem` uses Laravel Scout + Elasticsearch (`elastic-scout-driver-plus`, `Searchable` trait).
Search is driven through `Service/ModelSearch` + `Service/PlantItemSearch` with composable
`Service/Filters/*`. Rows arriving via Oracle DB links (from Maximo/HCO) are not auto-indexed;
reindex with `scout:flush` then `scout:import` on `\Jlab\Epas\Model\PlantItem` from the **host app**.

### HTTP surface
Two parallel controllers under `src/Http/Controllers/`:
- `PlantItemController` — Inertia/web pages at `/plant-items*` (routes in `routes/web.php`).
- `PlantItemApiController` — JSON API at `/api/plant-items*` (routes in `routes/api.php`),
  serialized through `Http/Resources/*`.
`SetPlantItemRootView` middleware sets the Inertia root blade view (`epas.root_view`).

### Spreadsheet import/export
Excel handling uses `maatwebsite/excel` (+ `rap2hpoutre/fast-excel`). Console commands
`plant-items:upload` (`UploadPlantItems`) and `plant-items:upload-isolation-points`
(`UploadIsolationPoints`) import `.xlsx` files; `Exports/*` produce downloads. Commands are
registered in `boot()` (not `bootForConsole()`) so they are also invokable from the web context.

### Service provider responsibilities (`src/EpasServiceProvider.php`)
Loads package routes + views, merges `config/epas.php`, registers the four console commands and the
`PlantItemPolicy`. When run in console it publishes config (tag `config`), the two migrations (tag
`migrations`, timestamped at publish time), and assets (tags `jlab-epas` / `jlab-epas-assets`).
**`config/epas.php` must be re-published in the host app after every package upgrade.**

## Frontend stack (legacy — do not "modernize" without asking)
`package.json` pins **Vue 2.7**, **Bootstrap-Vue**, **Inertia 0.x** (`@inertiajs/inertia-vue`),
and **Laravel Mix/webpack**. Vue SFCs live in `resources/js/components/plant-item/` and
`resources/js/Pages/`. This is intentionally not the Vue 3 / Vite / Tailwind stack in the parent
Boost guidelines.

## Conventions specific to this codebase
- Models live under `src/Model/` (singular `Model`, not Laravel's usual `Models`).
- This package predates much of modern Laravel style: many methods lack return types and use
  doc-comment type hints. Match the surrounding file's style when editing existing code; new files
  may follow the PHP rules in the parent Boost guidelines.
- Migrations use a `2021_00_00_00000N_*` naming scheme so they publish in a stable order; the
  service provider rewrites the timestamps at publish time.
- `epas.php` config holds the domain enumerations (valid `circuit_voltage`, `method_of_proving`,
  `plant_groups`, `system_renames`). Validation rules on `PlantItem` reference these via the custom
  `inConfig:` rule.

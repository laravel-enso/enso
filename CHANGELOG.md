# Laravel Enso's Changelog

## 9.1.0

Laravel Enso 9.1.0 adds administrative log filtering, expands the import and export workflows, and introduces a shared mail design system. The SPA now loads its styles through the Enso layouts, with shared typography tokens for application branding. The image pipeline uses Laravel's native image service and serves default avatars as SVGs.

### Laravel 13 Compatibility

The boilerplate requires PHP 8.3 or later and Laravel 13.20 or later. Its lockfile resolves Laravel 13.45.0, Core 12.2.24, Image Transformer 2.6.1 and Avatars 4.6.0 against PHP 8.3. The client uses Node 20.19 or later on the Node 20 line, with Vue 3.5, Pinia 3, Vite 7 and Bulma 1.

### Recommendations for Upgrading to Laravel 13

Use the compatible Forms 5.x backend, Forms 4.x frontend and WYSIWYG 3.x lines when updating a 9.0.0 application. The boilerplate resolves these to 5.2.2, 4.2.3 and 3.2.2, respectively. Forms backend 10, Forms frontend 5 and WYSIWYG 4 require a separate compatibility review. Calendar still requires backend Forms `^5.0`, and UI, Auth, Users and Companies still target frontend Forms `^4.1`.

### Front-end

#### ui

- Moved shared styling and application branding into the Auth, Home and Default layout entrypoints. Kept shared control states in UI and exposed `--enso-font-ui` and `--enso-font-content` for application typography.
- Added `System > Logins` with user, role and datetime filters. Limited the user selector to the chosen role.
- Preserved empty arrays in the Axios params serializer, prevented duplicate application bootstrap, and replaced the global emitter with a local implementation of the same event API.
- Updated the Sentry adapter to the Sentry 10 browser tracing integration and switched shared date handling to public date-fns 4 entrypoints.

#### themes

- Added responsive margin and padding helpers for Bulma breakpoints, distinguished hover and focus borders, and refined dark surfaces and shared settings controls.

#### auth

- Added an Auth stylesheet for guest pages in light and dark themes and replaced `zxcvbn` with a lightweight password meter.

#### action-logger, api and audit

- Added role filtering to Action Logs, API Logs and Audit. Added user filtering to Audit and scoped user options to the selected role in the log filters that support it.
- Added the API Logs page with user, role, direction, method, permission and datetime filters. Made method and direction tags select their filters directly.
- Made Action Logs permission tags select the corresponding filter and colored HTTP methods by action.

#### forms, tabs and bookmarks

- Added readonly forms and forwarded select field slots to the underlying select, including option rendering slots.
- Loaded `@enso-ui/wysiwyg` asynchronously when a rich-text field enters edit mode. Added per-field editor selection with TinyMCE as the default and Trix as an option.
- Added controlled Tabs state through `v-model` and moved visual modifiers to Bulma classes. Persisted form tabs in the `tab` route query and restored the saved tab when opening a bookmark.

#### filters, select and tables

- Added `RadioFilter`, adjusted filter active states and made mobile date presets scroll horizontally.
- Resolved externally assigned values against server-side select options and stabilized overlapping option requests. Aligned select and dropdown sizing and control states with Bulma.
- Refined table header, search and filter controls and restored the shared loader for in-table loading.

#### card, loader, charts and pagination

- Made `loading` the Card loading prop and let CardHeader inherit collapsibility from its parent. Updated chart cards to use the same contract.
- Refreshed the Loader spinner and moved sizing and color to Bulma classes.
- Registered the Chart.js components used by Enso and improved InfoPanel number formatting and label overflow.
- Used `nav.pagination` as the pagination root and separated its inner controls.

#### notifications, quick-view and uploader

- Supported named Vue Router destinations in notifications and replaced the favicon badge dependency.
- Added Escape and an explicit close control to Quick View and positioned the panel using the shared bookmarks height.
- Handled uploader network errors so the upload can leave its pending state and report the failure.

#### users, menus and directives

- Refreshed the displayed avatar after an upload and added a logout action to the mobile profile menu.
- Extracted reusable menu item styles and allowed `v-focus` to be enabled conditionally.

#### files, documents, companies, logs and how-to

- Reused shared menu and item styles in the file browser and document list and improved the mobile file layout. Removed the embedded documents panel from company edit.
- Replaced `highlight.js` in the log viewer with lightweight Laravel log highlighting rendered through text bindings and removed the optional `v-hljs` directive.
- Replaced Video.js with the browser's native video player in How To.

#### google

- Updated the Google integration settings form, which renders the backend-defined Map ID field.

### Back-end

#### core, users and action-logger

- Added the login history table with role, user and datetime filtering, Excel export and an upgrade to index `logins.created_at` on existing installations.
- Added a dedicated, customizable set-password notification for newly created users. Manual password resets continued to use the reset notification, with the same reset endpoint and token broker for both flows.
- Added the delete action to the user edit form and guarded cached permission checks.
- Removed Core's dependency on `history-tracker` and moved password email previews into Core.
- Updated Action Logs to default to the newest datetime, display the resolved permission in place of the raw route column, show durations to three decimal places and support role filtering.
- Converted stored Action Logs HTTP methods to enum values and indexed queries by method, user and creation datetime.

#### api and audit

- Added API Logs with role filtering and converted API log methods to the native `Method` enum. Replaced `Calls` and `api_logs.type` with `Direction` and `api_logs.direction`, with upgrades for existing log records.
- Added optional SOAP endpoints using PHP's SOAP extension and kept HTTP endpoints on Laravel's HTTP client. Added native HTTP request options, accepted all 2xx responses and retried connection failures for endpoints that opt in to retries.
- Added configurable API error recipients through `API_ERROR_NOTIFICATION_USER_IDS`, defaulting to active administrators.
- Added actor-role filtering to Audit.

#### data-import

- Added deferred start for uploaded and attached files using `startNow: false`, explicit support for application-owned finalization through `finalizesExternally()`, and `SyncImport` for synchronous processing.
- Ran each row in a transaction on the import model's database connection. Failed row writes roll back before the error is recorded, and processing can continue with subsequent rows.
- Exposed `templateErrors()` to custom row validators so they can skip checks that depend on inputs that already failed template validation.
- Added confirmation messages to import actions and linked imported files in completion emails.

#### data-export and tables

- Added the `Retained` export status and excluded retained exports from expiry. Linked export files from completion emails.
- Added adaptive Excel chunking for sparse and dense ID ranges. Data Export supports `CustomChunkSize`, and table exports use their own `CustomExportChunk` contract.
- Added `disableImplicitSorting` for table display while retaining explicit, builder-defined and export ordering behavior. Computed table totals in a single query and added support for array values in Excel exports.
- Preserved export filenames across locales, timestamped table Excel exports and fixed JSON request filter handling.

#### image-transformer and avatars

- Moved Image Transformer to Laravel 13.20's native image service and Intervention Image 4. Added `upscaleTo()` and `toJpeg()`, preserved the default encoding quality and kept chained resizes in a single pipeline.
- Replaced generated initials JPEGs with SVGs served on request, preserving the avatar endpoint, remote avatars and stored uploads during normal requests. Added `enso.avatars.background` and the repeatable `LegacyAvatars` upgrade.

#### mails

- Introduced `laravel-enso/mails` with shared Markdown layouts (`mail::message` and `mail::message-wide`), MJML-based Blade components, brand tokens and a preview catalog. Migrated framework notifications for passwords, comments, calendar, tasks, imports, exports and API errors to the shared mail system.

#### forms, localisation, filters and helpers

- Added the `editor` metadata key for WYSIWYG fields in Forms templates.
- Extended `enso:localisation:scan` to discover selectable enum labels and values from models implementing `TranslatableAttributes`. Registered measurement units, categories and tutorial fields through their model packages.
- Made invalid intervals return the standard Enso UI exception by default. Added `ui: false` for callers that need the native interval exception.
- Improved chunk window thresholds for larger datasets. Added `GuardRelationLoad` for resource relations that must be loaded and deprecated `FiltersRequest`, `MapsRequestKeys` and `InCents`.

#### calendar, tasks, countries and roles

- Prevented overlapping runs of the scheduled calendar and task reminders.
- Exposed citizenship translations and added application role seeding support and role permission caching.

#### addresses, algolia, facebook and meili-search

- Improved the address display label and corrected the postcodes upgrade.
- Fixed creation of the integration settings record in Algolia, Facebook and MeiliSearch.

#### cnp-validator, google and pdf

- Registered the `cnp` string validation rule for Romanian personal identification numbers and improved its validation message.
- Added Google Maps Map ID to stored integration settings and exposed it as `mapId` for consuming clients. Prioritized the upgrade that restores settings columns for existing installations.
- Added image watermarking for existing PDF pages.

### Upgrade Steps

1. Confirm PHP 8.3 or later, Node 20.19 or later on the Node 20 line, and backups for the application's database and file storage. Before any Enso upgrade command, inventory avatars whose `url` is null, whose related file has MIME `image/jpeg` and whose file type points to the Avatar model. Among these, select entries with `original_name` exactly `avatar.<user_id>.jpg`. Back up the matching file contents and record their avatar, user and file IDs and storage paths. Review manually uploaded JPEGs with the same name and keep any intended uploads outside the cleanup criteria before proceeding. `LegacyAvatars` unlinks and deletes every match.
2. Set `laravel/framework` to `^13.20` and update the compatible Enso dependency set. Resolve the full Composer graph for PHP 8.3 if that is the supported floor. Install Image Transformer `^2.6` and Avatars `^4.6` through their owning dependencies or direct constraints already in the app. Remove a direct `intervention/image-laravel` requirement where it only served Enso and move any remaining direct image integration to Laravel's native service. Update Core, Users, Action Logger and Mails together.
3. Refresh compatible frontend dependencies and the Yarn lockfile. Install `@enso-ui/action-logger` where Action Logger is enabled. Align `@sentry/vue` and `@sentry/browser` with the UI 7.2 peer versions and remove the obsolete `@sentry/tracing` dependency if the application has no remaining consumers. Update custom Sentry initialization to the Sentry 10 integration API.
4. Check published configuration and local entrypoints. Add `scan.enums` and `scan.models` to any published Localisation config. Remove legacy published Markdown `mail` views and the old theme override, preserving any deliberate customization through compatible overrides or Mails tokens. Confirm Auth, Home and Default import their layout styles and resolve `@app/sass/app` before removing a global SPA style import. Keep application branding in that stylesheet. If a separate root Vite build also includes the Enso entrypoint, remove the duplicate input. Convert local Tabs styling props to Bulma classes, Card `overlay` to `loading`, and Loader size and color props to Bulma classes where used.
5. Apply the steps for installed integrations.
   - **API**. Upgrade `laravel-enso/api`, `@enso-ui/api` and installed endpoint packages together. Use releases that implement the new `Endpoint` contract, including `sunrise-sunset` 1.0.4 or later when installed. Return `LaravelEnso\Api\Enums\Method` from custom `Endpoint::method()` implementations (for example `Method::GET`). Replace `Calls` with `Direction`, update queries and reports from `api_logs.type` to `api_logs.direction`, and use the singular `apiLogMethod` frontend enum key. The upgrade converts stored methods to enum integers and renames the direction column. Recheck custom endpoints, logging and reports once it has run. Enable PHP's SOAP extension when deploying SOAP endpoints.
   - **Audit**. Upgrade the backend and frontend together to enable the actor-role filter.
6. With the new dependency set and the relevant application changes in place, run `php artisan enso:upgrade --before-migration` on existing installations, then `php artisan migrate` and `php artisan enso:upgrade`. Update custom Action Logs queries that compare stored methods to strings to handle enum values. Run `php artisan enso:tables:clear` where table template caching is enabled. Verify the upgrade status, log routes and filters, stored avatars, and the SPA build before serving traffic.

### Optional Steps

- Customize SVG fallback colors with `enso.avatars.background`. The old Laravolt background palette does not apply to SVG fallbacks.
- Preview the mail components and password emails with `php artisan enso:mails:preview` or `/enso-mails-preview`. Set logos, colors and footer content through `config/enso/mails.php` when custom branding is needed.
- Run `php artisan enso:localisation:scan` to review the newly discovered translations. Upgrade the optional model-owner packages where their database values should be scanned.
- Replace deprecated request helpers with `$request->safe()->except(...)` and `ToSnakeCase`, and replace `InCents` with explicit casts or accessors as local code is updated.

## 9.0.0

This release focuses on bringing the Laravel Enso ecosystem up to date across the full stack: Laravel 13 and PHP 8.3+ on the backend, and a modern Vue 3.5 / Vite 7 / Pinia runtime on the frontend.

It also includes a complete UI redesign pass across the active Enso UI ecosystem. The goal was not only to refresh the look and feel, but also to simplify shared ownership, replace legacy styling layers with native Bulma contracts, and standardize how applications integrate routes, stores, filters, themes, and localisation.

In parallel, we revamped the public documentation platform at `docs.laravel-enso.com`, upgraded it to VitePress 2, synchronized the package documentation surface across the ecosystem, and brought the published docs back in line with the current Enso runtime and upgrade model.

Taken as a whole, Enso 9.0.0 is one of the largest frontend/backend releases in the history of Laravel Enso.

As part of this release reset, we also intend to close the current backlog of GitHub issues and merge requests and ask contributors to open new issues or merge requests if their reports are still relevant on top of the Enso 9 line.

### Laravel 13 Compatibility

Laravel Enso 9.0.0 aligns the ecosystem with Laravel 13 and raises the minimum PHP baseline to 8.3.

### Front-end

#### ui

- completed a major UI redesign across the active Enso UI packages
- realigned shared components, tables, filters, forms, menus, settings, and shell layouts around a cleaner Bulma-first visual language
- updated the ecosystem with a clear goal of bringing the Enso frontend stack and package contracts to a current, maintainable baseline
- normalized shared styling ownership so UI policy lives in the shared UI layer instead of being scattered across package-local overrides
- retired legacy helper-class conventions such as `is-paddingless`, `is-marginless`, `raises-on-hover`, and `has-background-dark` from the shared UI baseline
- kept spacing migration explicit at the utility level: `is-paddingless` now maps to `p-0`, while `is-marginless` now maps to `m-0`
- did not introduce generic one-to-one replacements for `raises-on-hover` or `has-background-dark`; applications should remove those legacy helpers unless they still have a local app-specific reason to keep an equivalent style

#### frontend runtime

- migrated the frontend runtime from the legacy Vue CLI / Webpack / Vuex model to Vite and Pinia
- standardized the new frontend baseline around:
  - Node 20
  - Vue 3.5
  - Pinia 3
  - Vite 7
  - `@vitejs/plugin-vue` 6
  - `vue-router` 4.6
  - Bulma 1
  - Axios 1
- removed Vuex and `vuex-router-sync` from the active runtime flow
- stabilized `yarn dev --force` and `yarn build` on the new toolchain
- replaced legacy `require.context`-driven assumptions with a Vite-compatible runtime model for package integration
- introduced a clearer split for compiled frontend resources and expanded lazy loading across frontend components
- reduced shipped frontend assets and chunk sizes significantly through the new bundle split and lazy-loaded component surface

#### icons and shared UI dependencies

- modernized Font Awesome integration across the shared UI ecosystem
- upgraded the shared icon stack to the current Font Awesome 7 line
- moved shared components away from ad-hoc icon registries and toward direct icon-definition imports where runtime metadata is not involved
- kept a smaller explicit runtime icon registry only for metadata-driven icons that still come from backend state
- upgraded and restyled shared UI dependencies such as `v-tooltip` to fit the new Bulma-first runtime and styling contract
- standardized `animate.css` usage on the v4 `animate__*` convention across the shared UI surface
- added the dedicated `@enso-ui/pagination` package to give pagination its own reusable public UI surface

#### loader and skeletons

- refined the general application loader behavior and moved it into its own dedicated store
- added a reusable skeleton component to complement loading states across charts, forms, and tables

#### filters and transport

- standardized frontend request serialization for complex filter payloads
- added a global Axios `paramsSerializer` for nested GET parameters
- preserved backward compatibility where possible while making request transport explicit and consistent
- normalized Enso table boolean filters by serializing booleans as `1 / 0`
- prepared the remaining filter-related packages for the stricter transport model

#### files

- implemented frontend pagination controls for the file browser
- added page-size selection and paginated navigation to the files UI
- aligned the file browser with the new reusable pagination surface instead of keeping it on a flat unpaginated listing

#### state management and bootstrap

- introduced a clear Pinia-first store convention across the ecosystem
- standardized bootstrapable stores on a `set(payload)` convention
- centralized frontend bootstrap through:
  - `client/src/js/pinia/loadState.js`
  - `client/src/js/pinia/bootstrapStores.js`
- clarified store ownership across the shared packages instead of routing everything through `@enso-ui/ui` internals

#### routes and package integration

- aligned frontend package integration with a public-package-surface model
- local applications are expected to consume published route modules and package-owned stores instead of private `@enso-ui/ui/src/...` internals
- route and store discovery now follow the new bootstrap flow instead of the older implicit runtime model

#### themes

- replaced the older shared theming approach with a Bulma-native theming model
- moved theme ownership into `@enso-ui/themes`
- consolidated runtime shell and layout tokens into the active Bulma override layer
- removed dead theme entrypoints and legacy theme indirection
- introduced `light`, `dark`, and `system` theme behavior in the current runtime model

#### localisation

- simplified localisation ownership and file flow
- added `php artisan enso:localisation:scan` to statically discover translation keys from backend and frontend sources
- made the new localisation workflow report, deduplicate, and sync discovered keys into local JSON language files
- clarified language-file ownership and reduced the legacy mixed package/app localisation flow
- removed Arabic from the built-in shared localisation seed/fallback set in the current release

#### package ecosystem cleanup

- realigned active `@enso-ui/*` package interdependencies around explicit ownership
- moved shared package-to-package relationships out of `dependencies` and into `peerDependencies + devDependencies` where appropriate
- adopted this pattern to stop hidden nested runtime copies, make package ownership explicit, and force the host application to own the shared frontend runtime surface directly
- treated the application root as the single place where shared runtime dependencies must be installed and version-aligned
- cleaned package manifests and reduced legacy build/runtime duplication across the active frontend ecosystem
- added or completed frontend companion packages where the current release surface requires them
- started building the first meaningful layer of frontend test coverage across the active UI package surface

#### documentation

- revamped `docs.laravel-enso.com` as part of the Enso 9 release wave
- upgraded the documentation site to VitePress 2
- synchronized package documentation across the active ecosystem
- brought the published docs and migration guidance in line with the current Enso runtime, package surface, and upgrade flow

#### audits

- added the frontend `@enso-ui/audits` companion package
- introduced audit index pages and diff presenters for rendering row-level change payloads in the UI
- integrated audit rows with backend table definitions and user context so historical changes can be inspected consistently from the system route group
- positioned audits as the replacement path for the older history-tracker flow

### Back-end

#### core

- required Laravel 13 and PHP 8.3
- introduced the new store-based `ProvidesState` contract for frontend bootstrap
- replaced mutation-targeted state payloads with grouped store-targeted payloads
- updated shared state building so multiple providers targeting the same store are merged before reaching the frontend
- refactored filters for the new frontend transport and state contract

#### frontend/backend contract

- replaced the old backend/frontend bootstrap contract based on `mutation()` with a store-based contract built for Pinia
- aligned Enso backend packages to emit `{ store, state }` payloads instead of Vuex mutation payloads
- prepared backend packages that expose filters or shared frontend state for the new frontend runtime

#### files

- implemented backend pagination support for file browser endpoints
- validated the requested pagination size against the configured `paginate` options
- aligned file browsing responses with paginated metadata so the new frontend controls can consume them consistently

#### localisation

- improved localisation ownership and backend support for the new frontend flow
- added backend support for the new localisation scan command and key reporting workflow
- improved deduplication and ownership of generated localisation keys

#### audits

- added the `laravel-enso/audits` backend companion package
- exposed the audit table definition, diff payloads, and route group consumed by the new frontend audit pages
- expanded the ecosystem support for browsing historical record changes through a dedicated audits flow
- positioned audits as the replacement path for the older `history-tracker` package

#### ecosystem

- normalized dependency metadata and license files across the active Enso backend package set
- migrated supported packages from PHPUnit annotations to PHPUnit attributes
- realigned package constraints and companion package contracts for the Enso 9 release wave
- added or completed frontend companion package support where required by the new runtime
- increased backend test coverage substantially across the active Enso package set

### Upgrade Steps

To upgrade an existing Enso application to 9.0.0, use the following sequence.

#### 1. Update the platform baseline

- update PHP to at least 8.3. Our recommendation is to move to the latest 8.5.x release to benefit from the latest bug fixes and performance improvements.
- run frontend install and build steps on Node 20

#### 2. Update backend dependencies

In `composer.json`, update the platform and Enso package set to the Laravel 13 / Enso 9 compatible lines.

Align `composer.json` to the actual local application baseline used for the upgrade.

For the Enso 9 rollout documented here, that baseline came from the upgraded SolarLink application.

Required packages:

```json
{
  "require": {
    "php": "^8.3",
    "cmixin/business-time": "^1.12",
    "composer/ca-bundle": "^1.4",
    "filippo-toso/pdf-watermarker": "^1.0",
    "laravel-enso/audits": "^1.0",
    "laravel-enso/cache-chain": "^2.0",
    "laravel-enso/calendar": "^3.5",
    "laravel-enso/cargo-partner": "^1.5",
    "laravel-enso/categories": "^3.5",
    "laravel-enso/cnp-validator": "^4.0",
    "laravel-enso/comments": "^4.6",
    "laravel-enso/commercial": "^5.18",
    "laravel-enso/core": "^12.2",
    "laravel-enso/currencies": "^1.6",
    "laravel-enso/data-import": "^6.10",
    "laravel-enso/discounts": "^4.0",
    "laravel-enso/emag": "^4.11",
    "laravel-enso/excel": "^3.0",
    "laravel-enso/financials": "^4.8",
    "laravel-enso/frisbo": "^2.5",
    "laravel-enso/how-to": "^5.5",
    "laravel-enso/interactions": "^1.8",
    "laravel-enso/inventory": "^5.6",
    "laravel-enso/monitored-emails": "^1.0",
    "laravel-enso/pdf": "^2.0",
    "laravel-enso/products": "^4.15",
    "laravel-enso/questionnaires": "^3.0",
    "laravel-enso/sale-channels": "^2.6",
    "laravel-enso/smart-bill": "^1.5",
    "laravel-enso/sms-advert": "^1.6",
    "laravel-enso/tasks": "^2.5",
    "laravel-enso/ticketing": "^1.8",
    "laravel-enso/tutorials": "^5.4",
    "laravel-enso/virtual-call-center": "^1.0",
    "laravel-enso/vouchers": "^2.5",
    "laravel-enso/webshop": "^4.9",
    "laravel-enso/typesense-webshop": "^1.4",
    "laravel-enso/webshop-commercial": "^2.3",
    "laravel/framework": "^13.0",
    "laravel/horizon": "^5.0",
    "laravel/pulse": "^1.2",
    "laravel/sanctum": "^4.0",
    "laravel/tinker": "^3.0",
    "laravel/ui": "^4.0",
    "openspout/openspout": "^4.26",
    "php-http/message-factory": "^1.1",
    "sentry/sentry-laravel": "^4.0.0",
    "simplesoftwareio/simple-qrcode": "^4.2",
    "symfony/http-client": "^8.0",
    "symfony/mailgun-mailer": "^6.0"
  },
  "require-dev": {
    "barryvdh/laravel-debugbar": "^4.2",
    "brianium/paratest": "^7.4",
    "fakerphp/faker": "^1.9.1",
    "filp/whoops": "^2.1.0",
    "friendsofphp/php-cs-fixer": "^3.91",
    "laravel-enso/cli": "^5.5",
    "laravel/boost": "^2.3",
    "mockery/mockery": "^1.6",
    "nunomaduro/collision": "^8.6",
    "nunomaduro/phpinsights": "^2.13",
    "phpstan/phpstan": "^2.1",
    "phpunit/phpunit": "^12.0",
    "predis/predis": "^3.2"
  }
}
```

Then install the updated dependency set:

```bash
composer install
```

If your application still declares framework-level compatibility explicitly outside the Enso core package set, align that to the Laravel 13-compatible release line as part of the same pass.

If you are also creating or rebuilding the local MySQL database for the upgrade, prefer:

- `utf8mb4` with `utf8mb4_0900_ai_ci` on MySQL 8+
- `utf8mb4` with `utf8mb4_unicode_ci` when MariaDB compatibility is required

Also review published local Enso config files when they exist.

In particular:

- update `config/enso/files.php` to use an array-based `paginate` key for the files browser, for example:

```php
'paginate' => [20, 40, 60, 80, 100],
```

- if your test suite or parallel runners rely on isolated storage folders, update `testingFolder` to use `TEST_TOKEN` when present:

```php
'testingFolder' => env('TEST_TOKEN')
    ? 'testing-'.env('TEST_TOKEN')
    : 'testing',
```

#### 3. Update frontend dependencies

In `client/package.json`, align the application to the actual local application baseline used for the upgrade.

For the Enso 9 rollout documented here, that baseline came from the upgraded SolarLink application:

```json
{
  "engines": {
    "node": ">=20 <21"
  },
  "dependencies": {
    "@enso-ui/accessories": "^5.0.3",
    "@enso-ui/addresses": "^3.2.4",
    "@enso-ui/audits": "^1.0.2",
    "@enso-ui/auth": "^3.1.9",
    "@enso-ui/bookmarks": "^3.1.4",
    "@enso-ui/calendar": "^5.1.3",
    "@enso-ui/card": "^4.0.3",
    "@enso-ui/cargo-partner": "git+https://general:gldt-PQdLvAJzsx7EoHpfrAvM@git.xtelecom.ro/enso-ui/cargo-partner#^1.2.4",
    "@enso-ui/categories": "^4.3.3",
    "@enso-ui/charts": "^5.0.3",
    "@enso-ui/checkbox": "^4.0.3",
    "@enso-ui/clipboard": "^3.1.1",
    "@enso-ui/comments": "^4.2.5",
    "@enso-ui/commercial": "git+https://general:gKsjv8r7QhNF4LsmTm9q@git.xtelecom.ro/enso-ui/commercial#^8.0.8",
    "@enso-ui/companies": "^5.1.3",
    "@enso-ui/confirmation": "^3.1.1",
    "@enso-ui/currencies": "^5.2.3",
    "@enso-ui/data-import": "^5.6.3",
    "@enso-ui/date": "^2.1.0",
    "@enso-ui/datepicker": "^3.1.1",
    "@enso-ui/directives": "^3.1.1",
    "@enso-ui/discounts": "git+https://general:14xmfMae5zwTK4a_3ytC@git.xtelecom.ro/enso-ui/discounts#^5.2.3",
    "@enso-ui/divider": "^3.1.1",
    "@enso-ui/documents": "^4.2.3",
    "@enso-ui/dropdown": "^4.1.3",
    "@enso-ui/dropdown-indicator": "^3.1.1",
    "@enso-ui/eav": "git+https://general:sWZosuSgerhkTxvRGaz1@git.xtelecom.ro/enso-ui/eav#^2.1.3",
    "@enso-ui/emag": "git+https://general:sMtJwLxsCcJFyBYt1Z_F@git.xtelecom.ro/enso-ui/emag#^6.3.4",
    "@enso-ui/enums": "^2.1.1",
    "@enso-ui/facebook": "^3.1.3",
    "@enso-ui/files": "^5.4.5",
    "@enso-ui/filters": "^3.3.4",
    "@enso-ui/financials": "git+https://general:C3GHyrq-p1Lt-ntsVAyX@git.xtelecom.ro/enso-ui/financials#^5.3.3",
    "@enso-ui/forms": "^4.1.5",
    "@enso-ui/frisbo": "git+https://general:SyabX8yTa4xxwyxXWFdj@git.xtelecom.ro/enso-ui/frisbo#^3.2.3",
    "@enso-ui/google": "^3.1.3",
    "@enso-ui/how-to": "^5.2.4",
    "@enso-ui/interactions": "git+https://general:gldt-6MFRHUjjJ8cfnspV5m6K@git.xtelecom.ro/enso-ui/interactions#^1.6.8",
    "@enso-ui/inventory": "git+https://general:jduz_zQy6j_SSqkZAFNW@git.xtelecom.ro/enso-ui/inventory#^5.2.3",
    "@enso-ui/io": "^3.3.5",
    "@enso-ui/laravel-validation": "^3.1.0",
    "@enso-ui/loader": "^4.1.3",
    "@enso-ui/localisation": "^5.2.8",
    "@enso-ui/logs": "^5.2.3",
    "@enso-ui/measurement-units": "^5.2.3",
    "@enso-ui/menus": "^5.2.8",
    "@enso-ui/mixins": "^5.1.1",
    "@enso-ui/modal": "^3.2.3",
    "@enso-ui/money": "^3.1.1",
    "@enso-ui/monitored-emails": "^1.3.3",
    "@enso-ui/newsletters": "git+https://general:67MqXGFFW5GeY2aHYiZU@git.xtelecom.ro/enso-ui/newsletters#^1.2.3",
    "@enso-ui/notifications": "^3.2.8",
    "@enso-ui/orderable-trees": "^3.1.3",
    "@enso-ui/packaging-units": "^4.2.3",
    "@enso-ui/pagination": "^1.0.0",
    "@enso-ui/people": "^5.2.3",
    "@enso-ui/permissions": "^5.1.3",
    "@enso-ui/progress-bar": "^2.2.1",
    "@enso-ui/progress-circle": "^3.1.1",
    "@enso-ui/product-lots": "git+https://general:SrwUskak9dz2eHcasVRH@git.xtelecom.ro/enso-ui/product-lots#^3.2.3",
    "@enso-ui/products": "git+https://general:1Y3BdsoRDLzxm-eC1VSs@git.xtelecom.ro/enso-ui/products#^5.4.7",
    "@enso-ui/questionnaires": "git+https://general:gldt-7mjUYEzPQo9QyAqaMzEJ@git.xtelecom.ro/enso-ui/questionnaires#^1.1.5",
    "@enso-ui/quick-view": "^3.2.3",
    "@enso-ui/rating": "^2.1.1",
    "@enso-ui/roles": "^5.1.3",
    "@enso-ui/route-mapper": "^1.1.0",
    "@enso-ui/sale-channels": "git+https://general:5S2aFykFxaAwRdFVT5z_@git.xtelecom.ro/enso-ui/sale-channels#^3.2.3",
    "@enso-ui/scroll-to-top": "^4.1.3",
    "@enso-ui/search-mode": "^3.1.1",
    "@enso-ui/select": "^4.1.4",
    "@enso-ui/sentry": "^1.1.0",
    "@enso-ui/services": "^5.3.4",
    "@enso-ui/smart-bill": "git+https://general:RLzpytBxNcwGjNBbzAkb@git.xtelecom.ro/enso-ui/smart-bill#^1.2.3",
    "@enso-ui/sms-advert": "git+https://general:J6zBT_DMEtRts4wRWiRt@git.xtelecom.ro/enso-ui/sms-advert#^1.2.3",
    "@enso-ui/strings": "^2.1.0",
    "@enso-ui/switch": "^2.1.1",
    "@enso-ui/tables": "^4.1.4",
    "@enso-ui/tabs": "^3.1.1",
    "@enso-ui/tasks": "^5.1.4",
    "@enso-ui/textarea": "^2.1.1",
    "@enso-ui/themes": "^3.3.14",
    "@enso-ui/ticketing": "git+https://general:gldt-yR_y-bLW66fsnQF1RYiy@git.xtelecom.ro/enso-ui/ticketing#^1.6.1",
    "@enso-ui/toastr": "^3.1.3",
    "@enso-ui/transitions": "^2.1.1",
    "@enso-ui/tutorials": "^5.2.3",
    "@enso-ui/typeahead": "^4.1.3",
    "@enso-ui/typesense": "git+https://github.com/enso-ui/typesense.git#^2.3.2",
    "@enso-ui/ui": "^7.1.17",
    "@enso-ui/uploader": "^3.1.1",
    "@enso-ui/user-groups": "^3.1.3",
    "@enso-ui/users": "^3.1.5",
    "@enso-ui/virtual-call-center": "git+https://general:9X_Ln6RustAXoio3qbJC@git.xtelecom.ro/enso-ui/virtual-call-center#^1.2.3",
    "@enso-ui/vouchers": "git+https://general:gldt-t-KjXWBri5dKygE8U2SN@git.xtelecom.ro/enso-ui/vouchers#^3.2.3",
    "@enso-ui/webshop": "git+https://general:7sad5s2xPu__--STcoH2@git.xtelecom.ro/enso-ui/webshop#^4.1.3",
    "@enso-ui/wysiwyg": "^3.1.1",
    "@fortawesome/fontawesome-svg-core": "^7.2.0",
    "@fortawesome/free-brands-svg-icons": "^7.2.0",
    "@fortawesome/free-regular-svg-icons": "^7.2.0",
    "@fortawesome/free-solid-svg-icons": "^7.2.0",
    "@fortawesome/pro-duotone-svg-icons": "^7.2.0",
    "@fortawesome/pro-light-svg-icons": "^7.2.0",
    "@fortawesome/pro-regular-svg-icons": "^7.2.0",
    "@fortawesome/pro-solid-svg-icons": "^7.2.0",
    "@fortawesome/vue-fontawesome": "3.1.3",
    "@googlemaps/js-api-loader": "^2.0.2",
    "@googlemaps/markerclusterer": "^2.0.15",
    "@sentry/browser": "6.19.7",
    "@sentry/tracing": "6.19.7",
    "@sentry/vue": "6.19.7",
    "@vue-flow/background": "^1.3.2",
    "@vue-flow/core": "^1.48.2",
    "@vueuse/core": "^14.2.1",
    "@zxing/library": "^0.21.3",
    "animate.css": "^4.1.1",
    "axios": "^1.13.6",
    "bulma": "^1.0.4",
    "dagre": "^0.8.5",
    "date-fns": "^4.1.0",
    "laravel-echo": "1.19.0",
    "lodash": "^4.17.23",
    "pdfjs-dist": "2.5.207",
    "pdfvuer": "^2.0.1",
    "pinia": "^3.0.3",
    "pusher-js": "^8.4.3",
    "quagga": "^0.12.1",
    "quill": "^2.0.3",
    "quill-mention": "^6.1.1",
    "textarea-caret": "^3.1.0",
    "v-tooltip": "^4.0.0-beta.2",
    "vue": "^3.5.30",
    "vue-collapsed": "^1.3.5",
    "vue-router": "^4.6.4",
    "vue-signature-pad": "^3.0.2",
    "vue3-barcode-qrcode-reader": "^1.0.16",
    "vuedraggable": "^4.1.0"
  },
  "devDependencies": {
    "@babel/core": "^7.28.0",
    "@babel/eslint-parser": "^7.28.0",
    "@vitejs/plugin-vue": "^6.0.5",
    "@vue/compiler-sfc": "^3.5.30",
    "@vue/eslint-config-airbnb": "^8.0.0",
    "autoprefixer": "^10.4.27",
    "eslint": "^8.57.1",
    "eslint-import-resolver-alias": "^1.1.2",
    "eslint-plugin-import": "^2.32.0",
    "eslint-plugin-vue": "^9.33.0",
    "globals": "^16.4.0",
    "patch-package": "^8.0.1",
    "postcss": "^8.4.49",
    "sass": "^1.98.0",
    "sirv": "^3.0.2",
    "vite": "^7.3.1",
    "vite-plugin-static-copy": "^3.4.0",
    "vue-eslint-parser": "^9.4.3"
  },
  "resolutions": {
    "@enso-ui/cargo-partner": "git+https://general:gldt-PQdLvAJzsx7EoHpfrAvM@git.xtelecom.ro/enso-ui/cargo-partner#^1.2.4",
    "@enso-ui/commercial": "git+https://general:gKsjv8r7QhNF4LsmTm9q@git.xtelecom.ro/enso-ui/commercial#^8.0.8",
    "@enso-ui/discounts": "git+https://general:14xmfMae5zwTK4a_3ytC@git.xtelecom.ro/enso-ui/discounts#^5.2.3",
    "@enso-ui/eav": "git+https://general:sWZosuSgerhkTxvRGaz1@git.xtelecom.ro/enso-ui/eav#^2.1.3",
    "@enso-ui/emag": "git+https://general:sMtJwLxsCcJFyBYt1Z_F@git.xtelecom.ro/enso-ui/emag#^6.3.4",
    "@enso-ui/financials": "git+https://general:C3GHyrq-p1Lt-ntsVAyX@git.xtelecom.ro/enso-ui/financials#^5.3.3",
    "@enso-ui/frisbo": "git+https://general:SyabX8yTa4xxwyxXWFdj@git.xtelecom.ro/enso-ui/frisbo#^3.2.3",
    "@enso-ui/interactions": "git+https://general:gldt-6MFRHUjjJ8cfnspV5m6K@git.xtelecom.ro/enso-ui/interactions#^1.6.8",
    "@enso-ui/inventory": "git+https://general:jduz_zQy6j_SSqkZAFNW@git.xtelecom.ro/enso-ui/inventory#^5.2.3",
    "@enso-ui/newsletters": "git+https://general:67MqXGFFW5GeY2aHYiZU@git.xtelecom.ro/enso-ui/newsletters#^1.2.3",
    "@enso-ui/product-lots": "git+https://general:SrwUskak9dz2eHcasVRH@git.xtelecom.ro/enso-ui/product-lots#^3.2.3",
    "@enso-ui/products": "git+https://general:1Y3BdsoRDLzxm-eC1VSs@git.xtelecom.ro/enso-ui/products#^5.4.7",
    "@enso-ui/questionnaires": "git+https://general:gldt-7mjUYEzPQo9QyAqaMzEJ@git.xtelecom.ro/enso-ui/questionnaires#^1.1.5",
    "@enso-ui/sale-channels": "git+https://general:5S2aFykFxaAwRdFVT5z_@git.xtelecom.ro/enso-ui/sale-channels#^3.2.3",
    "@enso-ui/smart-bill": "git+https://general:RLzpytBxNcwGjNBbzAkb@git.xtelecom.ro/enso-ui/smart-bill#^1.2.3",
    "@enso-ui/sms-advert": "git+https://general:J6zBT_DMEtRts4wRWiRt@git.xtelecom.ro/enso-ui/sms-advert#^1.2.3",
    "@enso-ui/ticketing": "git+https://general:gldt-yR_y-bLW66fsnQF1RYiy@git.xtelecom.ro/enso-ui/ticketing#^1.6.1",
    "@enso-ui/typesense": "git+https://github.com/enso-ui/typesense.git#^2.3.2",
    "@enso-ui/virtual-call-center": "git+https://general:9X_Ln6RustAXoio3qbJC@git.xtelecom.ro/enso-ui/virtual-call-center#^1.2.3",
    "@enso-ui/vouchers": "git+https://general:gldt-t-KjXWBri5dKygE8U2SN@git.xtelecom.ro/enso-ui/vouchers#^3.2.3",
    "@enso-ui/webshop": "git+https://general:7sad5s2xPu__--STcoH2@git.xtelecom.ro/enso-ui/webshop#^4.1.3"
  }
}
```

Also:

- remove Vuex-centered runtime dependencies from the active app flow
- update `@enso-ui/*` packages to the versions compatible with the new runtime
- keep required shared `@enso-ui/*` peers at the app root instead of reintroducing package-local dependency links
- keep shared runtime packages at the app root so packages do not reinstall their own nested frontend runtimes

This peer-dependency cleanup is intentional.

The goal is to:

- avoid nested copies of the same runtime package under individual `@enso-ui/*` packages
- keep the dependency graph explicit at the host-app level
- reduce build/runtime conflicts caused by mixed copies of `vue`, `pinia`, `axios`, `bulma`, `pusher-js`, and Font Awesome packages
- make `yarn install`, `patch-package`, and Vite resolution more predictable

At the project root, make sure the shared runtime and peer surface is declared explicitly.

Important examples from the Enso 9 rollout:

- framework/runtime peers such as `vue`, `vue-router`, `pinia`, and `bulma`
- shared transport/runtime packages such as `axios`, `pusher-js`, and `laravel-echo`
- shared icon/runtime packages such as `@fortawesome/fontawesome-svg-core`, `@fortawesome/free-solid-svg-icons`, `@fortawesome/free-regular-svg-icons`, `@fortawesome/free-brands-svg-icons`, and the Pro Font Awesome variants when the application uses them
- Enso shared surface packages that must exist once at the root, such as `@enso-ui/ui`, plus package peers required by the app's enabled modules
- support packages that now need explicit root declaration, such as `pdfjs-dist` for `pdfvuer` and `globals` for lint tooling

Representative package-to-peer examples:

- `@enso-ui/ui` expects shared root peers such as `vue`, `vue-router`, `pinia`, `axios`, `bulma`, `laravel-echo`, `pusher-js`, `v-tooltip`, Font Awesome packages, `@sentry/*`, and the core shared `@enso-ui/*` surface it coordinates
- `@enso-ui/files` expects peers such as `@enso-ui/ui`, `@enso-ui/pagination`, `@enso-ui/filters`, `@enso-ui/dropdown`, `@enso-ui/uploader`, `pinia`, and `vue`
- `@enso-ui/forms` expects peers such as `@enso-ui/datepicker`, `@enso-ui/select`, `@enso-ui/switch`, `@enso-ui/wysiwyg`, `bulma`, `pinia`, and `vue`
- `@enso-ui/tables` expects peers such as `@enso-ui/date`, `@enso-ui/datepicker`, `@enso-ui/dropdown`, `@enso-ui/enums`, `@enso-ui/loader`, `@enso-ui/search-mode`, `@enso-ui/select`, `@enso-ui/switch`, and `vue`
- `@enso-ui/audits` expects peers such as `@enso-ui/tables`, `@enso-ui/ui`, `@enso-ui/users`, `pinia`, and `vue`
- `@enso-ui/tasks` expects peers such as `@enso-ui/filters`, `@enso-ui/forms`, `@enso-ui/select`, `@enso-ui/tables`, `@enso-ui/ui`, `@enso-ui/users`, and `vue`
- `@enso-ui/themes` expects peers such as `@enso-ui/localisation`, `@enso-ui/ui`, `bulma`, `pinia`, and `vue`

If `yarn install` warns about missing `@enso-ui/*` peers, fix that at the application root instead of moving those packages back into package-local `dependencies`.

Then install the updated frontend dependency set:

```bash
yarn install
```

If the application still carries legacy Yarn overrides from the previous toolchain, remove them during this pass.

In particular:

- remove forced `resolutions` entries that pin `minimatch` outside the version range requested by the current ESLint stack
- regenerate the lockfile after removing such overrides so `yarn install` no longer emits compatibility warnings for `minimatch`

#### 3a. Upgrade Font Awesome and shared animation usage

When upgrading an existing application from the older frontend line, treat Font Awesome and `animate.css` as explicit migration work, not as incidental dependency bumps.

For Font Awesome:

- move the application root to the Font Awesome 7 packages declared above
- stop using per-component `library.add(...)` patterns for normal static icons
- import icon definitions directly and bind them in templates with patterns such as `:icon="faX"`
- in `Options API` components, expose imported icon definitions through `data()` or `computed` before using them in templates
- keep the global runtime registry in `client/src/js/app.js` only for icons that still come from backend state, menu metadata, notification payloads, or backend-driven table/button templates
- do not move backend-driven icon names into local component imports unless the UI config itself also moves local

Important rename and compatibility examples from the Enso 9 rollout:

- `times` moved toward `xmark`
- `question-circle` moved toward `circle-info`
- `exclamation-triangle` moved toward `triangle-exclamation`
- `pencil` and `trash-alt` moved toward `pen` and `trash-can`
- `undo` now maps to the modern `faRotateLeft` export in shared form actions

Practical rule:

- static component icons should become direct icon-definition imports
- metadata-driven icons should remain in the shared runtime registry

Package exposure rule:

- when a shared `@enso-ui/*` package emits icon names through backend metadata, menu payloads, notification payloads, or table / form button templates, the package must expose those icons through a canonical `src/icons.js`
- do not keep package icon registries only under paths such as `src/bulma/icons.js` if the application bootstrap scans `@enso-ui/**/src/icons.js`
- treat missing package-owned `src/icons.js` files as owner-package defects and fix them upstream instead of compensating by growing the host app icon registry blindly

Also verify the local bootstrap for Font Awesome:

- keep root-level Font Awesome packages installed so Vite resolves one shared runtime
- avoid mixed nested Font Awesome copies under package-local `node_modules`
- if production-only icon failures appear, inspect root Vite resolution before reintroducing ad-hoc global icon registration

For `animate.css`:

- standardize local usage on the v4 `animate__*` class naming convention
- replace legacy animation class names that still use the pre-v4 syntax

For `v-tooltip`:

- the shared tooltip styling was aligned more closely with the new Bulma-first visual contract
- as a starting point, remove custom local tooltip styling and reintroduce overrides only if they are still clearly needed after the upgrade

#### 4. Reapply only app-local patches

After dependency updates:

- reapply only patches that are truly app-local
- do not keep long-term shared runtime or styling fixes in local patches if the owning `@enso-ui/*` package already exposes the correct surface

If patches were skipped during install, run:

```bash
yarn postinstall
```

#### 5. Migrate frontend stores to Pinia

Local stores should now live under:

- `client/src/js/pinia/*`

Bootstrap should now flow through:

- `client/src/js/pinia/loadState.js`
- `client/src/js/pinia/bootstrapStores.js`

Representative migration pattern:

```js
// before (Vuex)
export const mutations = {
    set: (state, { meta, user, routes, impersonating }) => {
        state.meta = meta;
        state.user = user;
        state.routes = routes;
        state.impersonating = impersonating;
    },
};
```

```js
// after (Pinia)
export const app = defineStore('app', {
    actions: {
        set({ meta, user, routes, impersonating }) {
            this.meta = meta;
            this.user = user;
            this.routes = routes;
            this.impersonating = impersonating;
        },
    },
});
```

Important convention changes:

- use Pinia stores, not Vuex modules
- use package-owned stores directly
- expose `set(payload)` for bootstrapable stores
- stop importing package bootstrap through private `@enso-ui/ui/src/...` paths when the owning package exports it directly

#### 6. Update route and store integration

Local applications should update their route and store bootstrap to match the new package-owned integration model.

In practice:

- update `vite.config.js` for the Vite-based package resolution and build flow
- align `optimizeDeps.include` with the real runtime surface consumed by your app and shared packages; in the upgraded Enso application, this specifically had to include `highlight.js`, `tiny-emitter/instance`, and `vuedraggable` so Vite prebundles their CJS / UMD entrypoints instead of serving raw modules that fail default-import interop
- install app-level peer dependencies required by the shared UI surface; for the upgraded Enso application this included `laravel-echo`, which is required by `@enso-ui/ui` as a peer dependency and must exist in the host app when websocket features are enabled
- update `client/src/js/app.js` for the current runtime bootstrap, icon policy, and global integration surface
- update `client/src/js/enso.js` to remove old compat globals and align the main frontend bootstrap
- update `client/src/js/pinia/loadState.js` and `client/src/js/pinia/bootstrapStores.js` to the new Pinia bootstrap flow
- align `client/package.json` so the `build` script runs the shared `@enso-ui/ui` `build-index` helper after `vite build`, instead of keeping an app-local duplicate of that helper
- update local route bootstrap and package route imports to consume the published modules exposed by the owning packages
- update `client/src/sass/app.scss` so it only keeps app-local branding and Bulma token overrides; do not move auth layout styling into the host app
- update `client/src/sass/enso.scss` so it wraps local styles around the shared Enso UI entrypoint instead of reintroducing legacy shared styling layers; at minimum it must import `@enso-ui/ui/src/bulma/styles/enso` and then the local `app.scss`, otherwise guest/auth pages will miss the shared Bulma / Enso base styles and render with broken form layout
- replace legacy spacing helpers in local templates: `is-paddingless` becomes `p-0` and `is-marginless` becomes `m-0`
- remove legacy helper classes such as `raises-on-hover` and `has-background-dark` from local page chrome during the upgrade unless the host app intentionally reintroduces an app-owned equivalent
- align `config/enso/localisation.php` to the new scan-based localisation contract so `php artisan enso:localisation:scan` has the expected `scan.paths`, `scan.files`, and `scan.patterns` configuration
- remove remaining assumptions that route and state ownership live implicitly inside `@enso-ui/ui`
- if your application has published Enso config overrides, align local button classes in `config/forms.php` and `config/tables.php` with the new `is-dark` default action style for a more uniform look
- if your application overrides delete confirmation text through local Enso config, align those messages with the current backend package defaults from `laravel-enso/forms` and `laravel-enso/tables`; for the Enso 9 baseline documented here, both default destroy confirmations are simply `Are you sure?`

#### 7. Migrate backend state providers

Backend state providers should no longer implement a mutation-based contract.

Replace:

```php
ProvidesState::mutation(): string
ProvidesState::state(): mixed
```

with:

```php
ProvidesState::store(): string
ProvidesState::state(): array
```

Expected payload shape:

```php
[
    'store' => 'app',
    'state' => [
        'meta' => [...],
        'user' => [...],
        'routes' => [...],
    ],
]
```

Multiple providers targeting the same store should be merged backend-side before the payload reaches Pinia.

#### 8. Review filter endpoints for the new serializer

The new global Axios serializer now:

- serializes nested objects with bracket notation
- serializes booleans as `1 / 0`
- skips empty arrays
- sends `null` values as empty values

This is especially important for filters.

Backend endpoints must stop relying on:

- JSON strings inside query params
- implicit truthiness of string booleans
- assumptions that nested request keys are always present

Prefer:

- `$request->boolean(...)` when appropriate
- explicit nullable checks for nested structures
- array/object access instead of `json_decode()` for serialized filter payloads

#### 9. Verify build and runtime behavior

Run:

```bash
yarn dev --force
yarn build
```

If needed, clear generated assets before rebuilding:

```bash
rm -rf public/assets public/.vite
yarn build
```

Then validate:

- authentication flow
- left menu and settings panel
- tables and filters
- forms
- uploads and documents
- websocket consumers
- major business pages
- dark theme / light theme / system theme behavior

### Optional Steps

- continue moving any remaining shared fixes from local patches into the owning `@enso-ui/*` packages
- continue cleaning package ownership so applications consume public package surfaces instead of private internals
- continue endpoint-by-endpoint hardening for custom backend filters that still assume legacy query conventions
- continue the shared theme/token cleanup now that the Bulma-native foundation is in place

## 8.0.0

This release focuses on aligning Laravel Enso with the latest Laravel version (v12), while continuing the effort to simplify the codebase, removing legacy patterns, and improving consistency across packages.

In this release cycle, we have also invested significant effort into rewriting and improving several private packages related to the webshop ecosystem, focusing on stability, performance, and long-term scalability.

We are also planning the next iteration to focus on upgrading the front-end stack, including adopting more modern Node.js versions and refreshing key dependencies across the ecosystem.

### Laravel 12 Compatibility

Laravel Enso is now fully compatible with Laravel 12 and includes alignment with the latest framework conventions.

### Front-end

#### calendar

- updated css

#### card
- added collapsible prop

#### categories
- improved layout

- filtered, picture url

#### files
- added thumbnail functionality

- removed duplicated data

- fixed date format

- fixed actions disappearing

#### filters

- implemented multiple enso filter functionality

- fixed interval filter clear bug

#### monitored-emails

- added test button

#### services
- added ability to add acquisition price for suppliers

#### tasks
- fixed toggle button from completed column

- refactored reminder column and centered table values

#### themes
- added min-w-0 & is-scrollable helpers

#### ui
- added force selection on search typeahead

- added ctrl space hotkey for search bar

#### users
- removed delete person ability

### back-end

#### addresses
- fixed upgrade edge case

#### api
- added laravel 12 support

- removed laravel framework dependency, already required in helpers package

- implemented UsesBasicAuth interface;

- added body and query parameters to log

#### avatars
- added laravel 12 support

#### charts
- removed laravel enso framework dependency, already required in helpers

#### companies
- added is_public_institution column

- addressed merge request discussion

- removed is_tenant column and its modifiers

- made git look up model

- improved email validation

- fixed null company route error in `mandataryIsNotAssociated()`

#### core
- added youtube to config

- migrated to Laravel 12

- improved preferences

#### data-export
- added ability to customize sheet name in async importer

#### data-import
- added flexible templates

#### dynamic-methods
- added laravel 12 support

#### enums

- added laravel 12 support

#### filters
- fixed filter init on edge cases

- removed laravel framework dependemncy, already required in helpers package

#### forms
- fixed validation when passing array to enum options

- removed laravel framework dependency, already required in helpers package

#### google
- upgraded places api

- added Referer

- added resources

- added publishing method

#### helpers
- added loan calculator

- added new vat rates

- added laravel 12 support

- refined Loan

- added multiplers helper in vat rates

#### history-tracker
- added laravel 12 support

#### localisation
- improved preferences

#### logs
- fixed edge case where file size was cached

#### image-transformer
- removed laravel framework dependency, already required in helpers package

#### people
- improved email validation

#### rememberable
- added laravel 12 support

#### searchable
- implemented search provider support

#### select
- removed laravel framework dependency, already required in helpers package

#### tables
- added fix for mappable enums

- added ability to use relation methods

- removed laravel framework dependency, already required in core package

- improved preferences

#### tasks
- added DynamicMethods and Abilities for tasks

- fixed tasks without reminders

#### track-who
- added laravel 12 support

#### upgrade
- added ability to sync roles by id during structure migration

- removed contract

- removed laravel framework dependency, already required in core package

- fixed `isText` helper

#### users
- improved email validation

#### webshop-commercial
- dropped payment methods column

- deprecated order contract

- fixed orders show

- fixed pay controller

- deprecated invoice contract

- finalized merge with webshop

- removed stripe dependency

#### webshop
- added nin field in user info form

- removed mandatory nin

- updated validation

- fixed duplicated checkout; added loading class on checkout button

- added sorts to returned products

- fixed subcategories

- added logs, attempts fix

- fixed subcategory products

- added missing attributes to returned product

- attempted to mitigate effects of duplicated callback calling

- added rating and reviewsCOunt to product resource

- added isFavourite to Product Resource

- temp fixed loading userfavs; send config productIdentifier to shared data

- fixed companies

- fixed sector display on autocomplete

- updated Addresses and Companies Controllers for new Inertia forms

- updated CreditCard Store Controller & others

- moved new frontend files back to webshop package with working hmr

- added gitignore in package public folder and addnl keys in lang ro json

- fixed decimals

- deprecated Order Contract

- replaced images path with @images

- completed account payment addresses companies layout

- deprecated StoreOrder contract

- deprecated invoice contract

- finalized merge with webshop-commercial

- extracted store in webshop commercial

- removed unused contract

- added cleanup observer

- removed view service provider

- implemented local module overwrite capability

- displayed cart sections only when the cart was not empty

- refactored forminput

- added review like and dislike functionality

- deprecated form input in account forms

- added Featured Pages Layout and Example Page with placeholder data

- removed unused Collapsible component

- refactored form input

- removed form input vue

- replaced Toastr with Session::flash for toast messages

- added recaptcha validation to all forms not protected by login

- added contact form functionality

- added activation required page

- added registration disabled message if not allowed

- added Order confirmation page content

- product page done

- payment options icons

- fixed images

- fixed recaptcha

- added recently viewed products

- implemented the new packaging unit resource

- added subscribers

- fixed: missing featuredPages shared prop causes crash

- fixed: product gallery not loading images from hardcoded ceisales url

- static Brand Catalogue page

- added Featured Categories Slider in MegaMenu

- fixed long product name popover not showing; restyled BrandPreview component

- improved brand catalogue

- made brand catalogue index section stick to top on scroll

- improved gtm usage

- reset cartStore upon logout

- fixed cart reset upon logout

- extended customisation options

- completed mobile styling

- fixed large product cards in CategoryPreview

- added empty cart message

- fixed cart page crash when address property is null

- completed add to cart feeback

- tweaked account layout

- added cart summary on icon hover

- added empty cart popup message

- completed localization

- fixed category menu toggle button nowrap

- removed duplicate / unused createOrder method

- added fastCheckOut page and extracted Account form fields into components; fixed address locality autocomplete

- added login prompt and account creation notice to fastCheckout page

- better error handling in fastCheckout page

- added ability to resolve cart response from container

- fixed add new company button

- added custom theme overrides in PrimeVue and Sass

- added svg import as component plugin; dynamic svg icons colors

- made Inertia middleware more inheritable

- implemented Sentry in new Webshop

#### emag

- deprecated is_tenant from company

#### commercial
- added default sort for all table templates; allowed editing sale payment method for default sale channel unless sales is fulfilled

- fixed stock rotation

- removed search service provider

- added ability to extend product label

- fixed label

#### financials
- Modified vatrates to new requirements for august 2025

#### inventory

- fixed table

### Upgrade Steps

To successfully upgrade to Laravel 12 and this latest version of Enso, follow these steps:

1. **Update Composer dependencies:** Update the Laravel Enso Core version in your [`composer.json`](https://github.com/laravel-enso/enso/blob/master/composer.json) file as well as any other relevant package upgrades.

   ```bash
    "laravel-enso/core": "^11.0",
    "phpunit/phpunit": "^11.0",
   ```
2. **Run composer update:** Install the new dependencies by running the following command:

   ```bash
   composer update
   ```

3. **Follow the official Laravel 12 Upgrade guide**: Refer to the [Laravel 12 Upgrade guide](https://laravel.com/docs/12.x/upgrade), making sure to also check out the [comparison tool](https://github.com/laravel/laravel/compare/11.x...12.x) and update your files accordingly.

4. **Run pre-migration upgrade:** Before migrating your database, ensure you run the upgrade preparation command:

   ```bash
   php artisan enso:upgrade --before-migration
   ```
5. **Run migrations:** Update your database structure using the migration command:

   ```bash
   php artisan migrate
   ```
6. **Run post-migration upgrade:** Complete the BE upgrade process with the final command:

   ```bash
   php artisan enso:upgrade
   ```

7. **Upgrade FE dependencies:** Complete the FE upgrade process:
    - add vue-router to transpile / optimize dependencies in [`vue.config.js`](https://github.com/laravel-enso/enso/blob/master/client/vue.config.js)
    - update minimatch using resolutions to avoid dependency conflicts

   ```bash
   run `yarn` and `yarn upgrade && yarn` in `/client`
   ```

8. **Sync configs**: Be sure to update your `.env` file with any new or updated config keys, and also update your config files if necessary:
    - update Enso's `'version' => '8.0.0',` in `config/enso/config.php` (see [config.php](https://github.com/laravel-enso/enso/blob/master/config/enso/config.php))
    - check [config](https://github.com/laravel-enso/enso/tree/master/config) for any new/missing config files or keys
    - check [.env.example](https://github.com/laravel-enso/enso/blob/master/.env.example) for any new/missing configs


## 7.0.0

This release focuses on aligning Laravel Enso with the latest Laravel version (v11), bringing significant updates and improvements. We highly recommend upgrading your base application structure to match the Laravel 11 structure to ensure full compatibility and take advantage of new features.

### Laravel 11 Compatibility

Laravel Enso is now fully compatible with **Laravel 11**. This update brings performance enhancements, security updates, and new features introduced in Laravel 11.

### Recommendations for Upgrading to Laravel 11

We strongly suggest updating your base application to the Laravel 11 structure. For reference, you can explore the changes and updates in this merge request: [Laravel Enso PR #443](https://github.com/laravel-enso/enso/pull/443/files).

In addition to that, please follow the **official Laravel 11 upgrade guide** to ensure your application’s codebase is fully aligned with the new version.

### front-end

#### addresses

- implemented additional features

#### datepicker

- added is-success prop

#### files

- removed unused code

#### forms

- added preview for wysiwyg fields to prevent unnecessary tinymce consumption

#### people

- removed extra component

#### select

- added is-success prop
- added is-warning prop

#### tables

- fixed bad timing when saving preferences
- attempted to fix filters reset
- made another fix attempt

#### textarea

- fixed behavior

#### users

- fixed reactivity

### back-end

#### action logger

- attempted to fix missing request user
- removed upgrade file

#### addresses

- added additional in label
- moved geocoding to google
- fixed casing
- removed upgrade file

#### api

- implemented as form

#### companies

- implemented dynamic methods
- removed upgrade file

#### core

- fixed various issues
- removed upgrade files
- fixed carbon usage

#### data export

- replaced deprecated box/spout with maintained openspout/openspout

#### data import

- sanitized non-utf-8 chars
- fixed failed decoding
- removed upgrade files
- improved default sort direction
- replaced deprecated box/spout with openspout/openspout

#### dynamic methods

- fixed binding for dynamic methods

#### enums

- implemented php native enum and added autodiscovery
- split enum trait into random and select
- improved search and mapping

#### excel

- replaced deprecated box/spout with openspout/openspout

#### files

- fixed icon in resource

#### filters

- improved clarity

#### forms

- fixed validation
- improved enum validation for options

#### google

- added geocoding api endpoint
- improved reviews endpoint

#### helpers

- added `tosnakecase` trait for requests validators

#### localisation

- removed upgrade file

#### select

- implemented nested pivot relations
- fixed filtration for empty values

#### tables

- fixed exporting tables with default sorts
- improved validation error for enums
- refactored validation
- avoids file write concurrency during parallel testing

#### users

- fixed user seeder

#### versions

- updated various features

### privates

#### webshop

- implemented new features like cookie consent

#### financials

- fixed upgrade inconsistencies and deprecation warnings

#### inventory

- added abilities on inventory in
- fixed various issues

### Upgrade Steps

To successfully upgrade to Laravel 11 and this latest version of Enso, follow these steps:

1. **Update Composer dependencies:** Update the Laravel version in your `composer.json` file.

   ```bash
   composer require laravel/framework:^11.0
   ```
2. **Run composer update:** Install the new dependencies by running the following command:

   ```bash
   composer update
   ```
3. **Run pre-migration upgrade:** Before migrating your database, ensure you run the upgrade preparation command:

   ```bash
   php artisan upgrade --before-migration
   ```
4. **Run migrations:** Update your database structure using the migration command:

   ```bash
   php artisan migrate
   ```
5. **Run post-migration upgrade:** Complete the upgrade process with the final command:

   ```bash
   php artisan upgrade
   ```
6. **Important! If you updated your config keys, make sure to also update your keys on the live .env**

```bash
BROADCAST_DRIVER => BROADCAST_CONNECTION
MAIL_DRIVER => MAIL_MAILER
... 
```

### Optional Steps

Depending on your current setup, you might want to consider additional steps for a more complete upgrade:

- **Upgrade your application structure:** You can take inspiration from this [PR](https://github.com/laravel-enso/enso/pull/443/files).
- **Update .env variable names:**\
  Laravel 11 introduced changes in the naming conventions for some environment variables. Review and update your `.env` file accordingly.
- **Migrate cast properties to `casts()` methods:**\
  Laravel 11 encourages using the `casts()` method for handling property casts. Review your models and migrate any property casts to the new `casts()` method for better structure and maintainability.
- **Update your custom exports if necessary:**

  This [commit](https://github.com/laravel-enso/data-export/commit/8f7baa404907875509052982b40399f7c3be56c3) deprecated box/spout with maintained openspout/openspout. Check if there are any implications which affect your local exports.

---

Make sure to test your application thoroughly after the upgrade to ensure everything works as expected with the new Laravel 11 structure and features.

## 6.0.0

This release aims to bring our ecosystem one step closer to the latest Laravel release. The primary reason for the delay was the necessity to upgrade all dynamic relations across our entire codebase to support the native Laravel Implementation. This process required extensive testing to ensure proper compatibility.

Additionally, we took this opportunity to implement support for PHP native enums alongside our existing enum implementation. This decision was mandatory for maintaining backward compatibility while also embracing the latest features offered by PHP. Integrating these two required enum implementations further contributed to the release delay.

Here are the key highlights:

- **Laravel 10**: Laravel 10 is now a mandatory requirement for the v6 release.


- **Form and Tables Packages Update**: Both packages now support native PHP Enums in addition to our custom implementation, ensuring backward compatibility.
  
- **Automatic Dynamic Relations/Methods Registration**: Dynamic relations are now registered automatically and utilize Laravel's native dynamic relation registration functionality. Dynamic methods are registered automatically as well. All dynamic methods and relations must be created under the `App\Dynamics` namespace.


### Front-end

#### accessories
- hides count if 0

#### addresses
- fixes modal multiple open/close
- improves logic segregation
- fixes default value for id in form

#### bookmarks
- fixes bookmarks

#### calendar
- removes deprecated imports
- adds colors
- fixes import

#### card
- fixes events

#### charts
- fixes rounding issue


#### checkbox
- fixes v-model use on prop


#### clipboard
- fixes size
- removes custom size


#### comments
- improves padding
- improves word break


#### companies
- adds ability to navigate to person create form from company edit form
- adds router error handler
- fixes #16


#### confirmation
- fixes attribute inheritance

#### currencies
- removes unneeded actions in store

#### data-import

- fixes rejected arg
- refactor due to `Types` enum deletion
- adds invisible & template props in import uploader
- fixes import uploader

#### dropdown
- fixes selections during transition
- adds `open-up` prop

#### files
- adds store
- adds count option on folder
- removes max width for files
- brings back `max-w`
- improves file layout
- adds `word-wrap:break-all`

#### filters
- fixes input filter clear control
- fixes v-model on input filters
- supports null in core input filter
- improves label translation
- adds `x` padding for header

#### forms
- implements custom submit path
- adds `dirtyFields` array
- adds `Confirmation` to export list
- makes all actions `<a>` instead of `<button>`
- removes confirmation modal
- extracts the new confirmation in its own component
- adds ability to pass params to select field

#### how-to
- raised limit for how to videos;

#### io
- removes redundant websockets connect
- fixes IO elapsed / remaining toggle
- improves operation template
- adds support for tasks
- makes tasks not cancellable

#### measurement-units
- makes form smaller

#### menus
- removes transition group tag from draggable
- removes unused prop

#### money
- fixes `modelValue` precision
- fixes input for values with comma thousands separator
- fixes null handling

#### notifications
- removes redundant websockets connect

#### packaging-units
- improves form

#### people
- improves edit form

#### progress-circle
- allows string progress

#### progress-indicator
- fixes missing import

#### quick-view
- fixes animation

#### select
- ignores options if is server side
- fixes searchLimit condition
- fixes objects scenario
- adds open-up prop

#### strings
- fixes #2

#### switch
- improves label slots

#### tables
- adds event on ajax/fetch error
- implements filter state handling
- fixes initial filters backup
- improves filter state handling
- implements custom css row style
- fixes mobile controls
- adds ability to toggle selectable from ui
- clears selection when selectable is toggled
- fixes space in records info -> selection details

#### tabs
- improves tab id type

#### tasks
- removes redundant websockets connect
- update error handler in selector

#### themes
- fixes avatar size
- fixes tooltip arrow
- disables light classes for dark theme

#### typeahead
- now using trim for query length
- uses invalidRegExp in template

#### ui
- fixes code style
- uses await / async in store
- improves `app-update`
- puts `app-update` indicator in its original position
- adds route getter in store
- added check for having the route in the state obj
- adds http helper in local
- fixes password reset
- adds `app-state-loaded` event
- adds option to hide/show page header
- fixes edge case where the `appUpdate` item is not present
- adds handling for `422` errors in error handler
- improves navbar item to accept array icons

#### users
- fixes user profile template

### Back-end

#### action-logger
- implements `duration`

#### addresses
- adds `name` in township rememberable keys
- adds `abbreviation` in region rememberable keys
- adds ability to update coordinates
- adds missing relations
- implements the new `geocodingKey`
- adds `Region` resource
- adds locality name to resource `Locality`
- adds `addresses` relation
- adds `Abilities` trait

#### api
- allows string type request body
- adds timeout contract
- implements mandatory validation
- helper update

#### avatar
- adds minssing `unique()` on `file_id`

#### calendar
- fixes event filtering
- adds colors

#### charts
- depreciate when helper trait

#### comments
- refactor resource alias

#### companies
- makes `fiscal_code` unique in importer
- drops `companies_reg_com_nr_unique`

#### control-panel-api
- implements `syncPermissions`

#### core
- removes superfluous enum
- removes .styleci.yml
- adds tiktok in config
- fixes email icons
- adds `noindex` meta

#### data-export
- improves export excel speed
- adds custom max contract
- adds custom count
- improves email subject for export done / export error notification
- implements `CascadesFileDeletion`
- adds missing `unique()` on `file_id`
- fixes `syncExporter`
- improves data export by extracting iteration part; adds `CustomMin` interface
- fixes edge case in iterator
- Use qualified key name instead of key name
- adds notifiables ability to export

#### data-import
- added the purge command implementation
- removes prune batches
- makes private table builder methods protected
- adds avoids deletion conflicts on import
- added upgrade; updated migration
- set batch null on import cancellation
- implements `CascadesFileDeletion`
- updated cascade deletion; added missing unique index
- when restarting an import, optionally cleanup the attached `RejectedImport`
- improves purge command; improves table builder; fixes `rejected_imports` fk
- improves purge command
- fixes `delete` method in model
- fixed old `deletable($type)` usages
- fixes rejected load
- prioritized `RejectedDataImportForeignKey` AFTER `RejectedDataImportId`
- fixes excel seeder
- Update `RejectedFileCreatedBy`
- improves excel seeder for better flexibility
- refactor due to `Types` enum deletion
- fixes missing enum
- adds cancel stuck command
- implements CSV import
- reverts example import to excel
- addresses mentions
- depreciate when helper trait
- fixes exception in `Options` service, refactor
- improves `restart` method
- adds `txt` as supported type

#### document
- implements `CascadesFileDeletion`
- fixed deletion
- fixed actions

#### dynamic-methods
- improves dynamic methods and relations functionality, wraps core laravel dynamic relations

#### files
- adds file id unique upgrade
- fixes destroy redirect
- removes file in attachable; adds `CascadesFileDeletion` interface
- fixes cascadable
- adds missing `unique()` on `file_id`
- add upgrade to drop old morphable index
- improves performance in files index
- fixed upgrade order & type (manual)
- adds missing index
- adds `type_id` & `created_at` index
- adds state for types
- improves upload controller logic
- adds `loadData` in file model
- fixes icons in type index table;
- moves `is_public` in `file_types` table
- fixes factory
- fixes browsing public files

#### form
- improves form mutators (arg handling)
- fixes args handling
- adds support for params
- adds support for pivot params & custom params
- depreciate when helper trait

#### google
- fixes encrypted columns length
- updated migrations
- addresses PR discussion
- removes static property from settings model
- adds recaptcha url field
- adds recaptcha validation rule
- improves message in recaptcha rule
- adds geocoding key

#### helpers
- adds round capability in Decimals
- adds use index ability in forceable index trait
- small refactor
- depreciate when helper trait

#### how-to
- adds minssing `unique()` on `file_id`

#### io
- improves `ioEvent`
- adds support for task
- reverted interface method return type
- uses `broadcastQueue` methods in event

#### localisation
- adds new confirmation text
- fixes translation
- improves texts

#### menus
- refactors the menu table

#### pdf
- adds filename for inline

#### people
- adds email in person resource
- implements `id_series` and `id_number` fields
- import #23
- improves factory
- remove validator
- fixes upgrade order
- Update `IdNumber`

#### permissions
- improves access-route gate to user cache

#### roles
- manages role-permissions cache
- improves cache handling
- caches permissions only in production
- improves role seeder
- reverts previous config change
- improves roles seeder
- adds user groups selector in form

#### select
- fixes pivot params with null value
- depreciate when helper trait, upgrade

#### tables
- adds properties to number
- sets decimal & thousand only when were defined
- removes money
- adds the ability to define method columns (calls method from model)
- adds method to default false meta columns array
- small refactor in filter class
- fixed error when filtering a multiple selection
- fixes internal string filters
- extracts table cache key in a method
- fixes and improves excel export performance
- fixes edge case when the writer was not initialised yet
- fixes enum export
- implements custom filtered count interface
- refactors interval logic
- fixes server side enum computation for loaded relations
- fixes strip order

#### tasks
- improves task validation

#### upgrade
- resets role permission cache
- adds tiny integer helper
- adds support for unsigned
- namespace update
- adds missing column upgrade helper
- fixes upgrade structure

#### user

- adds `isSuperior` (role) in user
- adds `canAccess` helper that caches permissions
- implements `Role::permissionList()`
- adds `appellative` getter in user

### Upgrade Steps:

1. **Sync Composer Dependencies**: Update your `composer.json` file according to [this file](https://github.com/laravel-enso/enso/blob/a80232f9fec470ed416e6dbd979f59d7fba463de/composer.json).
   
2. **Run Composer Update**: Execute `composer update` in your terminal.
   - Rename `password_resets` migrations to `password_reset_tokens`.
   - Run `php artisan enso:upgrade —before-migration` 
   - Run `php artisan migrate`.
   - Run `php artisan enso:upgrade`.


   - Change `password_resets` to `password_reset_tokens` in `auth.php` as demonstrated [here](https://github.com/laravel-enso/enso/pull/437/files#diff-66a4eb6caa45de87ad409f2f5f2d5e7dd30aacd12de32af921aa32317cf9b2e2).
   
   - Update PHPUnit XML config as seen [here](https://github.com/laravel-enso/enso/pull/437/files#diff-ae310e922c85656813bd29d9f3c9a1b87c8aaa83d924813a5b91c67b7abb3cb9).

3. **Follow the official Laravel 10 Upgrade guide**: Refer to the [Laravel 10 Upgrade guide](https://laravel.com/docs/10.x/upgrade#upgrade-10.0), making sure to also check out the [comparison tool](https://github.com/laravel/laravel/compare/9.x...10.x) and update your files accordingly.

4. **Upgrade Dynamic Relations**: Ensure all dynamic methods are under the `App\Dynamics` namespace prefix. Follow [this example](https://github.com/laravel-enso/avatars/blob/master/src/Dynamics/Avatar.php).

5. **Upgrade Dynamic Methods**: Ensure all dynamic methods are under the `App\Dynamics` namespace prefix. Refer to [this commit](https://github.com/laravel-enso/avatars/commit/047244b583af5b17d420a0beac89e4e385bd31cf#diff-5e43f518ac9126a6784660c6f5a3687f242c7011283b1803f0757567bf3f8856).

6. **Update User Factory**: Refer to [this file](https://github.com/laravel-enso/enso/blob/a80232f9fec470ed416e6dbd979f59d7fba463de/database/factories/UserFactory.php).

7. **Optional: Migrate Existing Enso Enums to Native PHP Enums**: If you wish to migrate your existing Enso Enums to native PHP enums, ensure that you use the `LaravelEnso\Enums\Traits\Select.php` Trait in order to retain compatibility with our Forms and Tables packages.

## 5.0.0

This breaking release brings the new Enso file system and upgrades all packages to Laravel 9.

The old filesystem was pretty basic and has been upgraded to something more robust by replacing the usage of polymorphic relationships with regular foreign keys (models that were using the `HasFile` trait now have a file relationship through a `file_id` column) with more features (such as favorite files) as well leaving room for future functionality.

We've taken advantage of the breaking version state, included other small changes from our backlog and made a slight change to the mechanism for locally extending package forms and tables.

Due to these changes, most packages have had a refactor and dependency list upgrade.

### Front-end

#### clipboard
- updated clipboard size

#### confirmation
- removed unneded `v-bind` from dropdown

#### directives
- improved `clickOutside.js`

#### documents
- removed `Document.vue` component, now we use `File.vue` instead

#### files
- major refactor in order to work with the new file system back-end changes
- several fixes & enhancements
- added edit ability for file name

#### how-to
- fixed uploader

#### mixins
- improved `ensoFile.js`, now it's constructor receives a `File` resource instead of a filename

#### notifications
- fixed transition group

#### tables
- cascades reset method
- implemented number formatting for nested columns

#### themes
- fixed confirmation; removes duplicated & deprecated classes

#### ui
- added `avatarKey` in store
- made content relative in default layout
- improved websockets

#### uploader
- cascades slot in `enso-uploader`
- small refactor

#### users
- fixed uploader
- fixed `v-click-outside` related bug on profile control
- improved `Avatar.vue`
- added `Url` component

### back-end
All packages have been updated with regards to:

- aligning Form builder, Table builder & Form request validation classes naming conventions, by dropping superfluous prefixes.

- when extending forms, rather than overriding the protected constant `TemplatePath` (which has now become private), we've added a protected method `templatePath()` that is used in the forms' constructor. When extending any form builders, you should override this method if you want to use another form template.

- when extending tables, note that the protected constant `TemplatePath` has now become private, and we've updated the public method `templatePath()`. When extending any table builders, you should override this method if you want to use another table template.

- due to the major files refactor, all packages that use files have been updated. `FileServiceProvider` file has been deleted and also removed form composer files.

- the new file system impact has also led to the need of changing the initial order of migrations. For this change it already exists an upgrade, but you should take a note that a lot of package migrations have been renamed.

- all migrations have been upgraded in order to  return an anonymous class by the new Laravel 9 style. This way we can avoid class name collision.

- an important note is that the old `DataImport` and `DataExport` models have been renamed to `Import` and `Export`, respectively.

#### action-logger
- updated migration style

#### addresses
- fixed seeders path
- updated migration classes

#### api
- no longer sends empty request body
- fixed api calls
- added query parameters interface

#### avatars
- refactor for the new file system
- updated migrations

#### calendar
- updated migrations

#### cli
- fixed synthax error in `Exceptions/WriterProvider.php`
- fixed template path generation for forms and tables

#### comments
- updated migrations

#### companies
- fixed seeders path
- updated migrations

#### control-panel-api
- fixed seeders path
- updated migrations

#### core
- fixed seeders path
- updated `Preference` rememberable keys
- fixed password validation when resetting password and email is missing

#### countries
- updated `eea` for United Kingdom
- fixed seeders path
- updated migrations

#### data-export
- refactor for the new file system
- updated migrations
- renamed `DataExport` model to `Export`

#### data-import
- switched order for authenticate / authorize
- refactor for the new file system
- updated migrations
- renamed `DataImport` model to `Import`
- the excel seeder has been updated, please see upgrade steps regarding this change

#### documents
- refactor for the new file system
- updated migrations

#### files
The file system has been significantly improved and has received a lot of new features, such as:
- switched polymorphic relations to one to one
- updated migrations
- a much more user friendly interface
- added edit ability for file name
- temporary link generation for 5 minutes, 1 hour or 24 hours
- improved inline preview
- allows the transformation of private files into public files and vice versa

#### filters
- fixed "doesntContain" search mode

#### google
- updated migrations

#### helpers
- small refactor

#### how-to
- refactor for the new file system
- updated migrations

#### impersonate
- updated migration;

#### localisation
- added the `Full Name` key and `RO` translation
- fixed seeders path
- updated migrations
- the localisation files have been moved from `resources/lang` directory to `lang` directory 

#### menus
- updated migrations

#### notifications
- updated migrations
- updated pusher dependency

#### pdf
- updated laravel snappy
- added `output()` to Pdf
- added return types

#### people
- updated migrations

#### permissions
- updated migrations

#### roles
- updated migrations

#### tables
- added the possibility to conditionally return a table builder using the `tableClass($request)` method in addition to the `$tableClass` property, used in the table related controllers (init, data, excel)
- fixed resource collection computor
- refactor for the new file system
- implemented number and date formating for nested columns from loaded relationships

#### tasks
- updated migrations

#### tutorials
- updated migrations

#### user-groups
- fixed seeders path

#### users
- fixed seeders path
- changed user `defaultPreferences` visibility to `protected`
- updated migrations
- updated user preferences to use cache

### Private Packages

#### webshop-commercial
- updated migration
- refactor for the new file system

#### webshop
- rebuilt assets
- updated registration form label for name to Full Name
- added default for sorting in order to address bot caching of deprecated URLs
- fixed seeders path
- updated migrations
- removed `services` as dependency
- refactor for the new file system

#### emag
- added missing branch from the `UpdateStock` listener; small job rename
- offer now uses dynamic methods
- added conditional trim
- added new `Offer::valid` scope
- added logic to delete awbs after download
- fixed `Job` location;
- updated migrations

#### hr
- fixed seeders path
- updated migrations

#### projects
- fixed seeders path
- updated migrations

#### contracts
- updated migrations

#### commercial
- updated the `UpdateStockValues` due to supllier pivot refactor
- shipping address is optional on store orders
- added fix for missing address
- made supplier query more specific
- added requests
- fixed issue due to `product_supplier` pivot id
- updated migrations
- refactor for the new file system

#### financials
- updated migrations
- refactor for the new file system

#### inventory
- `bundlePacking` cleanup
- added `withAvailable` scope on `Product`
- updated migrations

#### discounts
- updated migrations

#### wiki
- updated migrations
- refactor for the new file system

#### frisbo
- fixed seeders path
- updated migrations

#### stripe
- updated migration

#### eav
- adds `publish` method `AppServiceProvider`
- simplified `eav` validation
- removed unused model
- added default for validator, when `eav` params payload is missing
- updated migrations

#### sale-channels
- updated migrations

#### product-eav
- fixed `eav` syncing
- simplified logic; removed attribute id from values pivot
- added missing model
- fixed table PK
- added default for eav sync / Update
- fixed the `getEav` dynamic; transformed the `$product->attributes()` dynamic relationship into a method
- updated migration
- fixes import

### Upgrade steps

First and foremost, be sure the to read the official [Laravel 9 upgrade guide](https://laravel.com/docs/9.x/upgrade) to understand all implications.

* **before starting to upgrade your project, please read with attention the following step:**

Due to the major files package refactor, all the Enso package classes using files will be updated accordingly.

- publish the updated files config with `php artisan vendor:publish --tag=files-config --force`

- add your local models using files under the `upgrade` key. The syntax is: `old attachable_type name => Model::class`.

- if having several models stored under the same folder, then that folder name should be added under the `nonStandardFolders` key, so that the files could be migrated according to the new convention. The new convention is that the folder will be named as the model, written camelCase.

- if you also want to rename your folder, you'll need to specify the name change under `renameFolders` key, as `'old name' => 'new name'`.

- for all models using files, update your migrations by adding `file_id` foreign key.

```
$table->unsignedBigInteger('file_id')->nullable();
$table->foreign('file_id')->references('id')->on('files')
    ->onUpdate('restrict')->onDelete('restrict');
```

* if using the `ensoFile.js` mixin locally, when instantiating the class, you should pass a file resource object instead of a filename string

* if you're sending email notifications with mailgun and inline attaching pdf files created with the `LaravelEnso\Pdf\Services\Pdf` service, you need to use `->output()` method:
  ```
  ...
  ->attachData($invoice->output(), $this->filename());
  ...
  ```

* if locally customizing Enso package **form builders** and providing another template file, while not customizing the constructor, you should
  * change the `protected const TemplatePath = ...` visibility to private
  * override the parent's `templatePath()` method:

  ```
  protected function templatePath(): string
  {
      return self::TemplatePath;
  }
  ```

* if locally customizing Enso package **table builders** and providing another template file, you should
  * change the `protected const TemplatePath = ...` visibility to private
  * override the parent's `templatePath()` method:
```
public function templatePath(): string
    {
        return self::TemplatePath;
    }
```

* if locally extending any **table builder classes**, check your imports as names may have changed. Make sure to also check within your app service providers
* if locally extending any **request validation classes**, check your imports as names may have changed. Make sure to check within your app service providers

* note that the `DataImport` and `DataExport` models have been renamed to `Import` and `Export`. You should updated your imports accordingly.

* upgrade all package dependencies to their latest version

* if using mailgun, make sure to require `symfony/mailgun-mailer` and `symfony/http-client` by using `composer require symfony/mailgun-mailer symfony/http-client`

* update your `config` files, `.gitignore`, `Middleware` classes, `Providers`, `Exceptions/Handler.php` and `Http/Kernel.php` by following this merge request as an example https://github.com/laravel-enso/enso/pull/417/files 

* refactor your local excel seeders by implementing the following methods

```
    protected function type(): string // If the $type property is overwritten
    {
        return $this->type;
    }

    protected function filename(): string
    {
        return $this->filename;
    }

```
* if you need to customize the select options sort method, you can do so by publishing the select config using `php artisan vendor:publish --tag=select-config --force` and updating the `sortByOptions` key as needed.

* update your `DatabaseSeeder` by adding `LaravelEnso\Files\Database\Seeders\TypeSeeder` before `UserSeeder`

* if using `phpinsights`, note that there was a bug https://github.com/nunomaduro/phpinsights/issues/565. The bug was fixed, but not tagged, so you need to update your dependency to `"nunomaduro/phpinsights": "dev-master",`

* note that all all migrations have been upgraded in order to  return an anonymous class by the new Laravel 9 style. 

* update the Enso version to `5.0.0` in `config/enso/config.php`
* run `composer update` in the project's root
* run `yarn`, `yarn upgrade && yarn` in `/client` to ensure you have the latest versions and patches are applied. If necessary, update your patches
* `php artisan enso:upgrade --before-migration`
* `php artisan migrate`
* `php artisan enso:upgrade`
* `php artisan enso:upgrade --manual`
* make sure permissions are properly configured for each role and then save/refresh the roles configuration files
* as per every release, delete any local, deprecated upgrades

## 4.9.1
This minor release aims to update front-end packages to use the latest bulma syntax. It also includes many improvements and bug fixes.

### Front-end

#### auth
- fixed password confirmation bug

#### data-import
- added support for template params options in addition to source

#### directives
- simplified, improved performance & code readability of `v-click-outside`

#### io
- updated navbar-item use

#### notifications
- updated `navbar-item` use

#### roles
- improved `configure.vue` info

#### tables
- fixed bug affecting preferences saving caused by the vue3 ugrade

#### tasks
- updated `navbar-item` use

#### themes
- several deprecated helper classes such as has-margin-small, has-padding-small and their derivates have been removed
- [v-cloak] & *:focus styling is included within the package
- since v-tooltip is globally available, its css is loaded within the themes package

#### ui
- fixed dynamic navbar component registration rendering
- improved `navbar-item`; added show, hide and touch events

#### users
- fixed navbar avatar on safari

### back-end

#### core
8ee62af updated meta: removed csrf token

#### countries
b4bc27f updates eea for United Kingdom

#### data-import
- added template params options support

#### permissions
- added short name in permission resource

#### users
- fixed user preferences reset
- changed the User `storePreferences` method visibility to public

### Private packages

#### webshop
- removed deprecated css classes
- updated searchable array to use the `visibleOnWebshop` dynamic

#### emag
- added check for response error

#### commercial
- added validation on external fulfilment
- fixed typo

#### wiki
- removed deprecated css classes

### Upgrade steps
- if you're still using the deprecated css which have now been removed, you should update:
    - `has-vertically-centered-content` to `is-flex is-align-items-center`
    - `has-margin-auto` to `ma`
    - `has-margin-xxx`, `has-padding-xxx` and their derivates (top, left, etc) to their corresponding bulma counterparts (m-1, m-2, ml-1, etc). See [docs](https://bulma.io/documentation/helpers/spacing-helpers/).

      For example:
      - `has-margin-large` -> `m-3`
      - `has-margin-top-large` -> `mt-3`
      - `has-margin-right-small` -> `mr-1`
      - `has-margin-bottom-medium` -> `mb-2`
      - `has-margin-top-small` -> `mt-1`
      - `has-padding-left-large` -> `pl-3`
      - `has-padding-large` -> `p-3`
      - `has-padding-medium` -> `p-2`
      - `has-margin-top-medium` -> `mt-2`

- remove `[v-cloak]`, `*:focus` &  `@import 'v-tooltip/dist/v-tooltip';` from `client/src/sass/enso.scss`

- update the Enso version to `4.9.1` in `config/enso/config.php`

- run `composer update` in the project's root

- run `yarn`, `yarn upgrade && yarn` in `/client` to ensure you have the latest versions and patches are applied. If necessary, update your patches

- `php artisan enso:upgrade --before-migration`

- `php artisan migrate`

- `php artisan enso:upgrade`

- as per every release, delete any local, deprecated upgrades

## 4.9.0
This release upgrades the UI to Vue 3 and also includes under the hood refactor
for a few core components. We've tried to maintain overall component compatibility
and done our best to document the breaking changes.

Depending on how complex the UI for your project is, the upgrade may take
anywhere from a 1.5h to many days, so please take your time to go through the Enso changelog,
especially the upgrade steps AND also the Vue3 upgrade guide linked below.

### Front-end
All packages have had their dependencies and dev dependencies updated and pruned.
Many packages have had linter recommended fixes.

#### filters
- the `DateIntervalFilter` & `EnsoDateIntervalFilter` components have been retired

#### laravel-validation
- added an `all()` method, that returns all errors

#### pull-to-refresh (new)
This a new Enso package, forked from [lakb248/vue-pull-refresh](https://github.com/lakb248/vue-pull-refresh)
and updated to work with Vue3.

#### select
- fixed element deselection when the select was used in 'object' mode

### Private packages

#### inventory
- aligned products index page style & updated table filters/state

#### commercial
- updated the invoice issuing routes
- improved items display

#### emag
- fixed auto pricing controls
- fixed auto pricing conditions
- updated emag dependent filters to auto clear when deactivating emag
- fixed can-access usage; improved Emag.vue
- added new product filters for emag offers; added new visual indicator for "genius"

#### products
- small fix for products index styling

#### webshop
- form cleanup

### Back-end

#### categories
- fixed ordering bug

#### core
- updated state Meta: removed csrf token

#### localisation
- removed the expanded sidebar key (cleanup)

#### tables
- fixed excel export on all scenarios
- fixed authenticates on export
- fixed style
- updated to allow sortable for nested columns (should be used carefully);
- extracted Computor from Data
- improved excel export -> fetcher needs to be redesigned
- improved excel preparing

#### tutorials
- updated form to use the new `permissions.options` route

### Private packages

#### commercial
- updated addresses logic for the sale form
- fixed status filter
- improved stock values computation
- removed created/updated_by fields from being exportable
- bugfix: only perform invoice cancellation if invoice exits
- implemented the possibility to enable per sale channel opt-in/out for sale notifications
- fixed acquisition price in stock values Computor
- removes unneeded relation loads; fixed style

#### commercial
- removed the back button for the modal form

#### eav
- fixed group & attribute reordering bug
- small Attribute factory fix

#### emag
- fixed missing return
- refined stock management
- improved code to keep the local offer in sync with the emag remote offer on each upload
- improve order flow for edge cases when API is down

#### frisbo
- added order update webhook endpoint,
  append product lot to product name and order notes
- small refactor
- added logging for api callbacks
- expiration date flow enhancements


### Vue Migration Build
In order to migrate a project, we will use the [Vue3 Migration Build](https://v3.vuejs.org/guide/migration/introduction.html#migration-build) as an intermediary step, upgrade the code to make it Vue3 compatible, then finally switch to the regular Vue3 build.

Please read the official documentation linked above, so you have a better understanding of the process.

In order to use the migration build, it needs to be imported and configured:
- in `client\package.json`: `"@vue/compat": "^3.2.20",`
- in `vue.config.js`, within the `chainWebpack` config:
    ```
        config.resolve.alias.set('vue', '@vue/compat');
        config.module
            .rule('vue')
            .use('vue-loader')
            .tap(options => ({
                ...options,
                compilerOptions: {
                    compatConfig: {
                        MODE: 2,
                        COMPILER_V_BIND_OBJECT_ORDER: false,
                        COMPILER_IS_ON_ELEMENT: false,
                    },
                },
            }));
    ```
- in `client\src\js\enso.js`:
    ```
    Vue.configureCompat({
        RENDER_FUNCTION: false,
        INSTANCE_LISTENERS: false,
        COMPONENT_V_MODEL: false,
        ATTR_FALSE_VALUE: false,
        INSTANCE_ATTRS_CLASS_STYLE: false,
        TRANSITION_GROUP_ROOT: false,
    });
    ```

The package & snippets are already present in the Enso release, but they will be commented out, so in order to enable the migration build, open the relevant files and uncomment the blocks above.

Note that the compiler migration build flags belong to the `vue.config.js` file and require the restart of HMR (if using it) while all other flags belong to the `client\src\js\enso.js` file.

### Vue Dev Tools
For Vue3, a new browser devtools [plugin](https://chrome.google.com/webstore/detail/vuejs-devtools/ljjemllljcmogpfapbkkighbhhppjdbg?hl=en) is needed and can be installed along side the Vue2 plugin.

### Upgrade Steps
In addition to upgrading the Enso UI to make it Vue3 compatible, we've also made some other changes to a few Enso components some of which may impact your local code.

- update the following files with the latest versions
    - `.babel.config.js`
    - `.eslintrc.js`
    - `vue.config.js`
    - `client\src\js\enso.js`
    - `client\package.json`
    - `client\src\sass\enso.scss`
- enable the migration mode, as noted above
- run `yarn && yarn upgrade` and start HMR
- you should be able to login into the application and will probably have some (lots of) errors and warnings
- the deprecated `legacyBuild` flow for building the application state has been removed entirely [store.js](https://github.com/enso-ui/ui/pull/86/files#diff-9a955348077f36a44db6037a09c7bb930a0c657685072b2e9cb4acafd1cf4e52)
- we have aimed to remove global components and instead import them for each use case
    - the `fa` component is no longer global and needs to be imported locally, where used
        ```
        import { FontAwesomeIcon as Fa } from '@fortawesome/vue-fontawesome';
        ...
        components: { ..., Fa, ... },
        ```
    - the global `http` axios alias is no longer available,
      instead it should be injected as required:
      Update:
      ```
      myMethod() {
          axios.post(...);
      }
      ```
      to
      ```
      inject: ['http']
      ...
      myMethod() {
          this.http.post(...);
      }
      ```
- if using any `@hook:...` hooks, replace all usages with `@vnode-...` [docs](https://v3.vuejs.org/guide/migration/vnode-lifecycle-events.html)
- in all of your renderless components you can set the `inheritAttrs: false,` attribute to eliminate warnings about inherited attributes
- `$listeners` has been removed / merged into `$attrs`. See [docs](https://v3.vuejs.org/guide/migration/listeners-removed.html)

  You need to remove `v-on="$listeners"` usages.
  Note that in such cases, you will probably need to cascade events, either directly or via `v-bind="$attrs"` if applicable.

- `$scopedSlots` property is removed and all slots are exposed via `$slots` as functions. See [docs](https://v3.vuejs.org/guide/migration/slots-unification.html#overview).

  You should replace `this.$scopedSlots.xxx` with `this.$slots.xxx` in your render functions
- update the slot syntax, by replacing `v-slot:xxx`  with `#xxx`
- if you are still using the deprecated named / scoped slot syntax, update it to the latest syntax first (which is already supported in 2.6)
  For example, replace
    ```
    <template slot-scope="{ count }">
    ```
  to
    ```
    <template #default="{ count }">
    ```    

- the `beforeDestroy` hook has been renamed to `beforeUnmount` - you should replace all usages project wide. See [docs](https://v3.vuejs.org/guide/migration/introduction.html#other-minor-changes)
- when using `$el` within components, ensure that there is a single root within the element (e.g. `<div>`)
- when emitting events in components (e.g. `$emit('click')`), it is recommended to declare/list the emitted events:
    ```
    emits: ['click'],
    ```
- for components, the `value` property has become `modelValue` and the `input` event has been replaced with `update:modelValue`. See [docs](https://v3.vuejs.org/guide/migration/v-model.html#overview)

  When listening on 'value' changes on components, you need to replace `@input="xxx"` with `@update:model-value="xxx"`.
  In Vue3 you can also have multiple v-model bindings on the same component. See [docs](https://v3.vuejs.org/guide/component-custom-events.html#multiple-v-model-bindings)
- in all of your renderless components you can set the `inheritAttrs: false,` attribute to eliminate warnings about inherited attributes
- note that in Vue3 you can no longer programmatically destroy components as the `$destroy()` method has been removed. See [docs](https://v3.vuejs.org/guide/migration/introduction.html#removed-apis)
- HTML bound attributes such as `:disabled` will be rendered as `disabled="false"` for false values, and if you need to not have them rendered, the bound attribute value needs to be evaluated to `null` or `undefinded`. See [docs](https://v3.vuejs.org/guide/migration/attribute-coercion.html#_3-x-syntax)
- if using watch on arrays, you need to add `deep: true` otherwise the callback may not be triggered. See [docs](https://v3.vuejs.org/guide/migration/watch.html#overview)
- you no longer need to use `$set` & `$delete` to manage object attributes in order to keep responsiveness, you can use regular JS syntax. See [docs](https://v3.vuejs.org/guide/migration/introduction.html#removed-apis).
- if asynchronously loading components, the syntax has changed. See [docs](https://v3.vuejs.org/guide/migration/async-components.html#overview).
- transitions have suffered a few changes. See [docs](https://v3.vuejs.org/guide/migration/introduction.html#other-minor-changes)
- the render function API has changed. See [docs](https://v3.vuejs.org/guide/migration/render-function-api.html#overview)
- if using `DateFilter` or `EnsoDateFilter` please note:
    - the `default` property has been removed
    - the `disabledOptions` property has been renamed to `excluded`
    - the `default` property has been removed
    - value/v-model has become `filter`
    - using `v-model` for `filter` & `interval` is now required

  For example, replace
    - `v-model="params.dateInterval"` with `v-model:filter="params.dateInterval"`
    - `:interval="intervals.products.date"` with `v-model:interval="intervals.products.date"`

  where the attributes look like this
    ```
    params: {
        dateInterval: 'thisMonth',
    },
    intervals: {
        products: {
            date: {
                max: null,
                min: null,
            },
        },
    },
    ```

- if emitting/listening to global events, you should import and refactor to using the `eventBus` instead. See [docs](https://v3.vuejs.org/guide/migration/events-api.html#_2-x-syntax).
    ```
    import eventBus from '@enso-ui/ui/scrc/core/services/eventBus';
    ...
    eventBus.$emit('my-event');
    eventBus.$on('my-event', this.myHandler);
    ```
- the `<modal>` component no longer needs a `portal` attribute/property, and you should delete all its usages
- the `AutosizeTextarea` component has been updated and no longer needs to wrap around a textarea. Update:
    ```
    <autosize-textarea>
        <textarea v-model="..."/>
    </autosize-textarea>
    ```
  to
    ```
    <autosize-textarea v-model="...">
    ```
- filters are no longer supported, refactor as needed (you may use methods instead). For example, update:
    ```
    {{ value | numberFormat(2) }}
    ```
  to
    ```
    {{ numberFormat(value, 2) }}
    ```

- if you're using the automatic component registration, the syntax has changed from
    ```
    Vue.component('navbar-notification', Notification);
    App.registerNavbarItem('navbar-notification', 300, 'core.notifications.count');
    ```
  to
    ```
    App.registerNavbarItem('navbar-notification', Notification, 300, 'core.notifications.count');
   ```
- the `v-tooltip` library has been updated:
  Import has been updated from
    ```
    import { VPopover } from 'v-tooltip';
    ```
  to
    ```
    import { Dropdown } from 'v-tooltip';
    ```
  Component has been updated:
    ```
    <v-popover trigger="hover"
    ```
  to
    ```
    <dropdown :triggers="['hover']"
    ```
  The slot name has been updated:
    ```
    <template v-slot:popover>
    ```
  to
    ```
    <template #popper>
    ```
- we've switched to the standard (non compatibility) syntax for the animate animations. You should prefix animate related classes with `animate__`.
  For example, update:
    ```
    <enso-form class="box animated fadeIn">
    ```
  to
    ```
    <enso-form class="box animate__animated animate__fadeIn">
    ```

  Alternatively, refactor using transition components.

### Moving forward from Migration Build

Once you've migrated your local pages/components and packages,
you may switch from the migration build to the regular Vue3 build.

- remove the customization from `vue.config.js` i.e. the code related to @vue/compat
    ```
    config.resolve.alias.set('vue', '@vue/compat');
    config.module
        .rule('vue')
        .use('vue-loader')
        .tap(options => ({
            ...options,
            compilerOptions: {
                compatConfig: {
                    MODE: 2,
                    COMPILER_V_BIND_OBJECT_ORDER: false,
                    COMPILER_IS_ON_ELEMENT: false,
                },
            },
        }));
    ```
- remove the compatibility customization to `client\src\js\enso.js`
  ```
  Vue.configureCompat({
      RENDER_FUNCTION: false,
      INSTANCE_LISTENERS: false,
      COMPONENT_V_MODEL: false,
      ATTR_FALSE_VALUE: false,
      INSTANCE_ATTRS_CLASS_STYLE: false,
      TRANSITION_GROUP_ROOT: false,
  });
  ```
- remove the `"@vue/compat": "^3.2.20",` dependency from `client/package.json`
- run yarn, rebuild etc.

### Known issues
- in development, you will have warnings about `Unexpected mutation of ... prop vue/no-mutating-props` 
which can be ignored for now
- the [vuejs/vuex-router-sync](https://github.com/vuejs/vuex-router-sync)
  has an unresolved [issue](https://github.com/vuejs/vuex-router-sync/issues/102)
  that, at the time of writing, requires a patch package to fix
- the Chrome devtools plugin is at v6.0.0-beta.21 (pre-release) and may throw
  a lot of errors such as `Timed out getting app record for app` which should not
  affect application functionality


## 4.8.2
This aims to be the last minor release before upgrading to Vue 3 and includes many improvements, bug fixes and also several new features.

### Front-end

#### addresses
- implemented google package

#### algolia (new)
- implemented settings package for Algolia

#### bulma
- added toggle filters
- added users as dependency

#### charts
- updated `Chart.vue`
- updated dependencies
- fixed chart instance usage
- brings back default options
- added `shortNumber` filter

#### data-import
- improved UX for disabled exports

#### emails
- updated syntax and eslint config

#### enums
- updated dependencies and `.eslintrc.js`

#### files
- small refactor in index
- removed redundant chart option

#### filters
- added toggle filters
- added dirty to filter-state
- improved dirty watcher in filter state

#### forms
- added the ability to reload based on a be flag
- exposed `undo()`

#### google
- fixed missing icon import

#### meili-search (new)
- implemented settings package for MeiliSearch

#### mixins
- fixed edge case with re-rendering login form after logging in

#### mobile-app
- added `.eslintrc.js`
- updated `.gitignore` and dependencies

#### range-slider (new)
- Vue Range Slider based on `noUiSlider`

#### route-mapper
- updated dependencies
- updated `.eslintrc.js`
- refactored the mapper class; fixed bug related to optional params; improved logic/flow

#### scroll-to-top
- fixed bottom margin

#### search-mode
- renamed `algolia` to `searchProvider`

#### select
- fixed multiple select value mutations when using state options

#### sentry
- updated dependencies and `.eslintrc.js`

#### strings
- fixed slug generation issue to handle cases when `regEx` matching had no actual matches

#### tables
- improved key in table header
- reflected filtered state
- added missing `mr-1` in controls
- added `danger` on filter flag
- added support for dropdown actions
- added debounce for filters

#### themes
- added `has-margin-auto`
- removed `bulma-checkradio`
- updated `bulma-extensions` dependency
- imported minimized css from `bulma-extensions`

#### typesense (new)
- typesense integration for laravel-enso

#### ui
- added `integrations.js`
- improved app update notification
- updated `AppUpdate.vue`
- fixed app update `v-if`
- made app update dropdown always visible
- improved internal `AppUpdate` flow; fixed issue with showing the modal
- updated bulma-extensions dependency

#### users
- fixed user profile level margin

### back-end

#### activity-log
- updated for php 8
- updated `.styleci.yml`

#### addresses
- deprecated google config key, uses settings from google package
- improved validation for case when postcode exists in the DB, but for a different country
- improved postcode validation
- added GBR addresses
- added `Geocoding` service; updated `Coordinates` to use the new service

#### algolia (new)
- implemented settings package for Algolia

#### api
- implemented custom headers
- added a throttle helper
- added `toJson` method to the api resource
- improved adding headers to the request
- added request duration logging
- updated api logger
- decreased duration column size
- removed nullable from duration
- added public `apiEnabled: bool` on Action
- improved exception message
- updated method visibility

#### avatars
- made the avatars generators configurable

#### categories
- added options endpoint
- removed unneeded attribute
- added categories import
- added sync queue for the categories import; if needed, template can be locally customized

#### charts
- refactored to `chartjs 3`
- fixes default tooltip config
- implemented backend `shortNumbers`
- fixed horizontal chart

#### cnp-validator
- updated `CnpValidator.php`
- required php 8
- updated `strlen` usage to `mb_strlen`

#### companies
- fixed company fiscal code in factory
- added queue sync for the companies import; if needed, template can be locally customized
- updated import, added new attributes
- added fiscal code to rememberable keys

#### control-panel-api
- fixed stat class

#### core
- added structure for integrations
- improved app update event
- added a `Login` trait to work with the latest changes in laravel-ui
- fixed login test for the new guard config attribute in `sanctum.php`

#### countries
- updated eea for United Kingdom

#### data-import
- fixed the Template's notifies method

#### documentation
- added route mapper docs stub & mention about transpiling

#### filters
- renamed `algolia` to `searchProvider`; improves searchProvider results

#### google (new)
- implemented settings package for Google

#### helpers
- updated searchable trait
- added production check
- configured styleci for php8
- updated Searchable trait due to new Algolia package
- updated price computor constructor and vatPercent use
- fixed searchable for extended / binded models
- added support for meilisearch in searchable
- removed deprecated searchable trait
- fixed `Obj casts:` set method now performs json encode
- fixed `Cash` label
- updated `codesize/phpmd` config rules for constant naming
- removed `Sleep`
- added new min max utility methods to Decimals

#### localisation
- updated texts, added new keys & translations
- added missing cleanup for the language update test
- added missing php dependency
- made seeder reusable in local projects

#### logs
- improved logs collection to handle archives
- fixed tests

#### meili-search (new)
- implemented settings package for MeiliSearch

#### phpunit-pretty-print
- updated strlen usage to `Str::length`

#### select
- opened up flexibility on Options Service instantiation from `OptionsBuilder`

#### tables
- added support for dropdown actions
- resolved resources from service container
- updated template

#### tasks
- fixed export error

#### typesense (new)
- new typesense integration for Laravel Enso

#### unit-conversion (new)
- new unit converter utility classes for Laravel Enso.

#### upgrade
- added `getLength` in `Column`
- added `exists()` helper for table
- updated upgrade status to address change in `Symphony` console table
- ignored upgrades from namespaces that are not within autoload

### Private packages

#### webshop-commercial
- added webshop searchable array
- maked default ranking 0 in search provider data
- replaced the product dynamic method `WebshopSearchableArray` with a simple service
- updated flow for `webshopDiscount`; now we no longer fall through to general supplier discount but use webshop company if no specific cliend discount exits
- used float casts for searchable attributes
- updated webshop order implementation
- fixed class path and deprecated `Online`

#### webshop
- moved search provider product index to webshop from algolia
- hides price and discount when no stock available
- removed `webshop-shadow` role
- added `isActive` to the `BaseFilters@facets` array (excluded facets)
- moved searchable attributes to webshop from webshop commercial
- updated contract & account order actions
- updated `BaseFilters.php`
- added availability filters
- updated discount observer
- hides empty filters
- added price filter
- added `priceFiltered()` getter
- added services for search providers
- removed `PaymentMethods` enum;
- added payment config
- added default sorting to newest
- builded the new price filter
- implemented most popular sort
- various fixes, improvements and refactors

#### emag
- refactored add invoice -> upload invoice
- refactored product index use
- removed `ValidateStoreRequest` request, `MissingOffer` notification, deprecated `parents()` setter call, measurment units implementation, checker scopes & methods, recheck & cleanup flows and  `notSyncedYet` scenarios branch
- offer download throws exception on error; categories sync service deletes any old emag categories
- updated order flow: now stopping before generating awb if not fully reserved
- emag categories now have parent id
- implemented awb schedule
- added vat id to the offer update resource and conversionable unit Enums
- updated `CreateCategoryEmagCategoryPivotTable` and `CreateEmagOffersTable` migration
- now an offer is made inactive when we do not have stock
- removed deprecated `NullableCategoryId` upgrade
- added `emagDiscount()` dynamic for services, new headers to all emag requests and check for sync / when not empty
- log now also sends email notification; added checker jobs failure handling
- made the buy button rank array key `optional`
- set number of offers & best offer sale price as nullable
- renamed `last_checked_at` to `checked_at`
- added check for the presence of the emag settings table for further scheduling
- refactors `fetchPicture(s)` to `downloadPictures`
- added new emag status
- added upgrade to drop offers `discount_percent`
- removed `auto_pricing` from the `Offer` table resource and urls from the settings form and migration
- removed download after each operation; updated offer fill, using DI resource, new genius column
- added upgrade for removal of old settings url columns
- added commands for activation/deactivation of the emag api
- various fixes and improvements

#### commercial
- enabled cancel
- removed sort by `created_by/updated_by`
- removed By columns from being searchable
- added limit for product labels
- updated products template
- refactored `grn` to `goodsReceivedNote`
- added `bulkStockRemoval`
- added limit and ordering for bulk stock removal;
- updated sale cancellation policy to exclude invoiced sales
- added locks
- updated limit to cover all cases
- allowed sale fulfill, on default channel & internal warehouses when missing address
- renamed `externallyFullfilled`
- added quick fix for sales payment form
- added awb schedule validation and internal code to typeahead controller
- added serializeDate to models and cast to settings
- reverted schema check
- made settings `warehouse_id` nullable to avoid seed / provider / schedule issues
- updated awb generation schedule to 06:00
- various fixes, refactors and improvements

#### financials
- date is now required for client payments
- fixed payment due date logic; updated tests
- fixed case when no serial is given
- refactored code 
- due date fixes
- added date serialization customization for all relevant models
- updated client invoice form


#### inventory
- removed manual upgrade from the `INsLot` upgrade
- fixed reservations count for `Reservations.vue` update
- added `inventoryIn` locks as required to avoid over-reserving
- extracted to services
- added `is_bundle` check
- removed App make from the Inventory interface
- fixed update available emitting

#### discounts
- refactor for import
- added reset
- improved client product discount importer
- fixed missing param

#### frisbo
- converted eav grams to kg when publishing product
- updated resource to use the new unit conversion package; added validation
- updated product bundle resource to correctly use bundled quantity

#### eav
- added a public `searchableKey` method on the attribute
- improved `eav` filterable searchable key
- small `Attribute` factory fix

#### product-eav
- replaced the `EavSearchableArray` dynamic product method with a simple service class
- updated searchable array
- improved facets
- added search provider integration
- fixed import

### Upgrade steps

* update the Enso version to `4.8.2` in `config/enso/config.php`
* run `composer update` in the project's root
* remove the `bulma-extensions` patch
* run `yarn`, `yarn upgrade && yarn` in `/client` to ensure you have the latest versions and patches are applied. If necessary, update your patches
* after `yarn upgrade`, update `vue.config.js` by adding `@enso-ui/route-mapper` package under `transpileDependencies` key
* `php artisan enso:upgrade --before-migration`
* `php artisan migrate`
* `php artisan enso:upgrade`
* as per every release, delete any local, deprecated upgrades
* update all models having forms with date fields, by adding the following method:  
```
protected function serializeDate(DateTimeInterface $date)
    {
        return $date->format('Y-m-d H:i:s');
    }
```
Make sure you have set the `$dates` property.

## 4.8.1
### Front-end
For most of our frontend packages we've added router error handling.  

#### addresses
- fixed case when address does not have locality/city

#### charts
- updated `Chart.vue`

#### companies
- refactored `slot-scope` to `v-scope`

#### control-panel
- improved layout
- fixed index and stat value format

#### datepicker
- fixes edge case when attempting to change value during picker reset

#### forms
- clears errors before autosave

#### mixins
- added `413` error code handling

#### modal
- fixes modal and modal template

#### notifications
- fixed `Notification` component registration for cases where we might revoke the default notification permission

#### products
- fixed small bug due to being unable to create slug when name is null
- reverted check for null, and moved it to the slug method

#### sentry
- added ingored errors (for `ChunkLoadError`)
- added `UnhandledRejection` to ignored

#### strings
- added string validation
- casted args to string
- refactored strings
- updated methods to also handle null parameters, in which case they return an empty string

#### tables
- fixed number formatter when `fullRecordInfo` is false
- added ongoing request cancel in before destroy to avoid various timing errors; fixed and refactored `NumberFormatter`
- renamed method in number formatter

#### typeahead
- added `force-selection`

#### ui
- adds sentry context
- removed duplicated filters
- fixed navbar item registration
- fixed text in dark theme on error pages
- added maintenance mode page
- fixed router error handler; improved middleware

#### users
- fixed user profile layout

### back-end

#### action-logger
- refactors action logger middleware
- updates `.styleci.yml`
- removes redundant argument

#### addresses
- fixed code style

#### avatars
- improved `gravatar`; renamed observer to `User`

#### companies
- added company fiscal code request validation

#### control-panel
- drops org url 
- adds sentry org to config
- improves config, adds env vars
- fixes return types; refactors switch to matches
- updates id signature & implements id provider
- adds `is_active` in table builder for apps

#### control-panel-api
- improves middleware registration
- extracts api middleware group in the api package
- improves database sensor
- removes digits for request monitor
- improves request monitor
- extracts id provider
- improves logic; adds danger class for outdated versions
- fixed type in Services\Statistics

#### control-panel-common
- added missing return types in contracts
- added `IdProvider` abstract class

#### core
- `.gitIgnore`
-  adds alias for `ensure-frontent-requests-are-stateful` middleware
- extras middleware registration in separate provider
- updates `.styleci.yml`
- style update
- removes `core-api` route group
- improves `Logout` trait to work with non spa env
- reverts logout
- New State logic - customization flexibility #393
- used `App::make` instead of new for providers instantiation for flexibility on customizing states.

#### data-export
- fixed export error notification
- added custom row action contract

#### forms
- fixed section visibility set automatically to visible in the builder

#### helpers
- added `forceable` index
- added cascades observers trait

#### localisation
- updated translations for `webshop` reviews
- added php version 8 for styleci cfg

#### roles
- improved syntax in config writer

#### select
- Options ordering - more sorting flexibility. #46
- created new select config option 'sortByOptions' for controling Select Options sorting.
- used new config 'sortByOptions' inside Options get method


#### sentry
- added prefix for recent exceptions; added `dedupeInterval` in publisheable config

#### tables
- fixed button name check (needed only for row)
- fixed tests

#### users
- added policy fixes
- implemented cascades observers

### Privates

#### webshop-commercial
- updated middleware names

#### webshop
- added exception when attempting navigation to unavailable pages; fixes #46

- removed log

- updated cookie consent blade

- cleanup of unused routes; added local auth middleware instead of package

- customized verifiy active state for webshop

- makes product filters a partial;

- built with latest sentry version

- disabled the form  button after submitting a review to avoid double clicks

- updated the Review Submitted notif to include the product name

#### emag
- handled setting attribute for when value is array; ref #30

- updated offer generation for bundle

- updated new offer resource for bundle products

- updated resource re:ean for packages

#### financials
- updated flow

- removed hard coded logic for shipping service in XML generation

#### wiki
- fixes login route

- adds verify active state


#### frisbo
- adds bundle publishing ability

#### api
- added logs
- adds core-api midleware group

#### fetcher
- updates gitlab ci and vue.config

- increased the timeout limit

### Upgrade steps

To upgrade:

- run `composer update`
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest package versions and patches are applied. If necessary, update your patch files.
- `php artisan enso:upgrade --before-migration`
- `php artisan migrate`
- `php artisan enso:upgrade` to execute the upgrades
- make sure permissions are properly configured for each role and then save/refresh the roles configuration files
- update the Enso version to `4.8.1` in `config/enso/config.php`

## 4.8.0

This new release adds the possibility for back-end packages to publish their own state to the front-end as well migrates the framework & packages to PHP 8.0. Where applicable, updated packages to take advantage of the new language features.

### Front-end

Most of the packages received a dependency list cleanup.

#### bulma
- added enhanced progress indicator
- added `ProgressIndicator` component export

#### charts
- fixed labels update on structure change
- added `display` function prop

#### enums
- renamed the internal `i18n` attribute to `_i18n`, to avoid potention conflicts with enum keys

#### financials
- fixed supplier invoice index layout

#### localisation
- improved store module

#### products
- improved the product form to update slug dynamically
- improved product picture styling/layout in table & form
- added newly computed supplier discounted price to the form

#### progress-indicator
- implemented enhanced indicator; various progress indicator improvements

#### rating
- updated mobile bottom position

#### scroll-to-top
- updated mobile bottom position

#### strings
- fixed the slug helper

#### tables
- removed the already deprecated `money` support; templates should now use `number ` - more details are found in the upgrade steps
- added customizable total label via the template's `totalLabel` property
- fixed page toggling

#### ui
- improved store module to allow for automatic package store registration
- small refactor and various fixes
- added sentry spike protection

#### user-groups
- removed unneeded file

### Back-end

- all packages have had the route `require` syntax updated to `reqire __DIR__./xxx.php`
- all packages that were using `money` configuration for numeric formatting have been updated to use the already available `number` configuration
- all packages that were including data imports, have been updated so that importers respect the new methods' signatures
- all `get_class($instance)` usages refactored to `$instance::class`
- seeders and factories have been updated, and where it made sense, helper methods (such as `test()`) were added which create a different factory state (such as for testing)

#### action-logger
- code cleanup

#### activity-log
- route refactor

#### api (new)
-  new package that provides boileplate for implementing APIs

#### categories
- fixed stacked bar chart

#### charts
- added `contains` nested scope

#### companies
- extracted user state to the users package

#### core
- extracted user state to the users package

#### currencies
- removed `FixesCurrencyApi` exception
- refactored to use the new `api` package

#### data-export
- added `data_exports.name` index upgrade

#### data-import
- improved error logging for local environments
- updated interfaces to pass the import model instead of params/user
- added avoids deletion conflicts and updated delete method
- added `notifies` boolean flag in json template and `notifiableIds` config option
- added `params` to optional attributes

#### files
- improved the file resource

#### helpers
- disabled algolia syncing when not in production
- fixed searchable
- added price computor
- added new custom cast for `Object`

#### localisation
- added & updated various keys & translations

#### measurement-units
- added the name attribute to the rememberable keys config array
- added `MeasurementUnits` enum

#### products
- updated price computor use
- updated product visibility in the supplier resource
- added newly computed supplier discounted price
- added `generateSlug` helper
- added `part_number` index on `product_supplier` pivot
- updated `package_quantity` type to int

#### roles
- added config options for restricting user groups
- improved visible scope

#### sentry
- extracted sentry functionality from the Core package

#### services
- made measurement unit not nullable in the table
- improved upgrade

#### upgrade
- renamed `nullable` Column method to `isNullable`
- added `isSigned`, `isUnsigned` helpers, `getPrecision` and `getScale` for decimals

#### users (new)
- extracted user functionality from the Core package
- removed title from profile builder
- added state provider
- improved `changeGroup` policy

#### user-groups (new)
- extracted user groups functionality from the Core package
- added config options for restricting user groups
- improved visible scope

#### tables
- added customizable total label
- removed the already deprecated `money` support; templates should now use `number ` - more details are found in the upgrade steps

### Upgrade steps
* run `composer update` in the project's root
* run the upgrade commands (both regular and `before-migration`) to ensure
  database & strucure is up to date, since this release cleans up a lot of package upgrades
* upgrade your machine to php8
* in `composer.json` update  the following dependencies to the given versions:
    -  `"laravel-enso/core": "^7.0",`
    -  `"sentry/sentry-laravel": "^2.0.0"`
    -  `"laravel-enso/phpunit-pretty-print": "^1.0",`
    -  `"nunomaduro/phpinsights": "^2.0",`
* search & replace in your local project (including the database folder) the following namespaces:
    - `Core\Models\UserGroup` -> `UserGroups\Models\UserGroup`
    - `Core\Enums\UserGroups` -> `UserGroups\Enums\UserGroups`
    - `Core\\Enums\\UserGroups` -> `UserGroups\\Enums\\UserGroups`
    - `Core\Models\User` -> `Users\Models\User`
    - `Core\Policies\User` -> `Users\Policies\User`
    - `Core\Models\Session` -> `Users\Models\Session`
    - `Core\Http\Controllers\Administration\Users` -> `Users\Http\Controllers`
    - `Core\Http\Controllers\Administration\UserGroups` -> `UserGroups\Http\Controllers`
    - `Core\Tables\Administration\Users` -> `Users\Tabels`
    - `Core\Forms\Administration\Users` -> `Users\Forms`
    - `Core\Http\Resources\User` -> `Users\Http\Resources\User`
    - `Core\\Http\\Resources\\User` -> `Users\\Http\\Resources\\User`
    - `Core\Http\Requests\ValidateUserRequest` -> `Users\Http\Requests\ValidateUserRequest`
    - `Core\Database\Factories\UserFactory` -> `Users\Database\Factories\UserFactory`
    - `Core\Database\Seeders\UserGroupSeeder` -> `UserGroups\Database\Seeders\UserGroupSeeder`
    - `Core\Database\Seeders\UserSeeder` -> `Users\Database\Seeders\UserSeeder`
- remove from `config/insights.php` the deprecated:
```
use ObjectCalisthenics\Sniffs\Files\FunctionLengthSniff;
use ObjectCalisthenics\Sniffs\Metrics\MethodPerClassLimitSniff;
use ObjectCalisthenics\Sniffs\NamingConventions\ElementNameMinimalLengthSniff;
```
* run `composer update` in the project's root
- update any local person/people factories and seeders and remove the `title` attribute as it has been dropped
- for your local imports, for the importer & validator classes, update the following method signatures (& logic where necessary):
    - run: `public function run(Obj $row, DataImport $import);`
    - after: `public function after(DataImport $import);`
    - authorizes: `public function authorizes(DataImport $import): bool;`
    - before: `public function before(DataImport $import);`
* for your local table JSON templates, change any `money` keys to `number`, and remove any "thousand" & "decimal" attributes. Number supports `precision`, `symbol` and `template` (e.g. "%v %s" - `%v` for value, `%s` for symbol)
* local `storage/app/.gitignore` should be updated to ignore all and look like this
    ```
    *
    !.gitignore
    ```
  You may also remove `.gitignore` files from individual enso created, app sub-folders (except `public`)
* check the local `config/enso/tables.php` file and if the `export.path` key is present, update it to `export.folder`
* local state:
    - remove the local state binding from `App\Providers\AppServiceProvider`: `CoreLocalState::class => LocalState::class,`
    - remove the `App\Services\LocalState` class after moving any logic to one or more state builder services
    - from `client/src/js/enso.js`, remove the import: `import './localState';`
    - remove the file `client/src/js/localState.js`
    - if you moved logic from the old `LocalState` class, update the file `client/src/js/store/local.js` as required, otherwise you may delete it. Note that the `client/src/js/store` folder MUST be present.
* compare `config/enso/config.php` with `vendor/laravel-enso/core/config/config.php`
  and remove any extra, deprecated keys
* still in `config/enso/config.php` update the Enso version to 4.8.0
* compare `config/enso/addresses.php` with `vendor/laravel-enso/addresses/config/addresses.php` and remove any extra, deprecated keys
* update the `password` `config/enso/auth.php` key as follows:
    ```
    'password' => [
            'lifetime' => env('PASSWORD_LIFETIME', 0),
            'minLength' => env('PASSWORD_MIN_LENGTH', 6),
            'mixedCase' => (bool) env('PASSWORD_MIXED_CASE', 0),
            'numeric' => (bool) env('PASSWORD_NUMERIC', 0),
            'special' => (bool) env('PASSWORD_SPECIAL', 0),
    ],
    ```
* from `Database\Seeders\DatabaseSeeder`, from the `run()` method's unit tests running branch, you may delete the following seeders, as the respective factories have been updated to no longer require this:
    ```
                CountrySeeder::class,
                RegionSeeder::class,
                TownshipSeeder::class,
                LocalitySeeder::class,
    ```
* update/rename the following `.env` variables:
    - `PASSWORD_LENGTH` -> `PASSWORD_MIN_LENGTH`
    - `PASSWORD_NUMERIC_CHARACTERS` -> `PASSWORD_NUMERIC`
    - `PASSWORD_SPECIAL_CHARACTERS` -> `PASSWORD_SPECIAL`
    - `PASSWORD_UPPER_CASE_CHARACTERS` -> `PASSWORD_MIXED_CASE`
* replace `LaravelEnso\Core\Exceptions\Sentry` usage and import with `LaravelEnso\Sentry\Exceptions\Handler` in `App\Exceptions\Handler.php`
* remove `bulma-rtl` patch from `client\patches`, as is no longer needed
* run `yarn`, `yarn upgrade && yarn` in `/client` to ensure you have the latest versions and patches are applied. If necessary, update your patches
* `php artisan migrate`
* `php artisan enso:upgrade`
* as per every release, delete any local, deprecated upgrades
* it recommended to also run the all the enso tests to make everything is working properly; therefore, compare your local `phpunit.xml` with Enso's and make sure that you're not missing any package tests.

## 4.7.1

This is a patch release whose main purpose is to update localisation files.

### Upgrade steps

- update the Enso version to `4.7.1` in `config/enso/config.php`
- run `composer update` in the project's root
- publish  the updated localisation assets with `php artisan vendor:publish --tag=enso-localisation --force`
- run `yarn`, `yarn upgrade && yarn` in `/client` to ensure you have the latest versions and patches are applied. If necessary, update your patches
- `php artisan enso:upgrade --before-migration`
- `php artisan migrate`
- `php artisan enso:upgrade`
- as per every release, delete any local, deprecated upgrades

## 4.7.0

This aims to be the last minor release before upgrading to PHP 8 and includes many improvements, bug fixes and also several new features.

### Front-end

Most of the packages received a dependency list cleanup.

#### activity-log
- moved the icons file

#### addresses
- improved postcode in form

#### auth
- refactored components

#### bulma
- added orderable trees

#### calendar
- added filter in `components/CalendarFilter.vue`

#### categories
- updated dependencies: now uses the orderable trees package

#### clipboard
- updated readme

#### companies
- small fixes
- removed unused code
- improved people association removal

#### data-import
- added back cascade of the `browseFiles` method which makes it easier to use the component standalone, for example in a table
- fixed rejected import download

#### documents
- added file size limit

#### emag
- updated commercial form content and components

#### filters
- added translatable to `vue-filter`

#### financials
- updated dashboard chart
- improved client filter

#### forms
- hided actions in autosave mode
- returned promises from fetch & submit; added submitting and submitted events
- added `clearErrorsControl`, `section-divider` class, section visibility and watcher for the form path, so that the form is re-fetched if the path changes
- fixed style and hidden fields
- cleaned and updated `CoreForm.vue`
- updated `FormSection.vue`
- removed meta

#### inventory
- updated product components; moved icons to src

#### io
- fixed channels, small fixes

#### notifications
- fixed channels, method name

#### orderable-trees (new)
- facilitates creating and ordering tree structures with `drag-and-drop` functionality

#### products
- fixed images in picture uploader
- fixes missing dependency

#### rating (new)
- simple component which facilitates star rating

#### scroll-to-top
- updated mobile margins

#### switch
- made label clickable
- simplified logic

#### tables
- fixed boolean classes in table cell and slot

#### tasks
- used new websocket getter

#### toastr
- extended HTML support for title similar to body, if html flag is set, treat title (if set) as html.

#### typeahead
- made search control hidden on mobile
- passed enso error handler
- added `taggableoption`: can create when typing non existing options; emits keydown events to be used in different implementation scenarios; small internal refactor
- cascaded the core typeahead clear method and made the query & loading values available in the controls slot

#### ui
- fixed `@enso-ui/auth` and `channels`
- improved logo display in navbar
- small refactor

### Privates

#### commercial
- updated pages and components
- integrated sale channel package
- allow issue invoice at all times
- reorders actions to be more natural
- added cancellation
- multiple fixes and enhancements

#### eav (new)
- provides entity attribute value functionality for entities which require a scalable number of attributes

#### emag
- added response handling for product publish
- added sale channels and services as dependencies
- added settings table
- added option for manual invoice upload
- various fixes and updates

#### frisbo (new)
- provides action components for syncing, stock check and dispaching orders on Frisbo platform

#### inventory
- updated overwritable products pages
- added warehouses store

#### sale channels (new)
- basic sale channels CRUD components with store functionality

#### webshop
- added approve & reject action in table
- added sale channels and services as dependencies
- various fixes and improvements

### Back-end

#### addresses
- added `rememberable` on locality and region
- improved store logic and label
- added cast for `addressable_id`
- allows multiple billing addresses
- fixed test
- added postcode to label
- added scopes and dynamic user relation

#### avatars
- updated `user_id` cast

#### calendar
- added phpmd config
- fixed notification queue
- updated notification subject

#### categories
- fixed logic due to illuminate collection constructor update
- added `rememberable` keys in category, global scope & small changes
- cleanup and fixes
- improved scope by adding the table
- updated `parentTree` to return only parents
- updated tests to reflect previous changes to the `parentTree` method
- added `contains` nested scope

#### charts
- added `colorsConfig` setter, updates `ChartCard` and `Chart`
- fixed chart options reactivity

#### cli
- fixed package generation

#### comments
- updated notification subject

#### companies
- added `rememberable` keys in company
- updated factory and tests

#### core
- extracted impersonate policy
- added version update
- fixed import, style, password reset when email is wrong, notification queue and email footer
- updated `Version.php`, `config.php`and social media icons
- added core version,  missing key in guest state and admins & supervisors scopes on user
- improved reset password notification and enso mail theme
- replaced social media icons with svgs; improved publishing aliases
- extended the reset storage command to take optional list of folders (comma separated)
- removed deprecated `googleplus` and unused import
- reworded reset password notification subject

#### countries
- added `rememberable` keys in country for iso.
- added name to `rememberable` keys
- improved region label

#### data-export
- fixed notification queue

#### data-import
- fixed wrong number with restart
- added error in console mode and validations in template export
- updated `Chunk.php`
- reseted counters to zero when data-import was restarted in all cases.
- removed `ImportTypes`

#### departments
- removed useless import

#### documentation
- updated documentation for Search Modes

#### enums
- added ability to use private constants for custom logic
- fixed enum localisation and mapping

#### excel
- refactored in export service

#### forms
- flexible number of columns
- added visibility
- fixed wrong property, meta test, input "content" validation
- added `clearErrorsControl` structure option

#### helpers
- updated `Sleep`

#### impersonate
- added gate
- updated `AuthServiceProvider.php`

#### io
- made event dispatchable

#### localisation
- added & improved translations

#### notifications
- fixed route (http verb name)
- fixed order
- updated test due to route update

#### packaging-units
- added rememberable keys

#### pdf
- enabled risky
- updated margins and added footer font size
- added download method

#### people
- added caching feature to `company()` helper
- `company()` always loads relation

#### products
- refactored form for easier customization
- added internal code management
- improved internal code logic
- added length in config for internal code
- removed unwanted section
- added `attachPicture` method and acquisition price helper
- implemented product slug
- added `wysiwyg` form field options
- migrated towards 4 decimals and updated migration
- updated company factory use
- fixed product booted method

#### rememberable
- added custom key
- added tests
- renamed config key & exception message
- fixed key for polymorphic relation
- raised default to 1h
- various fixes

#### roles
- updated default menu

#### services
- small visual refactor
- migrated towards 4 decimals
- removed unneded financials dependency

#### tables
- no longer added default order by clause when the base query already has order by clauses applied
- improved raw total efficiency
- fixed typo and enum localisation

#### tasks
- fixed email path
- updated default menu order
- updated notification subject

#### upgrade
- added nullable helper on column
- added new `hasType` helper method for the `Table` utility class

#### versions
- improved flow

### Privates

#### api (new)
- provides boilerplate and base functionality for implementing external apis

#### commercial
- made events dispatchable; implemented the new computor; improved client stock import service
- implemented shipping and billing address
- added container resolve for all `xlsx` document generation instances
- added payment method
- migrated towards 4 decimals
- added undo fullfillment
- refactored invoice & order blades, order email, notifications
- added enum for file formats and refactored order controllers
- added `cancelled_at` and `Cancel` controller
- added reservable scope
- updated policies
- added addresses option controller
- multiple fixes and enchancements

#### discounts
- added service `clientDiscounts` relation
- removed int cast in discounts
- fixed discount factories

#### eav (new)
- provides entity attribute value functionality for entities which require a scalable number of attributes

#### emag
- implemented product publish
- added sale channels and services as dependencies
- added settings
- added voucher handling
- added payment method to sale creation
- implemented `free_shipping_above`
- added emag orders fallback
- migrated towards 4 decimals
- added Emag courier accounts, `AddAttachment` action
- added and updated enums
- added invoice upload on sale creation flow
- refactored and added `NewOrder`, `OrderCancellation` and awb notifications
- multiple fixes and enchancements

#### fetcher
- fixed stream closing on upload
- updated notification subjects

#### financials
- added new `Computor`; dropped `ComputesLines`, `ComputesTotals`, `LineComputor`, `TotalsComputor`
- migrated towards 4 decimals
- added `discountWithVat` helper
- rewrited invoice blades
- added pdf invoice download option
- multiple fixes and enchancements

#### frisbo (new)
- Frisbo api implementation for external order fulfillment. Provides functionality for managing products, dispaching, updating and syncing orders

#### inventory
- added rememberable on position
- improved fulfilment flow
- added new Order contract
- added reservable scope as needed
- added `cancel` method in `Warehouse` model and `Fulfilment` contract
- various fixes and enchancements

#### product-eav (new)
- loose coupling package implementation between products and eav for avoiding unwanted dependencies

#### sale channels (new)
- provides basic sale channels structure

#### stripe (new)
- Stripe api implementation for processing card payments

#### webshop
- added missing factory attribute and facebook fields
- added ability to store cart in session if content is not private
- updated stock statuses
- implemented fast registration and `free_shipping_above`
- improved cart logic
- added google ads support
- updated payment methods
- added `welcome_text_on_mobile` to migration
- removed external ref in orders table
- fixed seo
- improved ratings and reviews
- added product repository
- thorough layout, flow and functionality refactor
- multiple fixes and enchancements

#### webshop-commercial
- implemented the new computor, reused dynamics between product and service
- implemented shipping & billing addresses
- added side by side form for adding new card
- implemented free shipping and finalize order on payment creation;
- updated the response to support wire transfer
- updated the Line price method to show unitary price with vat
- refactored notifications
- added stripe checkout
- covered edge case when order payment method is set
- thorough refactor
- multiple fixes and enchancements

### Upgrade steps

* update the Enso version to 4.7.0 in `config/enso/config.php`
* run `composer update` in the project's root
* run `yarn`, `yarn upgrade && yarn` in `/client` to ensure you have the latest versions and patches are applied. If necessary, update your patches
* `php artisan enso:upgrade --before-migration`
* `php artisan migrate`
* `php artisan enso:upgrade`
* as per every release, delete any local, deprecated upgrades
## 4.6.0

This release includes improvements, bug fixes, and new features.

### Front-end

#### io
- used new websocket getter

#### money
- improved focus & blur handling, fixed input event payload
- added the ability to have null value

#### notifications
- used new websocket getter

#### select
- added debounce for `addTag`

#### tables
- added support for numbers
- added formatted filtered / count
- moved pagination logic to the BE
- added support for selection controls
- fixed pagination when *full records info* is false

#### tasks
- added permissions to register
- used new websocket getter

#### ui
- announce a new release on every chunk load failed error
- added permissions to register ref enso-ui/tasks#6
- fixed auth routes for guests
- removed predefined websocket channels

#### users
- fixed avatar display when no tooltip is needed

### Back-end

#### addresses
- added new `addresses.created_by` column; added upgrade
- added PHPMD config
- added factories for `Township`, `Locality` and `Region`

#### avatars
- removed `HasAvatar` trait in favor of dynamic method & observer

#### cli
- fixed routes stub
- fixed UI route component imports
- added common default for the route for the menu config

#### companies
- added policy for edit page

#### core
- removed `HasAvatar` trait
- removed the `laravel-enso/teams` dependency as the package can be added if required
- binding `Faker\Generator` in production to Dummy laravel-enso/data-export#10
- added user profile policy
- fixed import in login controller
- added namespace to tests

#### data-export
- fixed notification path
- added sync excel attaching ability
- updated permission description in structure

#### data-import
- updated ExcelSeeder
- fixes serializing with postgres

#### documentation
- updated table docs: references to money vs number
- other table documentation small updates

#### files
- fixed file path upgrade for projects that don't use data-import

#### filters
- resolves comparison operators enum from App's container for improved flexibility; ref laravel-enso/filters#4

#### helpers
- added dummy

#### localisation
- updated out of stock `ro` translation

#### products
- updated test namespace
- updated url for pictures (route name remains the same)

#### roles
- rolls back ordering removal for the `sync` command

#### tables
- improved support for numbers; moved pagination on BE
- fixed test
- added 'selection' ability for global controls
- selection works only on selectable tables, and will send to the BE a selection payload with the selected rows
- buttons that work with selection will be rendered only when a selection is made
- fixed incorrect pages count, fixed incorrect middle pages

#### tasks
- added `taskable` contract & factory

### private packages

#### webshop
- added about-us page
- added controller import
- added limited stock limit upgrade
- added favorites database persistent ref laravel-enso/webshop#33
- removed restricted/selective mfr load

#### emag
- fixed file save
- added authentication in job
- added fetch orders job
- added `FetchOrders` command to the service provider

### Upgrade steps

To upgrade:
- `app/Http/Controllers/Auth` was removed from enso - if not customized locally, you may remove it as well
- websocket getter changed, and there is a channel getter instead of specific channels getter now; if you are using websocket locally, you need to change the getter(like [this](https://github.com/enso-ui/tasks/pull/7/files))
- the `teams` package is no longer included with enso by default. If you require it, add it back:
    - add `"laravel-enso/teams": "^3.0",` to `composer.json`
    - add `"enso-ui/teams": "^2.0",` to `client/package.json`
- remove `Broadcast::routes();` from `app/Providers/BroadcastServiceProvider.php` (like [this](https://github.com/laravel-enso/enso/pull/368/files#diff-f6494976ee4aafbaba31ea0568949f51d3be2681f8c50fbb2a19863fdb78796fR4-R13))
- update the Enso version to `4.6.0` in `config/enso/config.php`
- run `composer update` in the project's root
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patches
- `php artisan enso:upgrade --before-migration`
- `php artisan migrate`
- `php artisan enso:upgrade`
- as per every release, delete any local, deprecated upgrades

## 4.5.0

The main reason for this release is the complete overhaul and refactor of the file management flow within Enso, including excel exports and imports. This also means potentially breaking changes, so please read through the entire changelog.

### Front-end

#### auth
- added autocomplete suggestions on auth form

#### bulma
- added `Avatar.vue` to the list of bulma components

#### calendar
- added browser state persisted calendar filter

#### commercial
- added missing dependencies

#### data-import
- improved param handling
- improved param structure
- improved page layout

#### financials
- added missing dependencies

#### forms
- updated lodash import style

#### io
- improved progress layout, with more information available and the option to cancel the supported operations
- left room for custom operations

#### notifications
- fixed dependencies
- fixed duplicated navigation

#### select
- updated lodash import style

#### strings
- added `lcfirst` & `ucfirst` helpers

#### tables
- implemented selectLabel for custom internal select filters
- updated lodash import style
- added a small padding between top controls

#### tasks
- added missing dependencies
- fixed duplicated navigation
- added avatars & updated the `allocated.options` route
- updated `NavbarTasks.vue` registration order

#### typeahead
- updated lodash import style

#### ui
- the home screen for the `enter the application` button is in focus by default, so you can now access the application using the keyboard
- fixed NavbarItem vue component name
- added missing `favico.js` dependency
- attempts to fix `chunkLoadError` on new releases
- added `newRelease` state prop in global state
- resolved dependency cycle for router -> store
- added initial login redirect for guests

#### users
- now avoids navigation duplicated error when visiting the profile page
- adds an `index.js` file for easier components import
- cleanup of dead styling

### Back-end

#### action-logger
- improved response time by persisting the ActionLog after response
- fixed extra query by disabling guarded

#### activity-log
- fixed test name
- minor update to the `EnumServiceProvider`


#### addresses
- added missing country relation in `Region`

#### avatars
- added functionality to be able to add an externally hosted avatar
- improved generation flow and now the impersonator can change the user's avatar
- updated the package due to `files` refactor

#### calendar
- the birthdays calendar is now visible depending on user roles
- added publishable calendar configuration for the roles
- updated tests
- calendar reminders are now scheduled from the package service provider and don't need to be added anymore to the local service provider
- renamed `readyToNotify` scope to `shouldSend`

#### cache-chain (new)
- package allows for the definition of a chain of caching layers and the retrieval of elements from within the cache, by going through the cache layers in the defined order

#### comments
- small refactor
- dropped ordered scope in favor of latest

#### cli
- now uses `newLine()` instead of `line()`
- fixed table template path
- now also creates routes file

#### core
- added login route for auth users' state
- removed the `Uploads` trait usage
- removes `Impersonate` trait usage
- added job_batches migration

#### countries
- added active state: `is_active` column, scope, upgrade

#### control-panel
- added active property for apps

#### data-export
- major refactor in concert with the `files` update
- uses the OptimalChunk functionality & removed the config `chunk` option
- improved the notifications
- added per sheet progress
- allows for the cancellation of an in-progress export
- updated the notification text & added the ability to customize the default notification
- the `enso:data-export:purge` command is being scheduled from within the package
- the `DataExport` model has an `expired` scope which takes into account the configuration value for `enso.exports.retainFor`

#### data-import
- complete re-write of the package
- improved before & after hook handling (now they actually run correctly in all cases)
- now uses Laravel's Job batch support
- rejected rows/chunks are now stored in the database vs files written on disk
- updated tests
- updated where impacted by `files` updates
- updated Model / table structure
- added per sheet progress
- allows for the cancellation of an in-progress import

#### departments
- fixed import

#### documents
- updated the package due to `files` refactor

#### emails
- updated package to work with the new `files`

#### enums
- small code style refactor

#### excel
- improved service to handle inline/download;
- renamed `path` to `folder` in `savesToDisk` contract
- `temp` directory gets created if required & does not exist

#### files
- removed the `Uploads` trait and relation for user
- added the `TEMPORARY_LINK_EXPIRATION` env variable
- upgraded `FileServiceProvider` (breaking change)
- updates the `Attachable` contract & `HasFile` traits, which are now lighter. All the file operations will be made from now on using the `file` relation / model
- renames `visible` scope to `browsable`, and `forUser` scope to `for`
- removed the `File` model's `path` method
- improved upload and attach flows
- improved tests and adds attach file test
- improved upgrade

#### helpers
- refactor: renamed internal property name
- changed `static` to `self` for morphSiblings array in the `CascadesMorphMap` trait
- added the `OptimalChunk` service, extracted from `tables`

#### how-to
- updated the package due to `files` refactor

#### impersonate
- improves logic
- made use of dynamic methods and removed the `Impersonates` trait

#### io
- improved code
- added support for better progress reporting
- registered `IoTypes` enum to app's state
- improved `IOOperation` contract
- removed `IOEvents` enum
- removed `HasIOStatuses` enum
- added missing person relationship load within the IOEvent class

#### menus
- reordered imports in test

#### products
- updated due to `files` upgrade

#### rememberable
- small cleanup
- removed layers
- now uses `cacheLifeTime` to limit the cached element lifespan

#### roles
- removed deprecated `order` attribute usage

#### searchable
- fixed code style

#### services
- fixed code style

#### tables
- updated the package due to `files` refactor
- renamed path key to folder in `config.export` array
- improved export blade
- added generic and enso specific export handling, including notifications
- moved `isEnso` getter in Config
- added a `name` ability to Config
- improved fetcher to memoize count
- added fetchMode for Data builder to avoid building actions for exports
- updated optimal chunk logic to return lower values
- made use of the new DataExport
- extracted optimal chunk in helpers

#### tasks
- added role check when choosing user to allocate to
- added config for roles
- added tests

#### track-who
- small refactor

#### upgrade
- updated unsuccessful upgrade error message

### Upgrade steps

Although this release contains breaking changes, unless you've been getting deep into the framework, there are high chances these will not affect you.

A files upgrade is included and should run together with any other relevant upgrades, but before running it please read all the notes below.

To upgrade:
- run `composer update`
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest package versions and patches are applied. If necessary, update your patch files
- `composer dump-autoload`
- `php artisan enso:upgrade --before-migration`
- `php artisan migrate`
- `php artisan enso:upgrade`
- as per every release, delete any local, old upgrades
- if using the `calendar` package, you should remove the scheduling of the  `enso:calendar:send-reminders` local command as it's being scheduled from within the package
- if using the `data-export` package, you should remove the scheduling of the  `enso:data-export:purge` local command as it's being scheduled from within the package
- for table exports, data-import & data-exports templates may have changed slightly, if using internationalized texts, you may need to update your translations
- phpunit configuration has become more strict so ensure you have the proper path defided for the following packages:
    - `helpers`:
  ```xml
  <directory suffix="Test.php">./vendor/laravel-enso/helpers/tests/unit</directory>
  ```
    - `cnpvalidator`/`cnp-validator`:
  ```xml
  <directory suffix="Test.php">./vendor/laravel-enso/cnp-validator/tests/features</directory>
  ```
    - `menu-manager`/`menus`:
  ```xml
  <directory suffix="Test.php">./vendor/laravel-enso/menus/tests/features</directory>
  ```

#### if running data imports programmatically
- previously you had to create an `UploadedFile` instance, then pass it to the `Import` service:
    ```php
    $file = new UploadedFile(Storage::path($path), $filename, null, null, true);
    (new Import(self::Type, $file))->handle();
    ```

- now, you should use the `DataImport->attach()` method and pass the storage relative  path to the file and the filename:
    ```php
    DataImport::factory()->make(['type' => self::Type])->attach($path, $filename);
    ```

#### if generating exports using the `data-export` package
- the `ExportsExcel` contract has been updated to support generating multiple sheets:
    ```php
    public function heading(): array
    ```
  becomes
    ```php
    public function heading(string $sheet): array
    ```
    ```php
    public function query(): Builder
    ```
  becomes
    ```php
    public function rows(string $sheet): array
    ````
    ```php
    public function attributes(): array
    ```
  becomes
    ```php
    public function sheets(): array
    ```
    ```php
    public function mapping($row): array
    ```
  becomes
    ```php
    public function mapping($call): array
    ```
- the previous `BeforeExportHook' & `AfterExportHook` contracts have been renamed to `BeforeHook` & `AfterHook` respectively, and allow you to add specific logic before & after running the export as before
- by default, the user running the export is notified upon the export's completion
- there is a new `Notifies` contract that allows you to replace the default notification logic, which you may also use to disable notifications
- if previously, you were handling notifications for exports, consider using the out-of-the-box functionality and remove the notification logic
- on the exporter, you may optionally add a `public function emailSubject(): string` method and return a custom subject for the email notification
- on the exporter, you may optionally add a `public function notifiables(DataExport $export): Collection` method, which should return an array of notifiable entities, that receive the export done notification
- previously, when creating an export, you had to create a DataExport model, the exporter class, instantiate the ExcelExport service, and the call its handle method:
    ```php
    $exporter = new MyExporter();
    $dataExport = DataExport::create([
        'name' => $exporter->filename(),
        'entries' => 0,
        'created_by' => $user->id,
    ]);

    (new ExcelExport($user, $dataExport, $exporter))->handle();

    return $dataExport->download();
    ```
- now, you may call the static `excel(...)` method on the `DataExport` model
    ```php
    $exporter = new MyExporter();

    return DataExport::excel($exporter)->file->inline();
    ```
- if running exports programmatically or from jobs, authenticate using the required user before running the export:
    ```php
    Auth::setUser($this->user);
    ```

#### if working locally with files, or models that work with files

The following Enso models use the `HasFile` trait: `Avatar`, `Brand`, `CarouselSlide`, `Company`, `DataExport`, `DataImport`, `Document`, `Picture`, `Poster`, `RejectedImport`, `Upload`, `Video`, `WebshopPage`.

- the included [FilePath](https://github.com/laravel-enso/files/blob/master/src/Upgrades/FilePath.php) upgrade will handle the update of files attached to Enso models (such as those above).

  However, the `Attachable` contract in concert with the `HasFile` trait allows an attachable model to specify a potentially dynamic folder name where to store files.

  **IF** you are using this flow for your own local models, you need to handle upgrade for those file records yourself.

- the `HasFile` trait has been updated and no longer cascades the following methods:
    - `inline`
    - `download`
    - `temporaryLink`
    - `attach`
    - `upload`
    - `folder`

    What this means is that you should load the file and chain/call the desired method on the file model:
      ```php
      $document->file->download();
      ```
- the `storagePath()` method has been removed, both from the trait and the File model. You should use instead:
    ```php
    Storage::path($document->file->path);
    ```
- the `LaravelEnso\Files\Traits/Uploads.php` has been removed
- previously, when using the `attach(...)` method on the `File` model or the any `Attachable` model, through the `HasFile` proxy method with the same name, the file was being optimized. If you are attaching files that somehow do not come through the Enso flow, handle any needed optimization manually.
- the `file` relationship as defined in the [HasFile](https://github.com/laravel-enso/files/blob/master/src/Traits/HasFile.php) provides a default if no file exists:
    ```php
    public function file(): Relation
        {
            return $this->morphOne(File::class, 'attachable')
                ->withDefault();
        }
    ```

  Update any checks using truthy logic such as `if ($myAttachableModel->file) {...}` as required, or you may have unexpected consequences.

## 4.4.0

The release further decouples ui packages and introduces automatic asset
discovery and registration, better files organization to help in the future with
adding a new CSS framework as well as various other improvements.
This also means breaking changes, so please read through the entire changelog.

### Front-end

All packages which depend on the `ui` package have had their dependency versions updated.

Also, the `icons.js` files have been moved from the `bulma` folder one level up, since icons are css framework agnostic.

The packages thus affected have been updated to their next respective major version.

#### auth (new)
- extracted assets (components, pages, routes, store) from the ui package

#### bookmarks (new)
- extracted assets (components) from the ui package

#### charts
- improved chart update
- fixed chart redraw on dataset changes
- improves yAxis callback handling

#### data-import
- fixed select params label

#### datepicker
- added new 'value-updated' event on component value change
- improved enso datepicker alt-format handling

#### filters
- updated eslint config

#### forms
- implemented field related methods that controls the field's meta.hidden attributes by showField and hideField
- reused these methods inside the showTab/hideTab methods, while avoiding forceUpdate after each meta.hidden change
- fields methods are independent of tabs/sections and target all form fields
- adds ability to handle nested fields withing the form template
- displays default field for a custom field if the slot is empty

#### io (new)
- extracted assets (components) from the ui package

#### localisation
- extracted assets (components) from the ui package

#### notifications (new)
- extracted assets (components, pages, routes) from the ui package

#### tasks (new)
- front-end for the new task management package

#### themes
- added flags background color
- made options having warning text more visible in vue-filter

#### tutorials
- extracted assets (components) from the ui package

#### tree-view
- small cleanup


#### user-groups (new)
- extracted assets (pages, routes) from the ui package

#### users (new)
- extracted assets (components, pages, routes) from the ui package

#### ui
- implemented automatic registration for package:
    - routes
    - icons
    - custom registration logic
    - store
- extracted various assets to existing or new packages as required

### Back-end

#### activity-log
- fixed test name

#### avatars
- improved avatar generation during tests, to use a locally generated avatar vs doing
a gravatar fetch, which speeds up tests
- fixed gravatar warning message

#### charts
- added `autoYMin()` helper
- added support for gridlines
- switched `xAxisConfig` parameter order and made dataset optional;
- added `disableAutoRadius()` in bubble; added `datalabels` config setter
- improved chart customization
- added method return types and typed parameters

#### cli
- the generated routes now use controller classes

#### departments
- removes leftover namespace

#### discussions
- refactored routes
- added xss sanitizer

#### enums
- added the option to have the key validated when getting a value (disabled by default)
- added the option to have localisation on/off per enum as opposed to all enums,
by adding a `$localisation` variable with the desired value in your enum;

#### forms
- the Form service now uses the `when` trait so actions may be chained conditionally

#### io
- fixed the variable name within the `BroadcastServiceProvider`

#### core
- data-import is no longer required and becomes optional

#### currencies
- fixed CurrencySeeder namespace

#### control-panel
- switched to using Laravel's Http instead of Guzzle
- refactored services & fixed invalid response edge case bug

#### helpers
- small refactor in `FactoryResolver`

#### products
- added data-import missing dependency

#### select
- fixed bug for multiple select-filter where values were missing due to failed collection merging

#### tasks (new)
- task management package

#### tables
- refines export done notification

#### upgrade
- added pre-migration option for the upgrade command; upgrades that run pre-migration
are also visible in the status report
- refactored the `MigratesStructure` contract
- fixed missing `Priority` column in the status report

### Upgrade steps

As this new release cleaned up the `@enso-ui/ui` package and simplified icon and route
registration, a bit of cleanup is also required in the local project.

Also, a new `php artisan enso:upgrade --before-migration` command is available that
is meant be used to run upgrade commands **before** the `php artisan migrate` command,
which should help with complex upgrade scenarios.


To upgrade:
- within `client/.env` the following entry must be added:
    - `VUE_APP_PROFILE=bulma`
    The `.env` file must also be available during the build stage,
    so take that into account if using CI flows.
- the `@core` alias has been renamed to `@ui`, so update all usages, including
    - local resources (pages, components)
    - the `client/.eslintrc.js` file
- bump at least the following dependencies within `client\package.json`:
    - `"@enso-ui/activity-log": "^3.0`
    - `"@enso-ui/bulma": "^4.0",`
    - `"@enso-ui/calendar": "^3.0",`
    - `"@enso-ui/data-import": "^3.0",`
    - `"@enso-ui/how-to": "^3.0",`
    - `"@enso-ui/tasks": "^2.0",`
    - `"@enso-ui/tutorials": "^3.0",`
    - `"@enso-ui/ui": "^4.0",`
    - `"eslint-config-airbnb-base": "14.2.0",`
    Depending on your project requirement, the following dependencies might also need bumping:
    - `"@enso-ui/categories": "^2.0",`
    - `"@enso-ui/commercial": "^4.0",`
    - `"@enso-ui/discounts": "^3.0",`
    - `"@enso-ui/emag": "^4.0",`
    - `"@enso-ui/financials": "^3.0",`
    - `"@enso-ui/inventory": "^3.0",`
    - `"@enso-ui/measurement-units": "^3.0",`
    - `"@enso-ui/products": "^3.0",`
    - `"@enso-ui/services": "^3.0",`
    - `"@enso-ui/themes": "^2.0",`
- remove any package icon imports from `client/src/js/app.js`, as they're no longer required
- if using the dashboard page/component & menu, import the menu icon in `client/src/js/app.js`:
    ```
    import { library } from '@fortawesome/fontawesome-svg-core';
    import { faTachometerAlt } from '@fortawesome/free-solid-svg-icons';
    library.add(faTachometerAlt);
    ```
- unless using them in your local resources, you may remove package aliases from `client/vue.config.js`
- the avatar (`Avatar.vue`) component has been moved from the `ui` package to the `users` package, if you're using it locally, update the imports.
- within the `composer.json` `scripts/post-update-cmd` section add the command:
    - `"php artisan enso:upgrade:status"`
- the `data-import` package has been made optional, if you still require it, add it to:
    - `composer.json` : `"laravel-enso/data-import": "^5.0",`
    - `package.json`: `"@enso-ui/data-import": "^3.0",`
- the `tasks` package has been made optional, if you added it & still require it, add it to:
    - `composer.json` : `"laravel-enso/tasks": "^1.0",`
    - `package.json`: `"@enso-ui/tasks": "^2.0",`
- remove the following files as they're no longer required:
    - `client/src/js/store.js`
    - `client/src/js/router.js`
- look within this [PR](https://github.com/laravel-enso/enso/pull/344/files) and update:
    - `client/src/js/enso.js`
    - `client/src/js/localState.js`
- run `composer update`
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest package versions and patches are applied. If necessary, update your patch files
- `php artisan migrate`
- `composer dump-autoload`
- `php artisan enso:upgrade`
- publish the updated localisation assets with `php artisan vendor:publish --tag=enso-localisation`
and copy the `ru.json` file from the above commit into the local `resources/lang/app` folder
- in `Envoyer` and/or during your deployment process, add the new command:
    `php artisan enso:upgrade --before-migration`
- update the Enso version to `4.4.0` in `config/enso/config.php`
- as per every release, delete the old upgrades

## 4.3.0

This release aims to upgrade the Enso ecosystem to [Laravel 8](https://laravel.com/docs/8.x/releases#laravel-8).

### Front-end

#### select
- the api request payload was cleaned up and null values are no longer sent to the back-end

### Back-end

Where necessary, packages have been updated to add Laravel 8 compatibility. Changes affect:
- factories
- seeders
- routes (now using imported controller classes instead of strings & namespaces)
- tests
- upgrades (older upgrades were deleted)
- dependencies versions

Where possible, we've kept packages backwards compatible.

#### logs
- fixes multiple log file types edge case bug

#### products
- removed default supplier limitation, where previously the default supplier had to have the lowest aquisition price

#### forms
- added support for the `searchMode` meta attribute, which can be used for select fields

### Upgrade steps

First and foremost, be sure the to read the official [Laravel 8 upgrade guide](https://laravel.com/docs/8.x/upgrade) to understand all implications.

Since we liked the previous flow of publishing factories and customizing them, we've created a `FactoryResolver` class that is used to emulate the old behavior. Basically, when using a factory to create a model, we first search in the local project factories folder and try to find a suitable factory class, otherwise we search for a factory in the factories folder in the laravel-enso package which contains the respective model.

The limitation for the factory naming convention is that if you have two models with the same name, with different namespaces, you'll need to customize the models' `newFactory()` method and implement your own strategy.

Also, note that starting with this release we're no longer doing a yarn legacy build (only modern) so please take a look at `package.json` & `babel.config.js` and update if necessary.

To upgrade:
- within `composer.json`
    - update the versions for the following `require` packages
    ```
    "fruitcake/laravel-cors": "^2.0",
    "guzzlehttp/guzzle": "^7.0.1",
    "laravel-enso/core": "^6.0",
    "laravel/horizon": "^5.0",
    "laravel/telescope": "^4.0",
    "laravel/ui": "^3.0",
    ```
    - update the versions for the following `require-dev` packages
    ```
    "facade/ignition": "^2.3.6",
    "nunomaduro/collision": "^5.0",
    "phpunit/phpunit": "^9.3"
    ```
    - add the following namespaces to the `autoload/psr-4` section:
    ```
    "Database\\Factories\\": "database/factories/",
    "Database\\Seeders\\": "database/seeders/"
    ```
    - remove the `classmap` block and its contents from the `autoload` section
- **update where necessary** by following this [merge request](https://github.com/laravel-enso/enso/pull/338) for a list of other updated files  (local factories and seeders cleanup, config files and more).
- run `composer update`
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest package versions and patches are applied. If necessary, update your patch files
- `php artisan migrate`
- `composer dump-autoload`
- `php artisan enso:upgrade`
- update the Enso version to `4.3.0` in `config/enso/config.php`

Remember:
- you can delete any non customized local seeders and import them from their package
- update factories & seeders to
    - use namespaces
    - convert to classes
    - rename the 'seeds' folder to 'seeders'
- update models with factories and add the new trait `HasFactory`
- update tests to
    - use the new factories
    - refactor around the deprecated json methods
- update routes by importing controllers as per the new syntax
- after updating your routes by importing the controller classes, you need to remove the `protected $namespace = 'App\Http\Controllers';` line in `RouteServiceProvider`

## 4.2.0

This release includes many improvements, bug fixes and a few new features.

### Front-end

#### accessories
- removed unused dependency

#### data-import
- improved date params usage
- added the missing `vuex` dependency
- added the functionality to cancel ongoing or stuck imports

#### date (new)

This package extracts a collection of date parsing and formatting helpers form enso-ui/ui.

#### datepicker
- fixed flatpickr timing error when setting the datepicker value to null

#### forms
- updated the `DateField` component to cascade the datepicker `clear()` method
- added encrypt type which enables the ability to hide the currently stored value for fields of this type

#### mixins
- added handling for Axios request cancellation in `errorHandler`

#### packaging-units (new)

The package creates the structure and includes the functionality for working with product packaging units.

- facilitates defining packaging units for products
- designed for better product management

#### products
- added `enso-ui/packaging-units` as dependency

#### tables
- uses the new `enso-ui/date`
- added the date-picker dependency
- added ability to conditionally render row actions

#### typeahead
- added search label property for the search button
- updated the `CoreTypeahead` search method to no longer mutate the query before emitting the search event
- added focus

#### ui
- removed date helpers and added `enso-ui/date` dependency
- translated hard-coded footer texts

**PRIVATE REPOS:**

#### commercial
- updated address select to include any params passed from the template
- updated sample products index page
- fixed translation keys
- updated index pages' filters
- added permission check for inventory quantity adjustment control
- fixed missing inject/import in `PositionsManager`
- added permission check for inventory quantity adjustment control
- added missing inject/import
- fixes editing fulfilled orders when the computed value had the wrong value

#### emag
- updated sample products index page
- updated the reference `FormContent` component
- updated the Order component
- reverted the Order component field label
- added new fetch picture button & functionality

#### financials
- switched interval filters from using `date` to using `due date`

#### inventory
- added the `ProductLocations` component
- updated sample products index page

### Back-end

#### addresses
- updated region abbreviation column to support up to three characters
- added new states to USA
- added abbreviation as query attribute to address options
- added json file for romanian townships
- refreshed json files structures and updated values
- added townships table
- removed `siruta` from localities
- added `township_id` column to the `localities` and `postcodes` tables
- renamed `township` to `township_name`

#### avatars
- no longer passes the user as method parameter when attaching a newly generated avatar
- integrated [Gravatar](https://en.gravatar.com/)

#### cli
- added type properties when generating structure migrations
- fixed error when defining models with namespace

#### cnp-validator
- Added Laravel 8 support

#### core
- fixed password resetting
- fixed logout for inactive user
- adds region upgrade
- adds DataImport Upgrade
- added xss-sanitizer
- removed the `Upgrade` command from `AppServiceProvider`.
Upgrades are now entirely handled by the `laravel-enso/upgrade` package
- refactored namespace for existing upgrades to work with the new package
- purged old upgrade classes

#### data-import
- added `Authorizes` contract for restricting users' ability to perform specific imports
- added `params` column to `data_imports` table for storing request parameters
- improved postgres support
- added the option to cancel an import (both ongoing and 'stuck')

#### enums
- fixes translation issue with applications where using a different default language (not english)

#### files
- updated `attach` method signature in `HasFiles` trait - the user parameter defaults to null

#### forms
- added encrypt type which enables the ability to hide the currently stored value for fields of this type

#### helpers
- added `Searchable` trait exclusion when running tests
- added `Encrypt` helper which aids in encrypting and decrypting values

#### localisation
- fixed json encoding
- removed leftover files
- added and updated many keys/translations

#### multitenancy
- refactored and upgraded for Enso v4

#### roles
- fixed default menu alias in query
- fixed role seeder

#### tables
- added default sort for all table queries
- added `notVisible` attribute for hiding specific columns by default
- fixed export bug for nested columns when values don't exist
- fixed count when using group by
- fixed entries counting when exporting excel in non-Enso environments
- fixed when multiple filters exist for a field
- added new feature that supports conditional table row actions
therefore being able to further customize which actions apply to each row

#### upgrade
- implemented auto discovery of local and package upgrade classes when placed in app/Upgrades or src/Upgrades
- added the ability to set priorities for upgrades
- added new command: `enso:upgrade:status` which show the status of upgrades
- added `MigratesPostDataMigration` interface to `Structure`
- added `Applicable` interface which should be used to define if an upgrade should run or not
- added `ShouldRunManually` option
- now uses an `Enum` for the upgrade status table header

**PRIVATE REPOS:**

#### commercial
- added invoice issued event
- updated the Sale & Sale return templates regarding the address select
- removes unused traits in `SaleInvoiceIssued` event
- small refactor
- added missing client order ref in the Sale form template
- added `update` & `delete` policies to all line types; improved line update time limit handling
- added check when creating a sale payment to ensure the sale is not already linked to a payment

#### discounts
- small refactor in the `SaleDiscountFor` dynamic method

#### emag
- updated Sale form template regarding the address select
- removed customizations to the Sale form & table regarding `client_order_reference` as they're no longer required
- updated the `EmagPayments` import
- added new functionality to fetch a product picture for products with valid Emag offers

#### financials
- updated invoiceable entity info to use the billing address; client invoice now support dynamic relations
- added generic invoice imports to the package
- updated all package index tables to include record create/update timestamp & user information
- added a new `Online` payment type
- implemented conditional action for client payment (receipt) printing

#### inventory
- added `available()` method on the `Stock` model
- small refactor
- added a new `StockUpdated` event and a product `emitStockUpdated` method

#### webshop
- improved internet explorer warning
- fixed company address deletion bug
- added toastr message when address cannot be deleted
- update orderConfirmation.blade.php
- added missing authorizations
- refactored translation method usage
- removed the address policy and its registration from the AuthServiceProvider
- improved form request validations
- added product `manufacturerName` dynamic method; updated templates
- small changes & comments
- updates order payment_method keys to int; improved order validation => payment order
- extracted company & related scripts into partials from the cart form.blade.php blade
- updated stock computation
- cleaned up imports
- improved the settings form layout
- refactored `StockStatuses` constant from `OnDemand` to `SupplierStock`
- translated hardcoded text
- added VueJS component for product prices
- refactored code to fluent syntax in `AuthServiceProvider`
- replace `span` with `template` in `Price.vue`
- translated hard-coded texts; fixed a company update bug
- fixed error on product show page when a suggested product did not have a manufacturer set
- removed the js nullish coalescing operator as it is not 100% supported
- moves cookieConsent to `cookieConsent.blade.php`
- added phone number as `required` to user registration
- adds clear cart command
- fixes N+1 case for product `ManufacturerName` via using `Rememberable`
- removed the `authorizePayment` method
- added featured brand & label for the webshop brands
- updates scss for brand / logo
- integrated new User Registration Confirmation notification
- extracted hardcoded shipping cost mentions and replaced with partial
- added Terms and Conditions to the order review page
- various small fixes
- improved redirects from the `Payment` & `Pay` controllers to avoid infinite redirection edge cases
- fixed the user password reset mechanism
- integrated the form field encryption where necessary
- added the new product webshop label feature
- added a new publish command, that publishes the compiled package assets
- small product card manufacturer logo render improvement

#### webshop-commercial
- moved email template notification table in the partials folder
- refactored the event listener to async and notification to sync
- updated 'pay later' orders storing process
- added missing providers
- added missing column to the migration file
- updated migration payment method column
- removed leftover provider inclusion
- fixed not translated / hard coded text in the blade templates
- updated model as per latest contract updates
- added shipping changes partial template
- updated contract implementations
- updated webshop dependency version
- corrected `PaymentIntent` callback due to flawed refactor
- various other fixes and refactor
- added functionality to generate a Sale Payment when client makes a successful card payment
- removed the `paid` column from the `webshop_orders` table & refactored as required

### Upgrade steps

To upgrade:
- run `composer update`
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest package versions and patches are applied.
If necessary, update your patch files.
- `php artisan migrate`
- `composer dump-autoload`
- run `php artisan enso:upgrade` to execute the upgrades
(you may also run`php artisan enso:upgrade:status` to view the upgrades' statuses)
- make sure permissions are properly configured for each role and then save/refresh the roles configuration files
- update the Enso version to `4.2.0` in `config/enso/config.php`
- in `composer.json`, in the `scripts.post-update-cmd` section add the following scripts:
    * `"php artisan telescope:publish",`
    * `"php artisan horizon:publish",`
    * `"php artisan enso:webshop:publish",` (if applicable)

## 4.1.0

This release includes many improvements, bug fixes and several new features.

### Front-end

#### addresses
- added `postcode` address detection
- added `locality_id` in `AddressForm`
- added `street` to postcode
- added `isBilling` & `isShipping` to `AddressCard`; updated `Addresses`
- reordered fields in address form according to template
- added `form` payload to the `form-loaded` event

#### bulma
- exported form field group
- fixed export

#### categories
- added  level `maxNestingLevel` property and `level` method in `CategoryTree.vue`
- improved logic
- fixed dragging and nesting
- fixed max level validation error display

#### commercial (private)
- updated `FormContent` due to `supplier_number` to `supplier_order_reference` refactor

#### companies
- fixed company type in `Edit.vue`

#### data-import
- added new `Params`, `String`, `Date`, `CustomSelect` and `Boolean` components
- uses the new `Params` component in `Index.vue`
- small clean up

#### datepicker
- fixed disabled property in `CoreDatepicker`

#### dropdown
- added `show()` method

#### emag (private)
- updated due to `emag_number` to `client_order_reference` refactor

#### forms
-  added `form-field-group` field for `has-addons` or `is-grouped` scenarios

#### laravel-validation
- added `first()` method

#### people
- updated type in `Edit.vue`

#### roles
- fixed route in `Edit.vue`

#### select
- made dropdown available when no options but using taggable
- added `show()` and `hide()` methods in `EnsoSelect` and `VueSelect` components

#### ui
- added `sessions` & `token` management
- updated `Edit.vue`
- updated `Sessions.vue`

### back-end
We have updated `README.md` and `codacy badge` for several packages.

#### addresses
- added `show` route
- renamed permission
- added `postcode` auto complete
- added romania postcodes
- added directory for `cities` & `regions`
- updated timestamps
- removed unused `StateSeeder`
- improved seeders logic
- added street to postcode
- added `is_billing` and `is_shipping`
- added casts
- updated factory & migration
- added `is_billing` and `is_shipping` to options
- updated `OneLiner.php`
- improved address form
- improved `is_default`, `is_shipping`, `is_billing` handling
- enabled the bool flags in the address form
- added tests for billing & shipping
- added missing routes
- updated `makeDefault`, `makeBilling` and `toggleShipping`
- made `makeBilling` method public

#### categories
- improved max nesting level validation message
- fixed recursive relations
- fixed order in `tree()` method
- removed `hasChildren` scope
- added `risky` in `.stypeci.yml`
- added new `depth()` method in model
- removed `currentAndBelowIds` and `flatten` methods
- added `flattenCurrentAndBelow`
- added test
- renamed publishing tag from `categories-factories` to `categories-factory`

#### cli
- added type for migration

#### commercial (private)
- renamed `supplier_number` to `supplier_order_reference`
- replaced `index()->unique()` with `unique()` in migrations
- removed timestamps from the history model `fillable` attribute; renamed table column
- updated client stocks import with the new `params` template feature
- updated the `Sale` model trait usage
- updated `DailyUpdateStockValues` logic and rules

#### control-panel-api
- renamed routes

#### core
- updated `AddressPermissions`
- added `import.show` permission
- added `core-api` middleware group
- added upgrade command to rename permissions
- added role filter in users
- added sessions (index & delete)
- added tokens (create & index & delete)
- added permission migration
- updated `UserTokenPermissions.php`
- updated `UserSessionPermissions.php`
- added postcode permission
- added postcode upgrade
- added street to postcode
-  updated `Addresses` upgrade command to add `is_billing` and `is_shipping` columns
- added force to postcode seeder
- added post migration in `Addresses` upgrade command

#### data-import
- fixed comment spacing
- added params validation
- added support for `params` in template
- small refactor
- added `import.show` permission
- small refactor and clean up
- added `seederPath` option in config; updated `ExcelSeeder`

#### documentation
- added extra instructions regarding Sanctum's `SANCTUM_STATEFUL_DOMAINS` env value
- updated data-import docs

#### inventory (private)
- updated positions import to use the new data-import template `params` flow

#### localisation
- added language options controller
- simplified options controller

#### products
- added `risky` in `.stypeci.yml`
- updated `categories` dependency

#### roles
- fixed the scenario where roles without a default menu had the first parent menu
- skips an extra permission query

#### tables
- added default sort
- added `notVisible` column and `visibility` method in `Columns` builder
- updates `ColumnTest`
- renamed sort classes
- added `defaultSort` for all queries. `dtRowId` will be used if not customized by template
- fixed default sort when there are columns with same name

#### upgrade
- added foreign key helper

### Upgrade steps

To upgrade:
- run `composer update`
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patch files
- due to `control-panel-api` routes rename, we need to update `ControlPanelApiSeeder`: `php artisan vendor:publish --tag=control-panel-api-seeder --force`
- you need to publish addresses seeders by running: `php artisan vendor:publish --tag=addresses-seeds --force`
- publish also addresses factory: `php artisan vendor:publish --tag=addresses-factory --force`
- if using `categories` package, you need to:
    - update in `composer.json` the categories dependency `"laravel-enso/categories": "^2.0"`
    - publish factory by running: `php artisan vendor:publish --tag=categories-factory --force`
    - add the categories test suite to `phpunit.xml`:
    ```xml
        <testsuite name="categories">
            <directory suffix="Test.php">./vendor/laravel-enso/categories/tests</directory>
        </testsuite>
    ```
- `php artisan migrate`
- `composer dump-autoload`
- `php artisan enso:upgrade`
- ensure that permissions are properly configured for each role and then save/refresh the roles configuration files
- update the Enso version to `4.1.0` in `config/enso/config.php`

## 4.0.1

This is a patch release, therefore it includes several bug fixes and very small changes.

### front-end
We have updated in all our packages the `animated` dependency to 4.0.0

#### calendar
- fixed deleting event in a sequence
- fixed drag event in `EnsoCalendar`

#### commercial (private)
- updated input clear
- added settings

#### financials (private)
- fixed VAT display, now shows numerical value

#### how-to
- updated `Index.vue` to add tag only when having access to store route

#### mixins
- updated error code from `555` to `488`

#### modal
- improved portal creation into instance root


### back-end
We have updated `DynamicsRelations` namespace  to `DynamicRelations` in order to be PSR4 compliant for all packages
and removed `throttle`

#### calendar
- drops create action from edit

#### commercial (private)
- removed `InvoiceableEntity`
- refactored position adjustment request
- replaced `onceUsingId` with `setUser`
- sale now uses the `Methods` trait; fixed the `Person` resource
- added settings
- updated the settings form; updated virtual position id references; removed the package config file

#### control-panel-api
- improved logic in seeder

#### core
- fixed reset password
- added `PosterMorphKey` upgrade command

#### data-export
- fixed comment typo

#### data-import
- replaced `onceUsingId` with `setUser`
- fixed comment spacing

#### discounts (private)
- fixed redirect on delete bug; fixed model import after refactor

#### financials (private)
- added new `InvoiceableEntity` exception
- updated `number` type form `unsignedInteger` to `string` for payments and invoices
- fixed client table filters bug; updated auto number; fixed model load issue after refactor

#### forms
- fixed typo in comment

#### how-to
- added `CascadesMorphMap` trait for Poster and updated `AppServiceProvider`

#### impersonate
- fixed typo in middleware
- fixed middleware and added `provider` method
- fix authentication

#### inventory (private)
- removed show button from the form as route is necessary
- improved the position form

#### tables
- replace `onceUsingId` with `setUser`
- fixes mail driver

#### teams
- fixed namespaces in `AppServiceProvider` and `Teams`

#### tutorials
- corrected folder name

### Upgrade steps

To upgrade:
- run `composer update`
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patch files
- `php artisan enso:upgrade`
- all `Auth:onceUsingId()` uses should be updated to `Auth::setUser($user)` due to sanctum addition
- remove `'throttle:60,1'` from `App\Http\Kernel`
- replace tables.export.notifications `email` to `mail`
- upgrade `"animate.css": "^4.0.0"` in package.json
- update in `enso.scss` animate import to `animate.compat.css` instead of `animate.css`
- update `MAILGUN_ENDPOINT` in your `.env` files to `api.mailgun.net` instead of `api.eu.mailgun.net`
- ensure that permissions are properly configured for each role and then save/refresh the roles configuration files

## 4.0.0
With this release we added sanctum to our core, opening the way for mobile applications and better integrations with external apis. We have also refactored all of our backend packages. Among the changes we have brought to our backend code, we have managed to:

- remove `App` namespace from our backend packages. We started with our left foot regarding this when we split Enso into specialized packages and we carried the bad decision along the way. It was time to revert this
- add typed properties to Structure Migrations
- gave up using `fillable` in our models in favour of  `$guarded = ['id']`
- many other punctual improvements and bug fixes which further hone our ecosystem.
- remove how-to, activity-log, tutorials, comments, documents, discussions as core dependencies. Made cli as dev-dependency
- move helpers from classes to services
- update the docker image

Since we consider that Enso has matured enough, starting with 4.0.0 we are going to use [semver](https://semver.org/). As a result, we have updated all package dependencies and incremented the major version where the case.

### front-end

Most of the packages received a dependency list update.
For all packages, we've refactored the `modal` uses according to its latest version by dropping the `show` control property.
We've also refactored the new `toastr` uses by injecting it where needed instead of using the globally available `$toastr` property.

#### accessories
- split accessories to new packages: `addresses`, `comments`, `discussions` and `documents`
- removed `App` from namespace

#### addresses (new)
- created new `addresses` package, subtracted from the `accessories`

#### bulma
- added the new  `addresses`, `comments`, `discussions` and `documents` packages as dependencies
- removed `App` from namespace

#### calendar
- updated `vuecal` event creation

#### charts
- added `cancelToken` for subsequent requests

#### comments (new)
- created new `comments` package subtracted from the `accessories`

#### commercial (private)
- added the `comments`, `documents` packages as dependencies
- removed `App` from namespace

#### companies
- added the `addresses` package as dependency
- removed `comments`, `discussions` and `documents` from accessories
- removed `App` from namespace

#### contracts (private)
- added the `documents` package as dependency
- removed `App` from namespace

#### discussions (new)
- created new `discussions` package subtracted from the `accessories`
- removed `App` from namespace

#### documents (new)
- created new `documents` package subtracted from the `accessories`

#### dropdown
- exposed a bool selection flag in dropdown's render

#### erd
- updated readme

#### financials (private)
- added the `comments`, `documents` packages as dependencies
- removed `App` from namespace

#### forms
- tweaked reveal password
- extracted toastr from CoreForm
- shows reveal password only when specified

#### hr (private)
- split accessories to new packages
- removed `App` from namespace

#### inventory (private)
- split accessories to new packages
- removed `App` from namespace

#### mixins
- removed `i18n` and updated error handler to use the new `toastr`

#### mobile-app (new)
- this is our first iteration of a ready to publish (IOS, Android) mobile app based on Expo.

#### modal
- improved the modal behaviour
- dropped the need for the `show` control prop. Now the modal will have to be controlled by `v-if="something"`. This is breaking and need refactor in all uses
- fixed a bug when the modal was open, and the router was used to switch the page, which let the modal hang forever and needed a page reload
- added a `transitionDuration` prop that allows using the transition also for the above case
- overall refactor

#### people
- split accessories to new packages
- removed `App` from namespace

#### products
- split accessories to new packages
- removed `App` from namespace

#### projects
- split accessories to new packages
- removed `App` from namespace
- added project status

#### tables
- added `dateFormat` for the new internal filters

#### toastr
- improved `toastr` use; now instead of defining it globally it can be imported / injected where is needed

#### typeahead
- improved the select logic; added in the select event the selected item, if any
- fixed edge case for query and min query length

#### ui
- changed `Authorization` from header to cookie
- renamed `is-webview` to `webview`
- added generate token to user and checks for access permission
- added `RevealPassword` component in `AuthForm`
- fixed search bug, `ToastrPosition`
- refactored mixins
    - updated the use of toastr by importing and providing it for injection, in App
    - improved store by making use of `vue-router-sync` -> this adds a breaking change for the `setPageTitle` store action that now requires only the new title as param
- removed how-to/activity-log/tutorials dependencies
- disabled impersonate in webview
- fixed style
- added pusher
- fixed navbar avatar, now we use `Avatar` component instead of `img` in `Operation` component

### back-end

#### action-logger
- removed `ActionLogs` trait and replaced it with a dynamic relation to user

#### activity-log
- fixed helpers services namespace
- updated web middleware group to api for sanctum

#### addresses
- dropped the `defaultAddress()` method, instead, the `address()` relation will always return the default address
- added return type in `isLocalized` helper
- added `isLocalized` helper
- replaced web middleware group with api for sanctum
- updated codacy badge

#### avatars
- dropped direct relation
- updated web middleware group to api for sanctum

#### calendar
- removed default value `parentMenu`
- changed `web` middleware to `api`

#### categories
- improved config
- removed unused `AuthServiceProvider`
- added `Abilities` trait in model and removes `Relations`
- renamed migrations
- updated web middleware group to api for sanctum

#### cli
- generate files & namespace according to v4

#### comments
- removed the old comments trait and adds dynamic relations to the core user
- updated web middleware group to api for sanctum
- fixed store controller

#### companies
- added abilities & routes notifications to company
- renamed `CompanyStatuses` with `Statuses`
- replaced web middleware group with api
- renamed `obs` to `notes`
- added filters request to request validator and fixes store/update controllers
- fixed helpers services namespace
- removed accessories, leaves only addresses

#### control-panel
- updated controllers to use `Illuminate\Routing\Controller` instead of `App\Http\Controllers\Controller`
- fixed style
- added `FilterRequest` in `ValidateApplicationRequest`
- updated `Application` update controller to except `token` field from request

#### control-panel-api
- changed token to sanctum
- fixed conflicting routes
- added seeder for generating monitoring user
- changed `web` middleware to `api`
- moved database to root

#### control-panel-common
- updated `codacy` badge

#### core
- added `sanctum`, new tests and authorization key to cookie
- renamed `is-webview` to `webview`
- added `EnsureFrontendRequestsAreStateful` for webview
- added new `mapMorph`
- refactored services into controller
- added api group & monitoring user
- added route & refactor control panel
- changed `web` middleware to `api`
- updated relations
- removed `activity-log`, `tutorials`, `how-to` dependencies.
- renamed `obs` to `notes`
- added rename migration upgrade

#### countries
- changed `web` middleware to `api`

#### currencies
- replaced web middleware group with api for sanctum
- renamed migration

#### data-export
- refactored ASP

#### data-import
- replaced web middleware group with api for sanctum
- fixed helpers services namespace

#### departments
- renamed migrations

#### discussions
- updated relation
- changed `web` middleware to `api`

#### documents
- replaced web middleware group with api for sanctum
- updated codacy and style ci badges

#### dynamic-methods
- added an `Abilities` trait suited for models, containing relations, scopes & mutators

#### enums
- fixed stub

#### files
- changed `web` middleware to `api`
- updated relation
- updated codacy badge
- fixed namespaces
- renamed `publicPath` to `storagePath`
- updated & casted env pagination key; refactored upload service provider;

#### filters
- updated codacy badge

#### helpers
- added `FiltersRequest` trait
- improved filters request to receive array or argument list
- improved `CascadeMorphMap` to always resolve the last model binding
- improved `Searchable` to detect changes in algolia camelCase keys also
- updated enso exception error code to 488

#### history-tracker
- updated codacy badge

#### how-to
- changed `web` middleware to `api`
- replaced direct relation traits with dynamic relations
- updated relation
- updated codacy badge
- removed storage folder that is now managed by core
- renamed migrations

#### impersonate
- added sanctum

#### io
- fixed avatar in `IOEvent`
- small refactor
- improved logic in `IOEvent` and updated  `IOObserver`

#### localisation
- changed `web` middleware to `api`

#### logs
- replaced web middleware group with api for sanctum
- fixed helpers services namespace

#### measurement-units
- changed `web` middleware to `api`
- renamed migrations

#### menus
- changed `web` middleware to `api`

#### notifications
- changed `web` middleware to `api`
- updated codacy badge

#### pdf
- updated codacy badge

#### people
- replaced web middleware group with api for sanctum
- updated codacy badge
- renamed obs to notes

#### permissions
- added abilities trait
- added comments and documents as dependencies
- added `HtmlDescription` to validation
- removed tutorial permission (added dynamically from the tutorials package)
- updated web middleware group to api for sanctum

#### products
- changed `web` middleware to `api`
- updated relation
- updated codacy badge

#### rememberable
- updated codacy badge

#### roles
- changed `web` middleware to `api`
- updated `HasRoles`
- removed todo

#### searchable
- changed `web` middleware to `api`
- updated codacy badge

#### services
- changed `web` middleware to `api`

#### tables
- updated codacy badge
- updated helpers namespace

#### teams
- changed `web` middleware to `api`
- replaced direct relation traits with dynamic relations
- updated codacy badge

#### track-who
- use `Config` facade instead of helper
- refined tests

#### tutorials
- added tutorials dynamic relations to permission
- updated web middleware group to api for sanctum

#### upgrade
- updated codacy badge

#### versioning
- updated codacy badge

# upgrades steps
### Backend
1. update dependencies to next major for example core ^5.0 (like [this](https://github.com/laravel-enso/enso/blob/6d98e9348bd79f203e1edcbd40732d70e083278a/composer.json))
2. run `composer update`
3. add `SANCTUM_STATEFUL_DOMAINS ` to .env (like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-cbfd64a28982a1818f2b5f16e7f9d634R68))
4. remove App from namespace of packages,(you can use this regex, `LaravelEnso\\(.*)\\App\\` replace with `LaravelEnso\\$1\\`)
    - you need to replace `laravel-enso/(.*)/src/App/` with `laravel-enso/$1/src/` too
5. `Comments`, `Discussions` & `Replies` traits were removed and you need remove them from `User.php` (like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-4614b2d052a2cb7486640775e2bdbb55R2-R9))
6. run `composer dump-autoload`
7. you need to add the `AuthorizationCookie` and `EnsureFrontendRequestsAreStateful` middleware classes to middleware group (like [this](https://github.com/laravel-enso/enso/blob/f0fedbab000035b9b998290c1fd2d2af1e038e0f/app/Http/Kernel.php))
8. if you didn't bind Core/User to the local User, you need to do this now in `AppServiceProvider` (like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-80bda0ca3af455d6354e095203e0199aR11-R14) )
9. you need to replace the `web` middleware with `api` in `RouteServiceProvider.php` and in your local `api.php` routes (like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-b467cc786635bd6945b17726282f1c64R28-R34))
10. you must update the configuration values for defaults.guard to `api` and api.driver to `sanctum` (like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-3fc9d8e570780c4eb337c6f860b1e8e0))
11. we have replaced the `fillable` property with `guarded` on all of our models, so make sure to update the local models accordingly
12. the `CompanyStatuses` enum was renamed to `Statuses`
13. you need to add types to `LaravelEnso/Migrator` `Migration` class fields (like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-9c0e569dfec04dd81a69d88cde76a0ef))
14. you may need to fix routes in imports and static files (like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-2e0b85f74baf44e5614b951a9b21056bR100)) (you can use this pattern for searching `laravel-enso/.*/src/database`)
15. publish the sanctum config `php artisan vendor:publish  --tag=sanctum-config`
16. publish the monitoring seeder `php artisan vendor:publish  --tag=control-panel-api-seeder` (optional, if you’re using Control Panel Api)
17. add `Broadcast::routes(['middleware' => ['auth:sanctum']]);` to `routes/api.php`(like [this](https://github.com/laravel-enso/enso/pull/316/files#diff-27c5e06ed9d12656d283f7d0c76b49bdR1-R32))
18. search & replace `use LaravelEnso\Helpers\Classes\` with `use LaravelEnso\Helpers\Services\`
19. `companies` doesn't have `documents`, `comments`, `discussion` as dependencies anymore, if you still need them you need to install them and using `DynamicMethod` (like [dynamic-methods](https://github.com/laravel-enso/enso/tree/cf58505cec80bdc49003c0ea11d3837a60fbb4e9/app/DynamicRelations), [AppServiceProvider.php](https://github.com/laravel-enso/enso/pull/316/files#diff-80bda0ca3af455d6354e095203e0199aR16-R28), [composer.json](https://github.com/laravel-enso/enso/pull/316/files#diff-b5d0ee8c97c7abd7e3fa29b9a27d1780))
20. `how-to`, `activity-log` & `tutorials` were removed from the `laravel-enso/core`, therefore if you need to use them you need install too (like [this](https://github.com/laravel-enso/enso/blob/6d98e9348bd79f203e1edcbd40732d70e083278a/composer.json))
21. `obs` field was replaced with `notes`, you need to update migrations and factories regarding this change
22. replace the deprecated `defaultAddress()` method with `address` where necessary
23. publish the telescope assets by running `php artisan telescope:publish`
24. publish the horizon assets by running `php artisan horizon:publish`
25. update version `4.0.0`

### FrontEnd:
1. update dependencies to the next major version (for example `"@enso-ui/ui": "^3.0"`) except (`clipboard`, `confirmation`, `datepicker`, `directives`, `divider`, `dropdown-indicator`, `enums`, `erd`, `laravel-validation`, `money`, `progress-bar`, `progress-circle`, `route-mapper`, `strings`, `switch`, `tabs`, `textarea`, `themes`, `transitions`, `wysiwyg`, `uploader`) (like [this](https://github.com/laravel-enso/enso/blob/6d98e9348bd79f203e1edcbd40732d70e083278a/client/package.json))
2. run `yarn`, `yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patch files
3. remove the `eslintrc.js` file from the project root
4. remove `App` from namespace of packages (you can use this regex, search for `LaravelEnso\\(.*)\\App\\` and replace with `LaravelEnso\\$1\\`)
5. `how-to`, `activity-log`, `tutorials` were removed from the `enso-ui/ui`, therefore if you need to use them you should install the packages and set them up (you can look at [.eslintrc.js](https://github.com/laravel-enso/enso/blob/cf58505cec80bdc49003c0ea11d3837a60fbb4e9/client/.eslintrc.js), [app.js](https://github.com/laravel-enso/enso/blob/cf58505cec80bdc49003c0ea11d3837a60fbb4e9/client/src/js/app.js), [vue.config.js](https://github.com/laravel-enso/enso/blob/cf58505cec80bdc49003c0ea11d3837a60fbb4e9/client/vue.config.js), [router.js](https://github.com/laravel-enso/enso/blob/cf58505cec80bdc49003c0ea11d3837a60fbb4e9/client/src/js/router.js))
6. `companies` doesn't depend on `documents`, `comments` or `discussion` anymore, if you still need them you can use patch (like [this](https://github.com/laravel-enso/enso/blob/5ea9ba20f63865105acd13c65838f79de9ac860a/client/patches/%40enso-ui%2Bcompanies%2B2.0.1.patch))
7. toastr was changed in this version, and you need to inject it wherever you need(like [this](https://github.com/enso-ui/forms/commit/51020d02320ff184dab1fda9b5e08eee310fcc65#diff-430b1af0e264e06ed63092d6452b76f5R36-R178)) (it's optional but recommended)
8. modal was changed and the :show property has been removed, you need to use v-if instead of :show (like [this](https://github.com/enso-ui/files/commit/e167a81b5743444c2466228db7f5bbd329efb49b#diff-19fdd3d0be7c460814ca0301e0d0c61aR1-R5) and [this](https://github.com/enso-ui/companies/commit/7d016b35ea2f580ccc035196eba5f1196183f889#diff-4cdb1f903fa4351c4fa1a92c10489760R61-R68))
9. `documents`, `comments`, `addresses` & `discussions` were extracted from `Accessories` therefore if you need them you can import them from `@enso-ui/bulma` instead of `@enso-ui/accessories` (like [this](https://github.com/enso-ui/people/pull/8/files#diff-255683f769d6397e63c0976349f1204cR70-R72))

## 3.9.5

### front-end

#### accessories
- updated components to use the `User` resource format for avatar
- added localization button for addresses

#### activity-log
- updated components to use the `User` resource format for avatar

#### calendar
- fixed `EventConfirmation`
- upgraded to `vue-cal 3`
- fixed style

#### categories
- updated for the new BE
- added `laravel-validation` as dependency

#### charts
- small refactor

#### commercial (private)
- added `laravel-validation` as dependency
- updated import of `Errors` class in `RowLine` to use the new `laravel-validation` package

#### contracts (private)
- updated `Card` component to use the `User` resource format for avatar
- uses `Avatar` component instead of img in `Card.vue`

#### directives
- fixed `clickOutside` when the target isn't a child of container
- for solving this issue, added a deep modifier to check `contains` with positions
- updated `clickOutside`

#### dropdown
- removed stop propagation as it uses the improved `v-clickOutside`
- added `disable-controls` boolean prop
- fixed `disableControls` reactivity

#### emails
- added `laravel-validation` as dependency

#### files
- updated components to use the user resource format for avatar
- added clipboard to `Url.vue`

#### financials (private)
- added `laravel-validation` as dependency

#### forms
- added the ability to customize wysiwyg's toolbar
- extracted `Errors` in its own package
- added a new `RevealPassword` component
- uses `RevealPassword` in `InputField`

#### inventory (private)
- added `laravel-validation` as dependency

#### laravel-validation (new)
- new package that contains an `Errors` class that maps on the Laravel `ValidationException` messages

#### mixins
- parses number for type safety in `shortNumber`
- removed unneeded dependency

#### permissions
- added `cssClass` for menus

#### projects (private)
- added `laravel-validation` as dependency

#### roles
- updated FE for the new BE `Permission` resource

#### tables
- merged custom and column internal filter and smalls fixes
- small refactor in label
- added in-place editing filter
- improved logic in `Filters` and `Labels` components
- fixed eslint
- small refactor
- fixed internal filters without custom

#### teams
- updated components to use the `User` resource format for avatar
- uses `Avatar` component instead of img in `AvatarList`

#### textarea
- updated eslint

#### typeahead
- improved behaviour when no results are found
- added `min-query-length` property
- added search event when pressing enter
- fixed axios cancel token
- provided query on item slot
- added optional search button

#### ui
- fixed theme and rtl
- updated `preferences.js`
- updated `AuthForm` to display error messages instead of toastr
- uses the new `RevealPassword` component in `AuthForm`

#### webshop (new) (private)

#### wysiwyg
- updated eslint


### back-end

#### activity-log
- updated `Timeline` response to use `User` resource instead of `TrackWho`

#### addresses
- updated validator: changes `is_default` to be required
- removed unnecessary query
- removed form builder region label usage
- added rememberable in address
- fixed one liner
- added localisation functionality with google maps integration
- uses laravel Http instead of guzzle; refactor and cleanup

#### calendar
- added fixes such that:
    - when an event in the middle of the sequence is deleted, then it should break the sequence first then delete events
    - when series of events are updated in the middle of the sequence then it should not change the frequency
    - when a sequence of events is deleted, then the cache will be invalid
- fixed frequency update, type equality in `ValidateEventRequest.php` and edge case when update date of an event in the middle of the sequence

#### categories
- improved recursive relations
- renamed `recursiveParents` relation to `recursiveParent`
- added `currentAndBelowIds` and relations trait
- updated self relations to static
- added `parentTree` helper

#### commercial (private)
- updated client stock import
- cleanup in company service provider

#### contracts (private)
- updated `AdditionalAct` resource to use `User` resource instead of `TrackWho`

#### core
- added products and localize upgrade
- updated `LoginController` to use `ValidationException` instead of `Authentication`
- fixed `ValidatePasswordRequest` and `ForgotPasswordController`

#### countries
- added region label model helper

#### discussions
- updated resources to use `User` resource instead of `TrackWho`

#### documentation
- updated documentation for categories and products

#### dynamic-methods
- added scope support

#### files
- updated `File` resource to use `User` resource instead of `TrackWho`
- added new `publicPath` method in trait & contract

#### io
- updated `IO` resource to use `User` resource instead of `TrackWho`

#### measurement-units
- renamed `UNITS` constant from seeder to `Units`

#### permissions
- improved permissions types, added `Permission` resource

#### products
- added `html_description`,  dynamic scopes to product and dynamic relations to category
- removed unused `hasMappedProducts` and adds `manufacturedProducts` for companies

#### roles
- improved roles validation
- uses resource in permission tree

#### tables
- fixed export edge case
- updated `Enum.php`

#### teams
- updated `Team` resource to use `User` resource instead of `TrackWho`


### Upgrade steps

To upgrade:

- run `composer update` in the project's root
- run `yarn, yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patches
- update the Enso version to 3.9.5 in `config/enso/config.php`
- the `Errors` class was extracted from `enso-ui/forms` to it's own package `enso-ui/laravel-validation`. If using it locally, make sure to update the imports.
- ensure that the `php artisan enso:upgrade` command is run
- there is a new `localize` addresses route added, please ensure that the roles/permissions are correctly configured for your projects and then save the roles configurations
- update the `client/src/js/enso.js` file using the package version as reference
- make sure to have `vuex-router-sync` dependency in `package.json`

## 3.9.4

The release includes bug fixes as well as enhancements, some of which are potentially breaking.


### front-end

#### accessories
- updated the user options route used for tagging

#### charts
- added a short number option to the `Chart.vue` component

#### commercial
- updated the bundled products index sample page

#### emag
- added a products index sample page

#### financials
- updated the index pages' filters to filter on `date` instead of `due date`

#### inventory
- updated the bundled products index sample page
- switched from using the `RoAddresses` component to using the `Addresses` component
- updated the Addresses related components: cleanup and refactor due to new structure & fields

#### modal
- test if we are ready to release the new refactored modal

#### products
- added a product picture column for the index table
- made the product image clickable, which opens the image in a new tab

#### quick-view
- updated the default size (width)

#### roles
- fixed the configure and save buttons in role edit form

#### search-mode
- added Algolia support

#### tables
- fixes custom boolean internal table filters

#### ui
- fixed duplicate requests being made on language change
- removed deprecated media resources, which have been moved to the back-end `core` package (and need to be published)
- added custom modal for offering the choice of deleting a user simultaneously with its person


### back-end

#### addresses
- the addresses package was completely refactored. It now supports regions and localities,
and some functionality was integrated from the ro-addresses package which will be deprecated. The update includes:
    - the addition of the region & locality model, relationships, routes, etc
    - the `Country` model now has relationships with the above models
    - the update of the table and structure migrations
    - the addition of an address select route/controller/resource
    - the removal redundant country relationship load on the select options flow
    - the update & enhancement of the address form and template
    - the update of the address factory & seeders
    - the addition of an unique index to regions
    - the inclusion of a Region seeder for Romanian counties and US states
    - the inclusion of a Locality seeder for Romanian localities
- the AddressFetch validator now uses the `TransformMorphMap` trait

#### avatars
- removed the `ensureFolderExists` method call
- updated the `Files` test folder references as the config key `enso.files.paths.testing`
has been updated to `enso.files.testingFolder`
- the `Avatar` model now uses the `CascadesMorphMap` trait
- `morphMap` is now used for the `Avatar` model

#### calendar
- renamed notification template and updated button color

#### categories
- added a `hasChildren` scope and an `isParent` helper method on the `Category` model
- updated request validator due to `MapsRequestKeys` refactor

#### core
- the `php artisan enso:storage:reset` also handles the creation of missing storage folders
- the image resources previously present in the `@enso-ui/ui` package have been moved to the this package
- renamed the resource publishing tag from `core-images` to `core-assets`
- added a FilesIndex upgrade service that attempts to set and unique index
on the `files` table to avoid any duplicates. If there are duplicated records present,
the upgrade will list the duplicates and skip adding the index
- added upgrades for `Addresses`, `Documents`, `Files`, `Discussions`, `Comments`, morphMap, which replaces class names with their corresponding short morph map keys
- fixed user notifications which sometimes were not found
- added the ability to delete the attached person when deleting a user
- refreshed the email theme
- added an `Addresses` migrator due to the addresses' package refactor
- removed the avatar label in the users table
- removed avatar label in users table

#### companies
- refactored to use `mapMorphs`: the `Company` model now uses the `CascadesMorphMap` trait

#### comments
- added controller for customizing taggable users
- the `Comment` model now uses the `CascadesMorphMap` trait

#### countries
- added the `Relations` trait on the model, so it can support dynamic relationships

#### data-export
- refactored to use `mapMorphs`: the `DataExport` model now uses the `CascadesMorphMap` trait

#### data-import
- updated the `files` test folder references
- refactored to use `mapMorphs`
- fixed rejected import deletion bug causing rejected files to not be deleted
- fixed rejected import file name bug causing the file to have the extension added twice
- added a cleanup upgrade for left-over rejected models & files in core

#### documents
- updated the `files` test folder references
- added the `$folder` variable to the `Document` model
- the request validator now uses the `TransformMorphMap` trait
- the `Document` model now uses the `CascadesMorphMap` trait
- `morphMap` is now used for the `Document` model

#### discussions
- the request validator now implements the `TransformsMorphMap` interface
- refactored to use `mapMorphs`: the `Discussion` model now uses the `CascadesMorphMap` trait

#### files
- refactored the paths config: now attachable models should have a `$folder` property or a `folder()` method
- updated the `Files` test folder references as the config key `enso.files.paths.testing`
has been updated to `enso.files.testingFolder`
- added handling logic for tests within the `HasFile` `folder()` method
- refactored to use `mapMorphs`: the `Upload` model now uses the `CascadesMorphMap` trait

#### filters
- adds Algolia support in search mode

#### forms
- when building the form, the enums are now resolved from the service container
- fixed the toggling of tab visibility
- makes section's columns size customizable when building a form via the `columns(string $field, int $value)` method,
where the `$field` parameter is used to identify the section to be modified

#### helpers
- added a searchable trait for Scout that makes sure that reindexing is performed only when indexed attributes are changed,
avoiding unnecessary Algolia operations
- added the Sleep service class that can be used to sleep during code execution `!!`
- moved the `VatRates` enum from the `financials` package
- improves `MapsRequestKeys` trait
- added `morphMapKey()` method to the `CascadesMorphMap` trait which determines the model's morph map key
- added the `TransformMorphMap` trait

#### how-to
- refactored to use `mapMorphs`: the `Video` model now uses the `CascadesMorphMap` trait

#### localisation
- updated language resources
- fixed some bugs found when adding keys
- renamed `localisation-lang-files` tag into `enso-localisation`.
Under this tag we're publishing only Laravel's lang files
- removed unused localisation files from the `app` directory
- local translations are now saved to the local `app` directory when adding or updating
- core translations are now saved to the enso localisation package directory when adding or updating
- local app localisation resource files are now merged with the enso package's localisation resource files
- added `SanitizeAppKeys` class in order to remove from app localisations the keys found also in enso localisations
- added some missing translations

#### menus
- add the `isParent` & `isNotParent` scopes on the Menu model

#### people
- added internal table filter for filtering people with/without users
- refactored to use `mapMorphs`: added `CascadesMorphMap` on the `Person` model
- optimizes the `company()` helper query
- person now touches user on each edit

#### products
- added `name` and `part_number` to the options builder `$queryAttributes` variable
- the `Picture` model now implements `AuthorizesFileAccess` and access is allowed by default
- added validation to disallow the selection of a parent category in the product form
- added product pictures to the products table
- updated publish tag & paths from `'products-resources', 'enso-resources'` to `'products-assets', 'enso-assets'`
- updated the default image
- removed package's `VatRates` enum and switched to using the `VatRates` from the `Helpers` package
- updates package product factory re: measurement units, causing the creation of a new measurement unit
if one was not provided to the factory
- shortened the picture label in table template
- the picture now touches the product

#### ro-addresses (deprecated)
- the package is now deprecated, will not be maintained and should no longer be used

#### select
- added Algolia support, which is disabled by default

#### services
- updated `VatRates` import post enum refactor
- fixed service factory re: measurement units bug, causing the creation of a new measurement unit when one was
not provided
- the vat percent is now a selectable value within the form
- fixed description field width (full column)

#### tables
- on big tables, totals are shown only when `forceInfo` is `true`
- fixes raw total edge case when using bindings in the query select statement
- added Algolia support, which is disabled by default
- fixed internal bug in custom filters without server side options

#### upgrade
- small refactor & fixes; updated structure migration reported message


### Upgrade steps

To upgrade:
- run `composer update` in the project's root
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patches
- update the Enso version to 3.9.4 in `config/enso/config.php`
- if using the `MapsRequestKeys` trait, within the respective request validators, update the controllers to use `$request->validated()` instead of `$request->mapped()`
- for all the enso models that use the `Addressable`, `Commentable`, `Discussable`, `Documentable` traits, we are now using `Relation::morphMap(...)`
and short keys instead of default namespaces as this solves issues with relationships breaking when extending models which use `morph` relationships.
For consistency, you should do the same to your local models (you may look at the Company model & companies AppServiceProvider classes as example)
- the `files` test folder config key has been updated from `enso.files.paths.testing` to `enso.files.testingFolder`. If you are customizing the value, make sure to update the config file structure. Also make sure to update the local file after the one in the files package.
- if using the `products` package, note that the validator's `validateUnicity` method has been renamed to `validateUniqueness` - update your local validator if required
- for this release, we've switched from using predis to using phpredis. Ensure that:
    - the phpredis extension is installed on your (live) machines
    - the `redis.client` configuration option is set to `phpredis` in your `config/database.php`
    - if present in your env, the `REDIS_CLIENT` key value is `phpredis`
    - remove the `predis` package from your `composer.json`
- we've consolidated some assets (picture) locations and simplified the build process. You should:
    - run the `php artisan vendor:publish --tag=core-assets` command
    - cleanup the multiple `CopyPlugin` instances and keep just the command that copies assets from `../resources/images` to `images`. Use enso's `vue.config.js` file as an example
- the `VatRates` enum was removed from the `financials` & `products` packages and put in the `helpers` package. If using it locally, update the namespace to `LaravelEnso\Helpers\App\Enums\VatRates`
- the localisation package and flow has been enhanced. To update for the new flow do the following:
    - remove the `enso` resource directory from local language resources. From now on, when merging translations the core translations will be taken directly from the package resources
    - run `php artisan vendor:publish --force --tag=enso-localisation`
    - remove from your local `composer.json` file `"php artisan vendor:publish --tag=localisation-lang-files"` from under the `post-update-cmd` section
- since the email theme assets were updated, if you want to use the refreshed theme, you should publish the assets with `php artisan vendor:publish --force --tag=enso-email`
- the addresses package has been refactored and updated. You should:
    - publish the package seeders with `php artisan vendor:publish --force --tag=addresses-seeds`
    - publish the `AddressFactory.php` file with `php artisan vendor:publish --force --tag=addresses-factory`
    - if present, delete the local `RoAddress` factory from the factories folder
    - if using the `addresses` package WITHOUT the `ro-addresses` extension, make sure that the `php artisan enso:upgrade` command is run AFTER `php artisan migrate`
    - if using the `addresses` package WITH the `ro-addresses` extension, make sure that the `php artisan enso:upgrade` command is run BEFORE `php artisan migrate`
    - update the local/published `addresses` config file using the package version as reference
    - since there are some new addresses routes added, please ensure that the roles/permissions are correctly configured for your projects and then save the roles configurations
- run `php artisan enso:upgrade` considering the mentions above (in the addresses section)



## 3.9.3

The release includes many small enhancements as well as bug fixes.

### front-end

#### categories
- removed deprecated routes & pages
- added the `CategoryTree` Vue component featuring an improved flow, CRUD & reorder abilities
- updated dependencies
- updated move route
- now the selected category is cleared when destroying category
- fixed the package entry point

#### calendar
- added translation for the calendar's name

#### charts
- fixes typo/leftover regarding the label formatter function
- fixed data-labels with formatter
- fixed progress in info-panel

#### commercial
- added short numbers to the stats info panel
- added picture to items
- pictures are now vertically aligned in the product selection typeahead

#### control-panel
- removed unneeded dependency
- made all top columns narrow

#### emag
- updated routes
- ui updates
- adjusted for missing match's pictures
- refactor to make available more information in sub components
- fixed enum option name
- unmatched products with a selection of emag products are now styled differently
- refactored components
- fixed missing product id
- now modal is closed when match choice is made
- matching process fixes
- further tweak for the modal closing; removes published/is_published usage

#### financials
- added short-numbers to info panel

#### modal
- removed deregisteration from `close`, added it to `beforeDestroy`

#### products
- updated form for the new `CategoryTree.vue` component
- added box on categories in form
- added picture gallery
- updated `BaseForm` for gallery
- added missing dependency
- added missing import

#### select
- fixed bug related to the disabled selection of options while loading the option list

#### ui
- parses number for type safety for the `shortNumber` formatter

#### uploader
- added support for manual uploading


### back-end

#### categories
- updated factory
- fixed validation bug
- fixed moving of categories within the tree
- updated the move route

#### cli
- refactored to get rid of deprecation notice

#### core
- adds categories upgrade
- fixes user conflict exception

#### files
- changed resize / optimize order

#### image-transformer
- allows transformer to work with local files too

#### products
- added product pictures
- fixed reordering
- added a picture relation for the default picture (order_index 1)
- removed `active` filter from product options controller

#### roles
- updated to use injected service in command handle method

#### upgrade
- fixed default role permission syncing
- updated `Structure.php`
- fixed typo and default role query
- added a new `ShouldRunInConsole` contract
- removes invalid logic
- removed deprecated exception

### Upgrade steps

To upgrade:
- run `composer update` in the project's root
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patches
- update the Enso version to 3.9.3 in `config/enso/config.php`
- if using the `categories` package, ensure that the `php artisan enso:upgrade` command is run

## 3.9.2

The release includes small changes as well as new, powerful features for the tables package.

### front-end

Front-end packages have had their `yarn.lock` file removed as it wasn't mandatory and fixed various automated depencency vulnerability warnings.

#### accessories
- removed `tooltip.js` as direct dependency
- fixed comments' avatar display
- reverted to 'component'-wrapper class names for the `Discussions` and `Comments` components

#### categories (new)
- created a new package which is currently a dependency of the products package

#### charts
- added slot for controls
- now performs fetch on source change
- added precision to info panel's sum compution
- added missing shortNumber filter
- fixed progress circle missing import
- fixed bug in infopanel when no data available
- added default min:0 for y axis ticks
- added info panel to the package
- improved chart to use formatter function on y axis

#### commercial
- added stats example page
- added missing package dependencies
- fixed product select template
- updated `QuickView` component import
- added a github issue template to the repository

#### confirmation
- removes `tooltip.js` as direct dependency

#### data-import
- updated/fixed the Enum usage
- added a github issue template to the repository

#### departments
- updated menu icon
- updated ui dependency requirement

#### directives
- added a new `v-resize` directive, meant to be used with input fields, that resizes the field based on its content length

#### dropdown
- removed `popper.js` as dependency
- cascaded the `hide()` method;
- fixed the proper closing of drop-downs when dealing with multiple drop-downs
- added stopPropagation for `click` events
- tweaked the component height to have it aligned with other Enso UI components

#### enums (new)
- micro package that exposes Enum functionality, similar the the back-end package with the same name

#### filters
- removed `tooltip.js` as direct dependency
- `@enso-ui/strings` was added as a dependency as some utility methods are used  within `CoreDateFilter`

#### forms
- removes tiptap as dependency

#### hr
- added fa-pro dependency
- removed unneded dep

#### inventory
- added addresses to the warehouse edit form as a result of adding an address relationship to the warehouse model
- the `@enso-ui/products` dependency was updated to the new minor version
- added a github issue template to the repository

#### permissions
- the `permission.js` mixin was converted to a module
- added a github issue template to the repository

#### quick-view
- added a github issue template to the repository
- removes unneeded `@enso-ui/card` dependency

#### roles
- updated the roles configuration component to work with the new permission module
- added a github issue template to the repository

#### search-mode (new)
- added support for `exact` and `doesn't contain` matching
- added stopPropagation for the `click` event

#### strings (new)
- micro package that contains a set of string manipulation methods

#### tables
- added support for configurable, state persistent, general filters
- addressed bug tooltip position bug for some tables with one or two rows
- translation support was added the column visibility selection
- `@enso-ui/select` was added as dependency as dropdown usage was replaced by select
- `@enso-ui/enums` was added as dependency as Enum computation was added to the front-end
- added support for average totals
- extracted search in its own component
- fixed some layout problems in the top controls
- fixed a bug where a double fetch was performed when resetting preferences
- trimmed down request by removing garbage data
- fixed preferences handling

#### teams
- added a github issue template to the repository
- fixes team name padding in card

#### themes
- added the `sidebar.scss` component as part of the fix for the UI menu issue

#### tutorials
- updated column name in the index table
- updates enum slot to the new table
- added a github issue template to the repository

#### typeahead
- `itemEvents` & `highlight` attributes are now exposed in items slot

#### products
- fixed directives requirement/import
- added category selection to the product form as the product model now has a  category relationship
- `@enso-ui/categories` was added as a dependency
- added a github issue template to the repository

#### select
- updated the multi-select trigger css (set height & min-height)
- extended selection slot to also cover the 'no selection' or 'no options' scenarios
- fixed bug where select height was not matched with inputs
- fixed `select` / `deselect` events payload to include full object when working in objects mode

#### ui
- fixes collapsed sidebar label position on scroll
- removed `tooltip.js` as direct dep
- fixed navbar search tag filtering
- `@enso-ui/enums` was added as a dependency
- fixed bug related to missing a background color for the menu, on mobile usage mode
- used interpolation syntax for scss variables usage

### back-end

#### addresses
- replaces helper with facade
- added checks for single vs multi address support

#### avatars
- now the supervisor can update the avatar of the impersonated user
- refactored Default Avatar service, the create method returns now the freshly created avatar
- improveed the logic in test

#### calendar
- removed event body from the birthday calendar
- refactored event request validator
- fixed logic in event policy causing users with the proper roles to not be able to edit certain events

#### categories (new)
- the package adds categories functionality and is currently a dependency of the products package

#### charts
- now axes are displayed by default

#### cli
- removed log
- fixed bug that was not allowing the creation of a parent menu with null route

#### control-panel
- fixed bug caused by url leading slashes

#### comments
- fixed the user resource used for displaying the avatar

#### companies
- fixed the publish tag
- added importer & excel seeder
- fixed enum usage
- updated the static Company model `owner` method

#### currencies
- added slot for the symbol table column

#### data-import
- fixed rejected import download
- removed deprecated attribute from table select
- fixed enum usage in table

#### filters
- fixed Hour typo related bug
- added `TimeSegments` enum & timeSegment getter and property in the `Interval` service
- extended comparison operators with Equal, Is, IsNot, NotLike, NotILike
- extended search modes with exact and doesn't contain matching
- fixed a bug in the search service when having falsies as value
- adds tests for the new search modes

#### forms
- enums are now resolved from the service container

#### localisation
- updated a 'ro' translation value

#### permissions
- improved computed type by adding a Verbs enum

#### phpunit-pretty-print (new)
- created a phpunit pretty printer package

#### products
- added vat rates enum
- improved form
- added category attribute & functionality to the package
- added upgrade service to products

#### ro-addresses
- added missing facade import
- updated index controller for the new for scope
- refactors seeders
- added factory & tests
- fixes validator by adding missing attribute

#### select
- fixed resource instantiation via the usage of dependency injection

#### tables
- refactored optimal chunk service & its respective test
- enums are now resolved from the service container
- fixes enum localisation when building template
- added support for configurable, state persistent, general filters
- updated api version
- `filterable` is now a supported `meta` attribute within the json table configuration files used to mark columns that are filterable using the new filtering functionality
- `average` is now a supported `meta` attribute within the json table configuration files used to mark columns  for which we want a average type of total
- updates backend for the new trimmed request
- added some missing return types for methods
- fixed a bug in `rawTotals` where the result was being cast to `int`
- fixed an inconsistence where the columns was mapped in a Collection instead of a Obj
- added support for `exact` and `doesn't contain` search modes
- removed Enum computation in favor of front-end handling
- renamed the `fetchMode` method to `serverSide`
- added enum transformation for front-end enum processing
#### upgrade
- fixed exception method signature
- fixed admin role syncing in production for structure upgrade

### The new tables filters

While the new minimum configuration table filters are implemented and you may test drive them (by adding the `"filterable"` attribute in the table columns' meta arrays, and then configuring the filters from the table's UI), please note that some of the filters configuration options/values/structure may change. We therefore don't recommend using them just yet in production.

When this feature will reach what we consider a stable form, the various options will be explained and the documentation updated.

### Upgrade steps

To upgrade:
- remove from `client/package.json`:
    - extract-text-webpack-plugin
    - popper.js
    - postcss-cssnext
- add in client/package.json
    - postcss-preset-env
- run `composer require --dev laravel-enso/phpunit-pretty-print
- add in `phpunit.xml` `printerClass="LaravelEnso\PHPUnitPrettyPrint\PrettyPrint"`
- run `composer update` in the project's root
- run `yarn && yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patches
- update the Enso version to 3.9.2 in `config/enso/config.php`
- in `config/enso/tables.php` update the `comparisonOperator` and `searchModes` keys to:
```php
'comparisonOperator' => ComparisonOperators::Like,
'searchModes' => [
    SearchModes::Full, SearchModes::StartsWith, SearchModes::EndsWith,
    SearchModes::ExactMatch, SearchModes::DoesntContain,
],
```
- in `config/enso/select.php` update the `comparisonOperator` and `searchMode` keys to:
```php
'comparisonOperator' => ComparisonOperators::Like,
'searchMode' => SearchModes::Full,
```
- in `config/enso/imports.php`:
    - add the new companies importer under the `configs` array
    ```php
    'companies' => [
        'label' => 'Companies',
        'template' => 'vendor/laravel-enso/companies/src/App/Imports/Templates/companies.json',
    ],
    ```
    - update `app` namespace to `App` for userGroups' importer
- update `resources/preferences.json` and change the `expandedMenu` key to `expandedSidebar`
- if using the `products` package:
    - add the `LaravelEnso\Products\App\Services\Upgrades\Products` upgrade service class to your upgrade logic and if customizing the validation/form, extending the model, ensure that the new attribute is fillable/etc as required
    - since products now depends on the `@enso-ui/categories` package, you should also import the package's icon and routes

## 3.9.1

The release includes many small changes both on the back-end and the front-end.

### front-end

#### accessories
- updated avatarLink usage
- removes `quick-view` due to extracting it to its own package

#### calendar
- switched `vuecal` to default grey theme
- added translation for the small calendar

#### card
- added `is-naked` on card control

#### checkbox
- updated the `CheckboxItems.vue` component class

#### commercial
- updated enso date filters usage

#### contracts
- fixed parties enum in `Index.vue`
- updated enso date filters usage

#### financials
- updated enso date filters usage

#### how-to
- fixed template upload vertical alignment

#### logs
- log card controls are now naked instead of success/info/danger

#### mixins
- updated last route / intended route mutation usage

#### modal
- small refactor

#### projects
- fixed icon for the `ProjectCard` component

#### quick-view (new)
- replaced hardcoded scss `top` value with variable in order to detect navbar height

#### route-mapper (new)
- new micro package which contains the route mapping logic

#### tables
- fixed tag width on boolean columns
- removed unnecessary span around cells
- improved top controls
- updated search layout
- enhanced column visibility & style selector
- added helper for invisible columns

#### teams
- fixed team name padding in card

#### themes
- renamed the `is-hoverable` helper to `is-hoverable-item`
- added a settings component
- improved the font import, made it easier to customize
- added `Muli` as family secondary font, used for the refactored menu
- adjusted shadows for `is-raised`, `raises-on-hover`, box and card
- made changes to improve contrast for both themes

#### typeahead
- drop down events are now cascaded
- exposed `itemEvents` & `highlight` in the `items` slot

#### toastr
- vertically centered the message icon

#### ui
- removed deprecated `Route.js`
- refactored document title, `route.js`
- small refactor in `Loader.vue`
- now using intendedRoute & intendedPath when redirecting a logged out user after login
- renamed `MenuState` to `SidebarState`
- implemented sidebar and navbar variables
- updated aside shadow to be more discreet
- changed page header animations to simple fade
- updated navbar elements
    - changed order for sidebar control
    - added tooltip on env indicator
    - removed arrow from notifications
    - added a long awaited user dropdown when clicking the user profile link that allows quick logout
    - upgraded search:
         - by default it is hidden
         - can be activated by clicking the search icon or using the `/` key
         - on `esc` & blur it hides itself
- updated sidebar / menu style:
     - made the sidebar wider
     - added a new font
     - increased the menu-label & menu-item font
     - updated highlighting and selected state of menu
     - the parent menu now remains open when changing to a menu with a different parent
     - added a visual indicator / handle for menu reorder
     - refactored the way active menus are managed
- refactored store
    - renamed `menus` store module to `menu`
    - renamed `layout/menu` module to `layout/sidebar`
    - renamed `layout/settingsBar` to `layout/settings`
    - added a `layout/search` module for managing the global search state
    - integrated the logout request into the `auth.js` module
- made the user group forms smaller
- updated the avatar component to use the user resource format
- added footer resize on sidebar collapse
- added footer transition
- made bookmarks shadow similar to that of the sidebar
- renamed sidebar related classes (menu => sidebar)
- set the menu font smaller (0.95em)
- fixed bug in search when selecting from list
- updated the sidebar state's label

### back-end

All back-end packages have been updated due to renaming the `app` folder to `App`. You can find more information below.


#### avatars
- fixed trait folder name
- added unique constraint for the `user_id` column

#### cli
- refactored logic & tests as needed to support the generation of files in both local & package modes, using the correct case for the App folder

#### companies
- added a default, open/permissive policy for the controller actions
- project specific logic can be created locally when needed, by extending and binding a new policy

#### core
- added a `role` relation to user group
- adjusted the user group form
- updated the way the avatar is shown in users table
- added a unique constraint for the `user_id` column in the `avatars` table
- fixed namespace for the avatars upgrade command

#### currencies
- dropped Types from migrations

#### data import
- removed deprecated parameter from the `UploadedFile` constructor call

#### excel
- fixed namespace for ExcelExport from `LaravelEnso\Excel\App\Exports` to `LaravelEnso\Excel\App\Services`

#### filters
- fixed incorrect interval filtering by returning copies of the carbon objects
- adds a new search service to be used for query builder searching

#### helpers
- added a new `When` helper trait which can be used in a similar fashion to query builder style

#### localisation
- added translation keys for the Sentry front-end error report form
- small keys cleanup
- updated localisation form layout
- updated user translation for the 'ro' language files

#### menus
- moved attribute set from tree builder to resource
- added an `active` attribute to the resource

#### people
- added a default, open/permissive policy for the controller actions
- project specific logic can be created locally when needed, by extending and binding a new policy
- multi-tenant specific request authorization logic has been removed form the request validation
- fixed test

#### products
- fixes failing tests when suppliers are not given

#### searchable
- implemented the new search service from laravel-enso/filters; removed local logic

#### select
- refactored traits, used the new `When` helper trait for a more fluent, conditional flow

#### tables
- implemented the new search service from laravel-enso/filters; removed local logic

#### upgrade
- fixed the structure migration
- fixed the default role permission syncing
- refactored native php function to collection for better readability


### Upgrade steps

It was necessary to rename the `app` folders as with newer composer versions,
the tool would complain (show notices) about the namespace not being psr4 compliant.

If these notices were to be present when deploying, Envoyer would stop the deploy process.

However, since the namespaces remained the same, these changes should not affect you.

To upgrade:
- run `composer update` in the project's root
- run `yarn`, `yarn upgrade && yarn` to ensure you have the latest versions and patches are applied. If necessary, update your patches
- update the Enso version to 3.9.0 in `config/enso/config.php`
- if using the `ExcelExport` class locally, search & replace `LaravelEnso\Excel\App\Exports\ExcelExport` with `LaravelEnso\Excel\App\Services\ExcelExport`
- if directly using import templates from any of the Enso packages, update the path to the JSON templates in `config/enso/imports.php`


## 3.9.0

This release includes many improvements and new features, bugfixes as well as the upgrade to Laravel 7.*.

Since the Laravel upgrade contains some pontetially breaking changes, you should take a look at the [official upgrade instructions](https://laravel.com/docs/7.x/upgrade) to see if/how you're affected.

### front-end

#### bulma
- added components: `TreeView`, `CheckboxManager`, `CheckboxItems`, `QuickView`

#### calendar
- fixed the event slot, due to the `VueCal` update
- fixed an UI template issue when the selected option was not ready
- added an update action when an event was modified via drag & drop due to the new VueCal feature
- fixed display for long calendar names
- refactored event update confirmation modal - now uses buttons instead of radio buttons

#### categories (new)
- created package that handles product categories

#### checkbox (new)
- created package with checkbox items & manager components - extracted from the roles package (role configurator)

#### clipboard
- added clipboard support for passing an argument to the copy method - the argument represents the value that you want copied to the clipboard

#### commercial
- small UI updates for the order lines
- cleanup of unused injection in `FormContent`
- implemented order lines reload when trying to add a line to an order with stale data

#### companies
- added a new `website` attribute to the company model and as a result, a new column is visible and clickable in the index table
- a corresponding upgrade was added to Enso (more information below)

#### discounts
- small refactor of the package's pages, removing duplicated code

#### dropdown
- updated  dropdown item selector strategy

#### emag
- updated form content & extracted logic into the `EmagOrder` component
- added check for the presence of the emag order id value

#### filters
- removed the deprecated SimpleDateFilter/ EnsoSimpleDateFilter components
- refactored & improved date filter to handle more intervals

#### financials
- improved payment type filtering logic, to work better with internationalization
- improved client filter to work better when used together with local state loading

#### mixins
- fixes throwing unkown errors
- makes `errorHandler` more readable

#### permissions
- permission `type` was extracted to a dynamic computed property and the db table's column was dropped
- added mixin with the CSS class used for the different permission types

#### roles
- `Configure.vue` now uses the new `@enso-io/checkbox` functionality which was extracted to a distinct package that roles now depends on

#### search-mode (new)
- a new dependency package that permits switching between the different search modes (full, starts with, ends with)
- this new package is now utilized by select, typeahead and tables

#### select
- fixes the `shouldDisableDropdown`/`dropdownDisabled` computed property
- improves the reload handling
- added a `searchLimit` property, with the default value fo 10
- added the new search mode functionality (hidden by default)

#### quick-view (new)
- a new dependency package that contains the `QuickView` component, extracted from the accessories package
- the quick view default width was updated (is a little larger)

#### tables
- enhances support for highlighting rows
- fixes tr `:key` attribute

#### themes
- added an `is-hoverable` helper class

#### toastr
- added a `when` method that allows fluent syntax while having conditionals

#### tree-view (new)
- added new package for the `TreeView` component

#### typeahead
- fixed the display of the 'no results' message visible when there are no results available
- added ongoing request cancellation when multiple requests are made
- added the new search mode functionality (hidden by default)

#### ui
- fixed the `shortNumber` filter, so that it does not alter 0 as well negative numbers
- fixed an edge case in `Enum.js`
- removed the dashboard route and page from the ui package (were moved to the local project)
- menus related components refactor (`has_children` attribute usage changed to `hasChildren`)
- refactored toastr usage in `Notifications.vue` & fixed small bug when toaster level was not specified
- adds support for redirect after login
- fixes edge case where error was sometimes not thrown when using the the `errorHandler`
- updated Sentry integration, the `RAVEN_DSN` key is no longer required

### back-end

The `type` attribute has been deprecated for structure migrations - all the packages with such migrations have been updated and have had the attribute removed.

Also, dependencies were updated as required.

#### action logger
- adds index on `created_at` column

#### avatars
- adds avatar resource

#### calendar
- refactors tests, adds validation for event destroy, updates validation for event, refactors frequency and sequence logic
- adds formatting for reccurence end date  for parent event
- adds check for sequence break so it is no longer performed when not needed, if performing update on first event in the sequence
- renames update type enum labels
- fixes bugs

#### categories (new)
- added new package that handles product categories

#### cli
- removes deprecated permission Types from stubs

#### commercial
- refactors `inCents` to decimal, small changes due to refactor
- updates migrations
- client stocks supplier is now optional
- updates client stock import

#### companies
- adds new `website` attribute (nullable)

#### core
- updates for Laravel 7
- removes `jessengers/date`
- adds DB upgrade for permissions
- adds `enso-aggregator` to composer.json
- extracts upgrade logic in its own package
- update due to `JsonParser` to `JsonReader` rename
- adds companies upgrade command due to new `website` attribute
- updates failed jobs id to bigIncrements
- adds `User` & `Grup` resources
- refactors `AppState` to return resources

#### countries
- update due to `JsonParser` to `JsonReader` rename

#### data import
- fixes edge case for cells that need trimming
- fixes tests to work with the new `UploadedFile`
- returns array from template show / store controllers
- update due to `JsonParser` to `JsonReader` rename

#### discounts
- decimal discounts refactor

#### files
- adds a `model` helper to the facade
- refactors deprecated `getClientSize` and `getClientMimeType` in `Files.php`

#### filters (new)
- new package that can work in tandem with the front-end date filter component to generate date interval values for queries, graphs etc

#### forms
- update due to `JsonParser` to `JsonReader` rename

#### financials
- refactors `inCents`
- modifies computors
- fixes supplier payment factory
- various small updates: updates suppplier payment validator, adds return types for methods, adds typed properties, updates factories, updates tests
- reverted to explicit asserts

#### helpers
- `JsonParser` was renamed to `JsonReader`
- adds `When` helper trait

#### hr
- refactors `inCents`

#### inventory
- fixes manual transactions for persistent processes
- refactors `inCents`

#### localisation
- updates middleware to use `Carbon` instead of `Jessengers\Date`
- update due to `JsonParser` to `JsonReader` rename
- fixes typo in factory

#### menus
- adds a `Menu` resource
- updates tree builder to return collection

#### notifications
- fixes test to fit the new `Carbon` serialization for models

#### people
- adds person resource

#### permissions
- small fixes
- refactors type into computed property

#### products
- refactors `inCents` to  decimal
- updates request validation by adding internal code unique rule

#### projects
- removes Types from migration

#### rememberable
- adds return null if id is null

#### roles
- refactors permission tree to work with permission computed type
- encapsulates config writing in model
- adds a role resource

#### select
- adds searchMode

#### services
- refactors `inCents` to  decimal

#### tables
- fixes global button filtering
- uses `getCountForPagination` to fix count for queries that use group
- update due to `JsonParser` to `JsonReader` rename
- adds datetime support
- adds a `dateTimeFormat` config option

#### upgrade (new)
- new package, contains upgrade logic for your local project

### Upgrade steps

- due to the upgrade to Laravel 7, there are quite a few small changes you have to do in your local project. Take a look at this [commit](https://github.com/laravel-enso/enso/commit/963af10ed4d794baf752219b303ddcd72451d22c) and check the list of changes. You should ignore:
   - `composer.lock`
   - `client/yarn.lock`
   - `.styleci.yaml`
   - `telescope` and `horizon` assets (you will publish these in the next steps)
- you may safely remove the `RAVEN_DSN` key from your `.env*` files as it's no longer required
- update `TelescopeServiceProvider` using [this](https://github.com/laravel-enso/enso/blob/c14d2d7a0c754ab8328171f9909d979e105ba832/app/Providers/TelescopeServiceProvider.php) as example
- update the sentry config file using [this](https://github.com/laravel-enso/enso/blob/c14d2d7a0c754ab8328171f9909d979e105ba832/config/sentry.php) as example
- run `composer update` in the project's root
- run `php artisan horizon:install`
- run `php artisan telescope:install`
- edit `client/package.json` and
    - update `@enso-ui/ui` to `2.5.x`
    - update `pusher-js` to `^5.0.0`
- rename in your .env* files `MAIL_DRIVER` to `MAIL_MAILER`
- run yarn, yarn upgrade && yarn to ensure you have the latest versions and patches are applied. If necessary, update your patches
- update the Enso version to 3.9.0 in `config/enso/config.php`
- run `php artisan vendor:publish --tag=select-config" to publish the `select.php` config
- note that the `type` attribute present in structure migrations has been deprecated and is no longer required - you may update your migrations, but it's not breaking if you leave it
- the database upgrade service has been refactored and extracted to its own package. If you have upgrade logic in your local project you may need to update it. You should use as an updated example the core upgrade [here](https://github.com/laravel-enso/core/tree/master/src/app/Services/Upgrades) and [here](https://github.com/laravel-enso/core/blob/master/src/app/Commands/Upgrade.php)
- update `config/cors.php` if your project requires it
- update local factories
- find any local `LaravelEnso\Helpers\App\Classes\JsonParser` usages and update to `LaravelEnso\Helpers\App\Classes\JsonReader`
- note that for Permission, the name should be unique; update the factory, look [here](https://github.com/laravel-enso/enso/blob/c14d2d7a0c754ab8328171f9909d979e105ba832/database/factories/PermissionFactory.php) for example
- update `App\Exceptions\Handler`, use [this](https://github.com/laravel-enso/enso/commit/1e8ad53994b230c2e5f65b7a82b41ad9b3570db0#diff-646a4842abf9023c975a9a1658a68b0a) as model
- make sure that in your composer.json you still have the following dependencies:
    - "doctrine/dbal": "^2.8",
    - "predis/predis": "^1.1",

## 3.8.2

This release includes much needed UI vue-select / dropdown refactor.

These changes are breaking when customizing/building upon the @enso-ui/select components.

### front-end

Most of the packages received a dependency list cleanup.

#### bulma
- added the dropdown item component

#### calendar
- updates color select for the new vue-select / dropdown

#### clipboard (new)
- a simple VueJS clipboard copy component

#### commercial
- small adjustment in Order.vue

#### contracts
- refactored ui imports

#### control-panel
- added ubuntu icon import

#### data-import
- refactored ui imports

#### datepicker
- adds is-small boolean prop

#### directives
- v-focus can now be active conditionally

#### dropdown
- adds arrow keys support
- updated selector strategy

#### emag
- components refactor
- loading flag enhancement

#### filters
- fixes format/altFormat small bug
- added input width for DateFilter

#### financials
- added documents & comments to client payments

#### projects
- refactored ui imports

#### select
- removes keyboard handling (moved to dropdown)
- updates the selection slot usage
- adds click modifier for tag / deselect
- improved tag handling
- fixed several edge cases
- adjusts search input size
- fixed dropdown indicator
- fixed tag delete button and label split when they did not fit the containing div

#### tables
- refactored dropdown use
- adjusted is-table-tag lateral padding

#### textarea (new)
- textarea component that can be easily integrated within the form

#### themes
- fixed small form-box overflow bug

#### typeahead
- upgrades dropdown usage

#### ui
- improves the main menu to handle indirect nested child pages
- fixes a small typo related bug in the notifications page
- upgrades dropdown usage
- adds a margin between tags and options for the navbar search dropdown menu items

#### wysiwyg
- removed premium plugins from the default configuration

### back-end

#### avatars
- fixed manual transaction for persistent processes

#### calendar
- fixed factories

#### control-panel
- improved token management

#### control-panel-api
- refined memory extracting
- updated operating system label
- general refactor & improvements
- fixed total memory reporting
- refactored closures
- fixes OS sensor value

#### currencies
- improved seeder
- fixed manual transaction for persistent processes

#### core
- added index for created_at to action logs table
- updated the upgrade command
- added a protected `indexExists($index, $table)` helper in `DatabaseUpgrade`
- fixed `Authentication` exception namespace

#### countries
- refactored seeder to use `JsonParser`

#### data-import
- added support for disabled imports (imports that are missing the template in imports.php config)
- fixed manual transaction for persistent processes

#### forms
- fixes test
- fixes error reporting for missing attributes

#### helpers
- enhanced `JsonParser` to support `Collection` & `Obj`
- small refactor

#### how-to
- fixed manual transaction for persistent processes

#### localisation
- fixed manual transaction for persistent processes

#### measurement-units
- fixed factory edge case issue

#### people
- fixed the appellative helper
- added dynamic methods dependencies in composer.json

#### products
- fixes a validation error occurring when saving a product with suppliers but without a default supplier

#### roles
- fixes visible role scope

#### select
- refactors option list retrieval flow
- ensures options are sorted alphabetically
- improves the options list limit computation

#### services
- the `Service` model is now `Rememberable`

#### tables
- refactored leftover `app` namespaces to `App`
- refactored remaining `collect()` usage to `Collection`
- fixed stub publishing
- updated `ButtonTest.php`
- fixed `Meta` `$filtered` type from `bool` to `int`
- fixed count cache key implementation
- added new feature that supports Custom Cache Key for table counts
- fixed bug resulted from refactoring affecting multi-selection filtering
- removed unneeded name attribute from buttons
- added support for json resources / resource collections on table properties
- made rogue column exportable by default

#### versions
- adds `Version` exception
- small refactor in trait
- fixed manual transaction for persistent processes

#### versioning
- fixed manual transaction for persistent processes

### Upgrade steps:
- edit `client/package.json` and update all @enso-ui packages to their next respective minor version

```bash
"@enso-ui/accessories": "2.4.x",
"@enso-ui/bulma": "2.3.x",
"@enso-ui/calendar": "1.4.x",
"@enso-ui/filters": "1.4.x",
"@enso-ui/forms": "1.4.x",
"@enso-ui/mixins": "1.1.x",
"@enso-ui/tables": "1.4.x",
"@enso-ui/ui": "2.4.x"
```

- run yarn, yarn upgrade && yarn to ensure you have the latest versions and patches are applied
- run `composer update` in the project's root
- update the version to 3.8.2 in `config/enso/config.php`
- if you have front-end customisations to Dropdown / VueSelect / EnsoSelect / Typeahead / EnsoTypeahead ensure that they're functioning okay and make changes if necessary
- if using `rogue` columns, unless you want those columns as exportable, mark each such column as `notExportable` in the table templates meta, since they're now exportable by default

## 3.8.1

With this release, we have upgraded sass-loader to the latest version(8.0.3)

### front-end

#### currencies
 - adds a Conversion.js service and a vuex store module
 - adds allowed prop to currencies
 - splits initialise in distinct actions for countries / currencies

 #### divider
  - centers title and slightly adjusts horizontal position

#### forms
 - removed optional SelectField params attribute binding to field.meta.params
 - adds slot in form field

#### modal
 - adds ability to stack multiple modals w/o breaking close on esc

#### products
 - small cleanup

#### projects
 - adds projects status
 - upgrades deps

#### roles
 - extract hover to themes
 - adds class
 - revert

#### tables
 - adds clearSelected Helper
 - set pagesSelected to false directly
 - refactors action slots

#### teams
 - updated deps versions

#### themes
 - fixes syntax
 - move hover logic
 - refactor content-manager

#### tutorials
 - upgrades sass-loader

#### ui
 - adds an Avatar.vue component that works with the backend TrackWho resource
 - refactors users table to use the new avatar component
 - updated dependencies version

### back-end

#### core
 - added migrations for morphable models namespaces
 - adds currencies permission in upgrade command
 - Spa and AppState flexibility #272
 - made AppState private methods protected.
 - Spa __invoke method will not instantiate with "new AppState" but with App::make
 - adds missing import
 - refactors Enso's Login event

#### countries
 - adds avoids deletion conflicts trait

#### currencies
 - fixes converter with default currency
 - adds check for same currencies in converter; adds exception if no rate is found
 - fix; needs refactor / rename
 - renames Converter to Conversion; adds an endpoint for making conversions; refactors validators location;
 - fixes typo in exchange rates table; adds an apiPrecision config option

#### data-export
 - adds a purge command
 - adds a retainFor config option

#### data-import
 - fixes validation/import logic
 - removed leftover/deprecated Validator methods

#### files
 - fixes forUser scope check

#### forms
 - adds option to customize label in form
 - added taggable to the list of supported meta params
 - removed params, pivotParams and customParams from the list of valid, optional meta attributes

#### helpers
 - fixes db seed progress bars
 - adds a DiskSize helper class for human readable values

#### image-transformer
 - removed leftover exceptions

#### localisation
 - removed leftover command
 - added new translation keys

#### migrator
 - removes leftover classes, improves structure migration rollback logic
 - fixes rollback when parent menu is null; small refactor
 - improves logic encapsulation
 - adds validation on rollback for permissions

#### products
 - improves syncSupplier method; improves validation

#### ro-addresses
 - fixes method signature in AddressForm

#### select
 - fixes bug when search is empty and the builder was making a comparison to %%

#### tables
 - removes unneeded name attribute from buttons
 - adds support for json resources on table properties
 - adds support for resource collection
 - adds comptesArrayColumns and computesModelColumns contracts
 - adds Resource computor
 - adds a strip template option that can receive an array of attributes that will be stripped from the response
 - refactors config to Config

#### track-who
 - fixes created by & updated by when no user is auth


### Upgrade steps:

- update sass-loader in `client/packages.json` from `"sass-loader": "^6.0.0"` to `"sass-loader": "^8.0.0"`
- add `bulma-extensions+2.2.2.patch` from the current repo to your `client/patches`
- update `client/vue.config.js` to compile the view locally instead of under the vendor folder
```
    filename: process.env.NODE_ENV === 'production'
        ? '../resources/views/index.blade.php'
        : './index.html',
```
- update the default route in `routes/web.php` to
```
    Route::view('/{any}', 'index')->where('any', '.*');
```
- add in `.gitignore` the local view (`resources/views/index.blade.php`)
- since this version we went back on building the app for both legacy and modern browsers. To enable that you have to:
    - update the `babel.config.js` file to:
    ```
    module.exports = {
        presets: [
            '@vue/cli-plugin-babel/preset',
        ],
    };
    ```
    - add the `--modern` flag in `client/package.json` for the build script
    ```
    "build": "rm -rf ../public/{js,themes,themes-rtl,images} && vue-cli-service build --no-clean --modern",
    ```
- run `yarn upgrade && yarn` in `/client`
- run `composer update` in project root
- update the version to 3.8.1 in `config/enso/config.php`

### Note:
Besides what's mentioned above, you should go through these files in your project and align / adapt their content with the ones from the Enso repo:
- client/package.json
- client/vue.config.js
- client/babel.config.js
- .eslintrc.js and client/.eslintrc.js

## 3.8.0

With this release, we have upgraded our back-end packages to require PHP7.4+. Consequently, we have made several changes to adapt our back-end code to the latest syntax such as:
 - refactoring to short closures
 - adding typed properties and method return types where necessary

Furthermore, we have also generally improved and refactored all of our packages in order for them to be consistent and more easily maintained. During this process we have aimed to:
 - **normalize package namespaces ( renamed `app` to `App` )**
 - replacing `collect()` helpers in favor of instantiating the `Collection()` object
 - drop redundant suffixes for job, exception and policy classes where necessary
 - refactor Exceptions to encapsulate error messages for consistency and reusability
 - split route files
 - add missing facade imports
 - use array syntax for service provider tag publishing
 - upgrade Enums to use the latest version
 - improve overall logic where possible

### front-end

#### commercial
- updates serialize-javascript from 1.9.1 to 2.1.1
- renames quick-view-controls to controls
- renames controls to actions
- adds controls, row-actions and filters slots

#### contracts
- adds icons
- refactors Form, Index, BaseForm, Card and List components
- adds ContractParties enum
- updates dependencies
- fixes bugs

#### departments
- updates icon and dependencies

#### forms
- routing to the edit page is now done asynchronously

#### hr
- drops Projects component
- updates dependencies
- fixes style for payrolls Index page
- renames `splited` to `split`
- updates namespaces

#### projects
- fixes bugs and namespaces

#### roles
- updates permissions

#### tables
- adds icon
- improves custom slots handling
- exposes slots for both row and global buttons
- splits `scopedSlots` into `actionSlots`, `controlSlots` and `bodySlots`

#### ui
- updates dependencies

### back-end

#### addresses
 - renames `setDefault` permission to `makeDefault`

#### calendar
 - overall refactors and removes `enso:calendar:send-reminders` command from AppServiceProvider. This means that notifications will no longer be sent automatically.

#### cli
 - makes the code DRYer
 - reduces cyclomatic complexity
 - improves writers
 - extracts Cli trait in src/tests
 - overall logic improvement

#### companies
 - refactors company request validator's unique methods into a parameterised one

#### control-panel-api
 - reverts statistics refactor

#### contracts
 - reverts statistics refactor

#### core
 - refactors state builders and adds return types for their methods
    - **`data()` changes to `data(): array` inside the local state builder**
 - adds upgrade command for new roles structure
 - fixes user group conflict exception

#### data-import
 - adds a Finalize job
 - adds in config unknownError key for customizing undetermined errors in rejected summaries
 - makes the User available in custom validators via the `user()` helper
 - shows duration in imports table for both mysql and sqlite
 - fixes template validation message
 - removes deprecated splittingQueue from config
 - renames Policy to DataImport

#### discussions
 - adds DiscussionConflict exception
 - users DI in controllers
 - refactors validators

#### documents
 - adds DocumentConflict exception
 - the `Policy` class was renamed to `Document`

#### dynamic-methods
 - adds contract and services for better managing the creation and binding of methods and relations to models

#### emails
 - removes unused controller and routes ( Create )
 - removes superfluous service ( Mail Manager)
 - removes deprecated publish ( resources/js )

#### enums
 - **renames attributes() in data() to be consistent with the property name**
 - **`$data` becomes typed (`array $data`)**
 - **adds return type for `data()` method  ( `data(): array` )**
 - adds laravel as dependency in composer.json

#### excel
 - adds ExcelExport exception

#### files
 - improves file validation

#### helpers
 - adds tests for InCents and MapsRequestKeys
 - improves logic in InCents, JsonParser, Obj, Decimals

#### forms
 - small refactor and logic improvement

#### helpers
 - improves logic in InCents, JsonParser, Obj, Decimals
 - adds test for InCents
 - optimize imports

#### how-to
 - renames VideoException to Video. It now extends ConflictHttpException

#### hr
 - renames splited to split

#### inventory (**PRIVATE**)
 - refactored dynamic methods to new style

#### localisation
 - refactors unique fields in request validator

#### menus
 - improves logic in Organizer and in TreeBuilder
 - adds a Menu exception that extends ConflictHttpException and encapsulates error messages

#### multitenancy
 - removed from core's dependencies ( becomes optional )
 - fixes enums constant visibility

#### notifications
 - refines broadcast service provider

#### people
 - adds an appellative() helper on Person

#### permissions
 - adds a Permission exception that extends ConflictHttpException and encapsulates error messages

#### products
 - changes cents strategy
 - refactors company relations using the new dynamic methods

#### roles
 - renames permissions
 - refactors controllers structure
 - extracts command logic to service

#### searchable
 - improves Finder.php

#### services
 - improves Finder.php

#### tables
 - **adds new feature that supports Custom Cache Key for table counts**
 - adds optional `name` and `slot` attributes for button template object

#### teams
 - removes unused trait from Team Model


### Upgrade steps:
* within `composer.json` update where necessary:
    - `laravel-enso/calendar` to `1.5.*` ( if using this package )
    - `laravel-enso/cli` to `3.4.*`
    - `laravel-enso/cnp-validator` to `1.3.*` ( if using this package )
    - `laravel-enso/control-panel-api` to `2.4.*`
    - `laravel-enso/core` to `4.7.*`
    - `laravel-enso/dynamic-methods` to `1.1.*` ( if using this package )
    - `laravel-enso/enums` to `1.2.*` ( if using this package )
    - `laravel-enso/excel` to `1.1.*`
    - `laravel-enso/pdf` to `1.1.*`
    - `laravel-enso/ro-addresses` to `3.3.*` ( if using this package )
    - `laravel-enso/versions` to `1.1.*` ( if using this package )
* update in `client/package.json`:
    - "@enso-ui/ui": "2.3.x",
* within `client/src/js/enso.js` update the `import ('../sass/enso.scss');` line to `import '../sass/enso.scss';`
* remove from `composer.json` the following line since it is no longer required:
    `"LaravelEnso\\Cli\\tests\\": "vendor/laravel-enso/cli/tests/"`,
* update your Enso classes imports ( search the whole project for `\app\` and replace with `\App\` )
* if you are implementing our state builder interface or extending our local state builder, make sure to update your `build()` method signature ( `build(): array`)
* upgrade `Enums` accordingly
    - rename `attributes()` method to `data()` where required
    - `$data` becomes a typed property ( ` array $data= [..] ` )
* if using/extending the `LaravelEnso\Documents\App\Policies\Policy` class, update any imports to `LaravelEnso\Documents\App\Policies\Document`
* if using/extending the `LaravelEnso\People\App\Http\Requests\ValidatePersonRequest` class, note that the `uidUnique()` & `emailUnique()` methods have been replaced by the `unique($attribute)` method
* add the following block inside your `phpunit.xml` file:
```
<testsuite name="helpers">
    <directory suffix="Test.php">./vendor/laravel-enso/helpers/tests/units</directory>
</testsuite>
```
* if you wish to continue sending `calendar` reminders, you need to handle this in your apps `App\Console\Kernel.php`
```
protected function schedule(Schedule $schedule)
{
    ...
    $schedule->command('enso:calendar:send-reminders')->everyMinute();
    ...
}
```
* remove from `config/enso/imports.php` the deprecated `splittingQueue` key,
* run `composer update`
* run `yarn upgrade && yarn` in `/client`
* run `php artisan enso:upgrade`
* run `php artisan migrate`
* update telescope assets: `php artisan telescope:publish`
* update the version to 3.8.0 in `config/enso/config.php`

**(optional)**

In order for the local project to be syntactically consistent with our ecosystem you should refactor as follows:
 * use typed properties where necessary
 * replace all `collect()` helpers with the `Collection()` facade
 * refactor closures to the new PHP7.4+ short closure syntax
 * split route files ( eg. https://github.com/laravel-enso/core/tree/master/src/routes )
 * if using `phpinsights`, don't forget to update the config file from `config/insights.php` ( https://github.com/laravel-enso/enso/blob/master/config/insights.php )
 * we have moved the local `User::class` from our Enso app under `App\Models` namespace. From now on, we have decided to keep the models in all of our projects under this namespace for better readability. If you wish to adopt this structure as well, don't forget to update your `config\auth.php` file.
```
'providers' => [
    'users' => [
        'driver' => 'eloquent',
        'model' => App\Models\User::class,
    ],
```
* the local factories and seeders have been updated to use short closures as well. if you wish, you can force publish the updated versions **(&nbsp;careful, this will overwrite your local customisations&nbsp;)** with:
    - `php artisan vendor:publish --force --tag=enso-factories`
    - `php artisan vendor:publish --force --tag=enso-seeders`

* if you wish to take advantage of the new tables feature which allows the use of custom cache keys for counts, your table builders must implement `CustomCountCacheKey()`.
* Regarding namespace was changed, you may need to migrate namespace in polymorphic relation in the database too.

## 3.7.4

This release improves the quality of the back-end code addressing issues revealed by [phpinsights](https://github.com/nunomaduro/) (more info in the back-end section) as well as the usual small updates and fixes.

### front-end

#### calendar
- added support for the spanish language

#### forms
- added in-page preview for PDF files
- fixed small styling issues and updated dependencies

#### forms
- now emits a `template-fetch-error` when there is an error fetching the template from the API

#### products
- added missing measurement-units package dependency

#### tables
- added support for row global actions

### backend-end

All packages were checked with the analitics tool and, where needed, the appropriate fixes and updates where implemented.

Most packages have had updates pertaining to:
- missing constants visibility
- unused variables
- string concatenation vs string templates
- using old school methods such as `get_class` in favor of using `::class`
- inconsistent array indentation
- class fields and methods ordering

and more.

In addition to the code, architecture and style changes, the route files have been broken down into smaller files to make management easier.

Apart from these updates, which are too many to list individually for each package, the packages below have had other additions.

#### cli
- fixed the generated method name used in the table builder stub

#### core
- added the missing doctype to the production tag, which fixes a TinyMCE issue
- the User model deletion is now handled by the `AvoidsDeletionConflicts` trait

#### countries
- added the country code to the model's resource

#### currencies
- fixed the Currency resource
- fixed the seeder for testing cases
- improved the converter so as to use the most recent date as fallback if there is no rate available for a given day
- `laravel-enso/countries` is now a dependency for the package
- the `short_name` attribute was refactored into `code`

#### products
- changed content type for the product part number form input from number to text

#### teams
- the Team model now uses the `AvoidsDeletionConflicts` trait for the delete process
- the `Relations` trait is utilized to be able to support dynamic methods

### Upgrade steps

This is a non breaking upgrade:

* run `composer update`
* run `yarn upgrade && yarn` in `/client`
* update the version to 3.7.4 in `config/enso/config.php`
* if using the `currencies` package with a prior version to `1.4.0`, also run `php artisan enso:upgrade` in order to update the `short_name` table column

## 3.7.3

This is the second to final release before upgrading Enso to PHP7.4.

### front-end

#### bulma
- made available the new InputFilter & EnsoInputFilter components
- made available the new SimpleDateFilter & EnsoSimpleDateFilter components

#### calendar
- updated EnsoCalendar's resizing strategy

#### departments (new)
- a new package for managing departments

#### divider
- updated dependencies to address a security vulnerability

#### erd
- updated dependencies to address a security vulnerability

#### filters
- added two new filter components: InputFilter & SimpleDateFilter as well as their Enso counterparts: EnsoInputFilter & EnsoSimpleDateFilter
- fixed DateFilter's picker width
- date-filter refactor

#### how-to
- fixed the @enso-ui/uploader dependency restriction

#### measurement-units (new)
- a new package for managing measurement units

#### money
- updated dependencies to address a security vulnerability

#### people
- fixed the missing user buttons from person edit/create forms

#### projects (new)
- a new package for managing projects

#### tables
- you can now clear the search and change search mode while loading

#### themes
- updated deps to address mixin-deep security vulnerability
- updated the vue-filter css so that the components can be customized with is-* mod classes

#### uploader
- added the formatBytes.js helper
- fixed the file size reporting sometimes causing an undesired limitation

### back-end

#### core
- added a `enso:storage:reset` command which can be ran after php artisan migrate:fresh to clear the storage (but before seeding)

#### countries
- removed broken relationship
- added currencyCode in the model's resource
- this package is now a dependency of the new `laravel-enso/measurement-units` package

#### cli
- added the TableCache trait to the generated model
- fixed the request validator namespace
- updated the `resources` folder to `client/src/`
- updated the tests

#### departments (new)
- a new package for managing a departments

#### forms
- adds the ability to customize routeParams on edit
- fixed several form template validation error messages

#### measurement-units
- a new package for managing measurement units
- this package is now a dependency of the `laravel-enso/products` package

#### localisation
- added missing translation keys

#### ocr (new)
- new package that can perform optical character recognition for pdf files
- depends on the [OCRmyPDF](https://github.com/jbarlow83/OCRmyPDF) package - you should read its documentation for more information, requirements and limitations

#### products
- extracted measurement unit functionality to a distinct package and updated related code
- removed the `measurement_unit` column from Product and replaces it with `measurement_unit_id`
- added the upgrade `php artisan enso:products:upgrade` console command which will migrate your products table and seed either a default `Piece` measurement unit or can use an optional Enum to seed the measurement units specified by the enum
- added some missing meta attributes within the table template

#### select
- fixed the typeahead trait causing issues when the request did non contain custom parameters
- refactored the search strategy resulting in more concise code
- fixed relation attribute search
- updated the display of the selected options, showing them at the bottom of the option list (previously they were at the top) making it easier to set new options when in multi-select mode

#### services
- refactored the paths and routes structure
- updated the factory and the tests

#### tables
- the exported file name is now translated
- fixed the searching logic when having nested columns (relations) on the main model
- refactored the search strategy resulting in more concise code

### Upgrade steps

This is a non breaking upgrade:

* run `composer update`
* run `yarn upgrade && yarn` in `/client`
* update the version to 3.7.3 in `config/enso/config.php`

If you are not using the `products` package, there is nothing else for you to do.

Otherwise, you should run the products package's upgrade command, considering the following:
- the measurement units functionality was extracted to the `measurement-units` package and `products` now depends on it
- measurement units were stored in the products table's `measurement_units` column, and the values were taken from the `MeasurementUnits` enum
- that column is dropped and replaced with a `measurment_unit_id` column which points to the `measurement_units` table

If you did not customize the enum and were using the defaults, then you can simply run
`php artisan enso:products:upgrade` and the command will handle the necessary changes.

If you had customized/extended the enum, then you should provide the enum as a parameter to the upgrade command, in which case it will be used to seed the new measurment units:

`php artisan enso:products:upgrade --enum=App\\Enums\\MyEnum`

## 3.7.2

The main purpose of this release was to switch from using [tiptap](https://github.com/scrumpy/tiptap) to using [tinyMCE](https://www.tiny.cloud/) for our what-you-see-is-what-you-get editor VueJS component.

Through its dependency chain, after running `yarn upgrade` tiptap was breaking the build.

As a bonus, tinyMCE should be better supported and the VueJS wrapper components for it are slimmer and cleaner.

### front-end

#### wysiwyg
- drops tiptap in favour of tinyMCE (see more below)

#### forms
- updates the wyisiwyg field for the new tinyMCE powered wyisiwyg component

#### calendar
- reverts the resizing strategy

### back-end

#### companies
- within the static `owner` method the company model is resolved from the service container so that if you're extending & binding the package model to a local model, you will obtain the local instance

#### forms
- adds support for tinyMCE customization within the form configuration and the json templates
- fixes form params bug on create which caused the given parameter values to be ignored

#### localisation
- updated a couple of translation keys and values

### Upgrade steps

This is a non breaking upgrade:

* run `composer update`
* run `yarn upgrade && yarn` in `/client`
* update the version to 3.7.2 in `config/enso/config.php`
* update the `config/enso/forms.php` configuration file and add the new key:
```
|--------------------------------------------------------------------------
| TinyMCE Api Key
|--------------------------------------------------------------------------
| If you're using the wysiwyg field you need to get a free api key from
| https://www.tiny.cloud/get-tiny/ first.
|
*/

'tinyMCEApiKey' => env('TINY_MCE_API_KEY', null),
```

If you were not using the `wysiwyg` component, there is nothing else for you to do.

If you are using it, you will need to create an account on https://www.tiny.cloud/ ,
get an API key and add your application domains.

After obtaining your API key, add it to your `.env` file:
```
TINY_MCE_API_KEY=my-api-key
```

## 3.7.1

### front-end

#### calendar
- fixed request filter date format

#### filters
- fixes `fill` method for filter state
- limits width for picker inputs in date filter

#### tables
- improves global button actions handling

#### ui
- small changes to the AppUpdate messages; removed the version check when updating
- missing icon import fix

### back-end

#### companies
- added `Company::owner()` static helper method which returns the application owner company, based on the configured id (`config('enso.config.ownerCompanyId')` - more information below

#### core
- changed the AppUpdated notification tooltip message
- added `ownerCompanyId` key in `config.php`
- updated the `config.php` configuration, so that the values that make sense are read from the `.env` file if they provided
- cleanup of some deprecated image files

#### currencies
- fixes exchange fetcher service

#### forms
- fixed setting the route params for create
- added support for `pivotParams` & `customParams` meta properties for select

#### helpers
- fixed `filled` getter on `Obj` when value is an instance of `Collection`

#### localisation
- updated/added a few translation keys and values

#### menus
- marked the computed icon not exportable in table thus fixing a table export issue

#### roles
- fixes role table to show users without default menu
- fixes config writer for users without role

### deprecated

#### examples
- the package is being deprecated and will no longer be maintained
- for new projects, the relevant functionality (sample data for the dashboard charts) has been moved locally within Enso
- for existing projects that may still use the package, they may continue using it

### Upgrade steps

This is a non breaking upgrade:
- run `composer update`
- run `yarn upgrade && yarn` in `/client`

### Company::owner()

The newly added method addresses the need to identify the Application's client or owner. Internally, we've handled this in various ways and, with this small update, we mean to provide an unified, consistent approach.

Since it makes sense that the Company model from the Companies package may be extended either in other packages or locally, the method's resulted class is resolved from the container.

Thus, if required, you can bind your desired/local implementation to the `LaravelEnso\Companies\app\Models\Company` class in the service provider.

You may set the application owner's company id within the main Enso configuration file (`enso.config.ownerCompanyId`).


## 3.7.0

The major purpose of this release is three fold:
* the switch to VueCli 4 which allows using the latest official VueJS tooling and should be more future-proof
* the date handling flow was simplified: we now expect that the front-end will send the date in the database's date format (usually `Y-m-d` or `Y-m-d H:i:s`) and on the back-end, all dates should be cast to Carbon\Carbon.
* the back-end packages were updated to require PHP 7.3+

### front-end

#### accessories
- default value for Documents.vue's disableUpload was fixed causing users to not be able to upload files

#### calendar
- added Event recurrency support
- small fixes and under the hood refactor
- import of VueCal language packs for the Enso supported languages which fixed translation issue

#### companies
- fixed small bug when assigning a person to the company, which caused the person to not be listed as assigned

#### confirmation
- fixed small styling issue with the control's position

#### currencies
- added filters on the index page
- for the currency display, symbols are used instead of icons

#### datepicker
- default date format was updated from `'d-m-Y'` to `'Y-m-d'`
- `alt-format` & `alt-input` parameter usage was fixed

#### filters
- DateFilter now has a `direction` parameter & control: you can now choose to filter from past & future presets
- DateFilter also has a new `forward` boolean parameter which makes the component to start by default with the
future presets
- under the hood date format handling has been improved

#### forms
- fixed the `alt-input` & `alt-format` handling for the date field
- instead of a single `actions` slot, the form now has a two `actions-left` & `actions-right` slots. This is a breaking change - see the upgrade steps

#### products
- various small css fixes

#### select
- making another request when the last request is still in progress will trigger the existing request's cancellation
- fixed bug when using the select in Object mode
- improved serverSide checking strategy
- the CoreSelect's `value` parameter is now required

#### tables
- fixed issue with unneeded scrollbars appearing under some circumstances
- small cleanup

#### themes
- theme files were renamed due to switching to VueCli and using the style loader webpack plugin
- Bulma version was bumped to ^0.8.0
- button sizes are customized to appear smaller than the new Bulma default (and slightly smaller than the old default)

#### ui
- the media resources that belonged to the UI (such as notification image SVGs, some logos) were moved to the ui package and are copied on build
- a new component is available in the navbar and being used to notify the currently
logged in users whenever a new application update has been deployed
- small changes made due to VueCli upgrade (routes, styles, themes)
- other small fixes

### back-end

#### activity-log
- updated date parsing due to filters changes

#### avatar
- added support for gif files

#### calendar
- recurring events are now supported
- various bugs were fixed
- updated the tests

#### companies
- updated message when setting/updating an assigned person/mandatary

#### countries (new)
- functionality derives from 'addresses` which now is now better encapsulated

#### core
- some of the resources used during the VueCli build process have been moved to this package, namely:
    - stubs for the index page
    - images used in the emails
- a new command (`php artisan enso:announce-app-update`)and logic has been implemented that can be used to notify currently logged in users that a new application version has been deplyed
- the older, deprecated upgrade commands where purged
- improved local state handling (breaking change)
- added upgrade commands for calendar, countries & tutorials
- the themes' configuration was updated

#### currencies
- created a Converter service which can convert from one currency to another, at a given date
- refactored fixer currency API
- fixed exchange rate validation and more
- fixed config API link
- updated date parsing due to datepicker changes
- added seeders for 17 currencies
- added `exchange_rates` date index
- various under the hood improvements
- updated the tests

#### enums
- updated PHP dependency to 7.3+

#### excel
- updated PHP dependency to 7.3+

#### files
- updated date parsing as required for latest filters usage
- fixed invalidMimeType exception message

#### forms
- updated date parsing for latest datepicker usage
- updated the config: the previous `dateFormat` parameter is now named `altDateFormat` (breaking change)
- fixed route generation in Builder
- updated the tests

#### helpers
- the `DateAttributes` trait was removed as a consequence of the new date handling flow (breaking change)

#### people
- updated date parsing as required for latest filters usage

#### permissions
- added menu related check when deleting permission

#### rememberable
- fixed caching bug when choosing to cache 'forever'

#### tables
- updated date filtering strategy which resulted in much simpler and robust code
- fixed default sort issue
- fixed rawTotal computation issue for empty tables
- fixed bug when exporting nested columns

#### tutorials
- the `show` route was renamed to `load`
- fixed small form bug

#### versions
- updated PHP dependency to 7.3+

### Upgrade steps

Before getting into the actual upgrade steps, an overview of the changes is useful.

When switching from Laravel Mix to VueCli a few things happen:
- the front-end resources location will change from `resources/js` to `client/src/js`
- the front-end dependencies location will change from `node_modules` to `client/node_modules`
- the `package.json` configuration file location will change from project root to `client`
- the front-end patches location will change from `patches` to `client/patches`
- when installing dependencies using Yarn, building or serving the front-end, you will need to `cd` into the client folder first.
- instead of using Laravel Mix's `webpack.mix.js` file to configure the build, we will be using VueCli's `vue.config.js`
- we can still use Valet to serve the back-end but we must use `yarn serve` to serve the front-end for
hot module replacement

#### VueCli upgrade related steps
- copy the `client` folder from the Enso repo into your project root
- add any (package) aliases you had previously added to the `webpack.mix.js` file into:
    - the `settings.import-resolve.alias.map` section of the `client/.eslintrc.js` file
    - the `configureWebpack.resolve.alias` section of the `client/vue.config.js` file
- update/replace your project root `.eslintrc.js` with the contents from `client/.eslintrc.js` and correct the aliases paths
- if you had customized the `.babelrc` file, move those customizations to the `client/.babelrc` file, and remove the root file
- move your patches from `patches` to `client/patches`
- move any local dependencies you had added to the `package.json` to the `client/package.json` file
- move any additions from the `resources/js/app.js` file to the `client/src/js/app.js`
- move any additions from the `resources/js/localState.js ` file to the `client/src/js/localState.js `
- move any additions from the `resources/js/router.js ` file to the `client/src/js/router.js `
- move your local components, pages, routes & store from `resources/js` to `client/src/js`
- once you have moved your js files, you may delete the `resources/js` folder
- if you have any local image resources in `resources/images` you can create a `client/src/images` folder and move them there. Afterwards, you should add a configuration object to the CopyPlugin section from `vue.config.js` so that the images are copied on build.

    You may then delete the `resources/images` folder (the image files provided with Enso, such as the ones in the `emails` and `corners` have been extracted to their respective packages)
- move any additions from within the `resources/sass` files to the `client/src/sass` files
- once you've moved everything, the `resources` folder should look like on the Enso repo [here](https://github.com/laravel-enso/enso/tree/master/resources)

- remove the `webpack.mix.js` file
- update `.gitignore` using Enso's as example and double check `client/.gitignore`
- within `composer.json` update:
    - `laravel-enso/core` to `4.6.*`
    - `laravel-enso/calendar` to `1.4.*` (if using the calendar package)
- run `composer update` in the project root to update the back-end packages
- cd into the `client` folder and run `yarn` to install the front-end packages
- make a copy of the `client/.env.example` file, name it `.env`, then edit it an set the url you're currently using with Valet, for your project
- update the themes' configuration (`config/enso/themes`) to:
```php
return [
    'light' => 'light',
    'dark' => 'dark',
    'light-rtl' => 'light-rtl',
    'dark-rtl' => 'dark-rtl',
];
```

#### Enso upgrade related steps:
- search for any `DateAttributes` usages, remove the import and any date setters you might have added
- when refactoring date attributes, you may use this [commit](https://github.com/laravel-enso/people/commit/15ea16132957e3ce1bea9b1066fdb3e4f079e79e) as an example
- search and replace the `LaravelEnso\Addresses\app\Models\Country;` namespace with `LaravelEnso\Countries\app\Models\Country;`
- where using the `actions` slot within forms, replace the `actions` slot with `actions-left` and/or `actions-right` slots as required
- the local state implementation class should be bound in the service container to the `LaravelEnso\Core\app\Services\LocalState`
- publish the updated `AddressFactory.php`:
```
php artisan vendor:publish --tag=addresses-factory --force
```
- publish the updated `CountrySeeder.php`
```
php artisan vendor:publish --tag=countries-seeder --force
```
- if using the Calendar, also:
    - publish the calendar factories
    ```
    php artisan vendor:publish --tag=calendar-factories --force
    ```
    - add the calendar test suite to `phpunit.xml`:
    ```xml
        <testsuite name="calendar">
            <directory suffix="Test.php">./vendor/laravel-enso/calendar/tests</directory>
        </testsuite>
    ```
    - add the following namespace `"LaravelEnso\\Calendar\\tests\\features\\": "vendor/laravel-enso/calendar/tests/features/",` to `composer.json`'s `autoload-dev.psr-4`
- in `config/enso/config.php` increment the version to 3.7.0
- in `config/enso/forms.php` update the `dateFormat` key to `altDateFormat`
- cd into the `client` folder and serve the front-end with `yarn serve` or build it with `yarn build`
- (optional) a new feature allows you to notify your currently logged in users that a new application update/version was deployed.

    To use it, update your live deployment process and after the deploy is done, add a hook that calls `php artisan enso:announce-app-update`.
    The logged in users will get a toaster message as a well a pulsing notification control in the navbar, which, when clicked, will reload the page.

    Note that for the user to be notified, the current in-page version must be different from the released version, so don't forget to update the `enso.config.version` value.

    Reloading helps avoid js errors related to the lazy loading of the front-end assets as well as any mismatches between the stale front-end and the updated back-end API.

    The page reload is not done automatically for a better user experience as well as to give users the chance to save their work.

#### Serving the assets

Serving the assets has changed from running `yarn run hot` to cd-ing into the
`client` folder and running `yarn serve`.

No other steps are necessary if you are serving the back-end API as before, for example with Valet.

Alternatively, if you don't want to use Valet, you may run `php artisan serve` and then point to the back-end URL, within the `client/.env` config.

#### Building the assets

Building the assets has changed from running `yarn run prod` to cd-ing into the
`client` folder and running `yarn build`.

While the command is different, the resulted build is, for all practical purposes, identical to the one resulted when using Laravel Mix.

#### Deploying in production

To deploy the build you should follow the same flow as before.

IF within your workflow you are also building the front-end, you should update your scripts so as to take into the account the `client` folder (see above).

## 3.6.1

### front-end

#### activity log
- keepAlive was removed form the index page

#### calendar
- as the package is no longer included in the UI package, if you want to continue using it, it should be manually installed
- previously, the calendar was more of a stub package with little functionality, now it has been rewritten and updated, with features such as:
    - creating and managing local calendars

#### emails
- is a new package that can be used to compose emails for bulk sending (within the application)

#### files
- keepAlive was removed form the index page

#### filters
- fixed a bug in for the interval filters' computed value

#### products
- small cleanup

#### switch
- fixed readonly & disabled state

#### tables
- the 'Totals' footer is now collapsible, similar to the other columns

#### typeahead
- css styling was updated thus fixing some scrollbar issues and sub components sizing

#### ui
- various small changes

### back-end

#### activity log
- small refactor
- the Events list now has better, user friendly labels

#### addresses
- the `Country` model now uses Rememberable (caching)
- the Addresses factory should be force published as it has been updated - this now fixes
the tests which appeared to randomly fail

#### avatars
- the uploaded avatar now has the `created_by` attribute properly set

#### cli
- fixed page tiles for create, edit, show routes

#### companies
- the `Active` status is now selected by default in the form when creating a new company

#### control panel
- date handling was refactored

#### control panel api
- refactored the statistics building flow

#### core
- the `Calendar` package was removed as an implicit dependency - if required add it manually using composer
- fixed the User seeder
- generates now the broadcast private channel name dynamically, suited for cases where the user is under a custom namespace

#### currencies (new)
- is a package that can be used to manage currencies and exchange rates
- various small changes and improvements
- improved request validation
- added [Fixer Currency](https://fixer.io) API integration so the current exchange rates can be automatically retrieved for your defined currencies

#### cli
- page titles for edit, create, show where fixed
- various small changes and improvements

#### data export
- the authenticated user is now passed in the `ExcelExport` service so that the `created_by` flag can be accurately set for the generated files
- the computation for the sheet limit has been fixed

#### data import
- fixes setting the `created_by` attribute for the rejected file

#### emails (new)
- various small changes

#### files
- the `File` model's `between` scope now includes the limits of the given interval whereas in the past they where excluded
- the `Files` service's  `attach` method should also receive a `$user` model so we can properly set
the `created_by` attribute on the model
- `FilePolicy`'s `ownsFile` method visibility what changed from private to protected so it can be overwritten
if required

#### forms
- updated tests to use the configured user model

#### helpers
- updated the `InCents` trait to handle `Pivot` models
- fixed the event name in the `ActiveState` trait (typo)
- enhanced the date parsing strategy for the `DateAttributes` trait in that if the date cannot be parsed
using the available format(s), `Carbon::parse` will be used as fallback

#### notifications
- generates now the broadcast private channel name dynamically, suited for cases where the user is under a custom namespace

#### products
- the product-supplier relationship has been enhanced with the use of Pivot model class for the pivot
- the supplier prices are now saved 'in cents' through the use of the `InCents` trait

#### rememberable
- the package has been rewritten for better code performance, readability & maintainability
- in addition to the existing Cache mechanism, a new Volatile transparent layer is used by default, which uses an in-memory cache (which is available during the request).

#### select
- a new `TypeaheadBuilder` trait has been added to the package, which acts like a shim between the typeahead front-end and the Options backend so we can have select-like ease of use when using typeaheads

#### tables
- various small changes, bug fixes and improvements
- a `DynamicTemplate` contract & mechanisms  are now available that address a possible security issue when caching templates and having different templates and data for different users
- enhanced interval filter handling
- updated tests to use the configured user model
- the exported file now has the `created_by` attribute properly set

#### teams
- removed deprecated loggable properties from the model

### Upgrade steps

- `composer update`
- `yarn upgrade && yarn`
- the Addresses factory should be force published (pay attention if you've customized it):
`php artisan vendor:publish --tag=addresses-factory --force`
- update your User seeder or force publish the Core seeders (pay attention if you've customized them):
`php artisan vendor:publish --tag=core-seeders --force`
- update the Enso version within your config file to reflect the 3.6.1 version
- if you want to install the calendar package:
    - `composer require laravel-enso/calendar:1.3.x`, then add
    - `yarn add @enso-ui/calendar@1.2.x`
    - read [docs](https://docs.laravel-enso.com/backend/calendar.html#installation)
- `php artisan enso:upgrade`
- `php artisan migrate`

For the next release we aim to move to Vue Cli from using Laravel mix.

## 3.6.0

### front-end

#### accessories
- adds a `canAccess`a check in documents to avoid an error
- fixes the uploader import in documents

#### activity-log
- major refactor for the new BE version, backward incompatible.

#### charts
- adds `Chart` to exports

#### datepicker
- adds support for `altInput` & `altFormat`

#### filters
- updates `date-filter` interval logic. Previously, "today" generated an interval between today@00:00:00 (AM) and tomorrow@00:00:00 (AM). Now the interval is between today@00:00:00 and today@23:59:59. The same principle applies for the other intervals.
- all the filters had the `title` property renamed to `name` (was causing unwanted native tooltip)

#### select
- adds `axios` request cancelling on concurrent requests
- fixes a bug on handling the value when operating in `objects` mode
- improves serverSide check strategy
- fixes bug where an error was thrown when using w/o server side

#### tables
- refactored for the new v3.0.0 BE

#### switch
- fixes disable and readonly states

### back-end

#### activity-log
- rebuilt from scratch
- registration of events is made in `LoggerServiceProvider'
- all registered / logged events use Laravel native Model events and Observers
- allows any number of custom events to be registered with models by extending the existing structures
- now the messages are properly translated
- for multi part events messages can be strings or arrays, (helps localisation)
- added a default `UpdatedActiveState` event
- documentation will be updated soon
- adds tests

#### addresses
- fixes test that was sometimes causing problems
- adds a `label()` helper to the `Address` model
- provides address `label` customization by config

#### companies
- adds unique index for `fiscal_code` and `reg_com_nr`
- consolidates the two request validators for `Company` in one `ValidateCompanyRequest`
- upgrades the table for v3.0.0
- when creating a company the active status is preselected
- fax and bank were removed from the index table

#### core
- consolidates the two request validators for `UserGroup` in one `ValidateUserGroupReques`
- upgrades the table for v3.0.0
- adds the new `dateTimeFormat` in config and in the `AppState` builder
- adds the `Activatable` contract on the `User` model

#### data-import
- adds an `Authenticates` contract that can be used by importer classes when the user that performs the import needs to be authenticated
- fixes a bug occuring when generating the rejected file, which caused some validation errors to not be reported

#### excel (new)
- provides an `ExportsExcel` contract and the `ExcelExport` service that makes excel exports an easy task
- package was added to the base Enso project

### pdf
- package was added to the base Enso project

#### forms
- adds meta support for select's `objects` property
- fixes a bug when manually set values were transformed by the builder for the selects operating in 'object' mode
- improves `needsValidation()` logic

#### helpers
- adds the `Activatable` contract
- changes the `ActiveState` trait by renaming:
    - getter `isDisabled()` => `isInactive()`
    - helper `disable()` => `deactivate()`
    - scope `disabled()` => `inactive()`
- fixes an edge case bug on `InCents`

#### files
- fixes `FilePolicy`

#### localisation
- consolidates the two request validators for `Language` in one `ValidateLanguageRequest`
- upgrades the table for v3.0.0
- adds the `Activatable` contract on `Language` model

#### menus
- consolidates the two request validators for `Menu` in one `ValidateMenuRequest`
- upgrades the table for v3.0.0

#### people
- consolidates the two request validators for `Person` in one `ValidatePersonRequest`
- upgrades the table for v3.0.0

#### permissions
- consolidates the two request validators for `Permission` in one `ValidatePermissionRequest`
- upgrades the table for v3.0.0

#### roles
- consolidates the two request validators for `Role` in one `ValidateRoleRequest`
- upgrades the table for v3.0.0

#### tables
- the package was completely refactored
- the table builder class now has to implement a `Table` contract instead of extending a service class
- adds a series of contracts besides `Table`:
    - `AuthenticatesOnExport` => should be used for tables where the logged user is needed for restricting visible rows or any other purpose. The exporter will make sure that the user who requested the export will be authenticated before any queries are performed
    - `CustomFilter` => should be used for tables when custom filter logic is needed via `params`. Will make sure that the correct count is displayed when custom filters are applied
    - `RawTotal` => should be used with tables where the total cannot be computed simply by adding up column values (e.g. `sum(price * quantity))
    - `Filter` => can be used to register local filters
    - `ComputesColumns` => can be used to register local computors
- improves exceptions
- adds template caching, configurable by global config or per table. Comes with a `php artisan enso:tables:clear` command that should be used on production when opting for cacheing templates
- renamed `cache` to `countCache`. Can now be set globally in the config. The builder will notify the dev if certain models are missing the `TableCache` trait
- makes the `buttons` attribute mandatory in templates
- date interval filters object must now contain the `dateFormat` prop representing the FE format of the date. If the dateFormat prop is null, the `config('enso.config.dateFormat')` will be used
- `dbDateFormat` was removed
- improves the strategy for auto-detecting the `model` property. The camel case of the model class short name is now used
- determines the table's `name` property (if not provided in the template) by pluralising the `model` property (see above)
- the notification channels should be present in config `['mail', 'broadcast', 'database']
- all tests were refined

#### tutorials
- consolidates the two request validators for tutorial in one `ValidateTutorialRequest`
- upgrades the table for v3.0.0
- adds `TableCache` on the `Tutorial` model

### Upgrade Steps

- update `composer.json` dependencies to:
    - "laravel-enso/cli": "3.3.*"
    - "laravel-enso/core": "4.5.*"
    - "laravel-enso/pdf": "1.0.*"
    - "laravel-enso/excel": "1.0.*"
- add in `composer.json` => `autoload-dev.psr-4` section:
    - "LaravelEnso\\Cli\\tests\\": "vendor/laravel-enso/cli/tests/"
    - "LaravelEnso\\Tables\\Tests\\": "vendor/laravel-enso/tables/tests/"
- update `package.json` dependencies to:
    - "@enso-ui/accessories": "2.1.x"
    - "@enso-ui/bulma": "2.1.x"
    - "@enso-ui/directives": "1.0.x"
    - "@enso-ui/mixins": "1.0.x"
    - "@enso-ui/tables": "1.2.x"
    - "@enso-ui/themes": "1.0.x"
    - "@enso-ui/transitions": "1.0.x"
    - "@enso-ui/ui": "2.1.x"

- remove from `package.json`
    - "@enso-ui/filters": "^1.1.1"
    - "@enso-ui/forms": "~1.2.0"
    - "@enso-ui/select": "~1.1.1"

- run `composer update && yarn && yarn upgrade && yarn"
- run `php artisan enso:upgrade`

- add in phpunit.xml the test suite for activity-log
```xml
<testsuite name="activity-log">
    <directory suffix="Test.php">./vendor/laravel-enso/activity-log/tests/units</directory>
</testsuite>
```
- add in `config/enso/config.php` the `dateTimeFormat` key

#### activity-log
- truncate the `activity_logs` table. Or if required, you can manually migrate the old data to the new format
- publish the `LoggerServiceProvider` and configure it using the provider from this repo as an example: `php artisan vendor:publish --tag=activity-log-provider`
- update the UserSeeder ( if necessary ) so that it is compatible with the new `ActivityLog` structure

#### addresses
- add the to the addresses config file the `label` key

#### data-import
- add the new `Authenticates` contract to all imports that need the authenticated user

#### filters
- replace the `title` prop with `name` for all the usage instances of the following filters:
    - `BooleanFilter`,
    - `CoreSelectFilter`,
    - `EnsoFilter`,
    - `EnsoDateFilter`,
    - `DateFilter`,
    - `DateIntervalFilter`,
    - `EnsoSelectFilter`,
    - `IntervalFilter`,
    - `SelectFilter`
    - `VueFilter` .

    To do this you can search the whole resources folder for `title="`. Make sure you only replace the prop for filters and not other components
- make sure that the change in `date-filter` (described above at the front-end > filters section) does not impact your local use cases
- whenever using date-filters with tables, remove `dbDateFormat` and make sure `dateFormat` is present in the interval object, so the back-end knows it's a date interval. `dateFormat` should reflect the ui date format. If left null, the backend will consider `config('enso.config.dateFormat')`.

#### helpers
- make sure that you replace `isDisabled()` & `disable()` helpers usage with `isInactive()` & `deactivate()` and `disabled()` scope with `inactive()`

#### request validators
- most of the `ValidateModelStore` / `ValidateModelUpdate` request validators were consolidated into one `ValidateModelRequest` (see the changelog). Check all local classes that are extending Enso request validators and make sure they extend the right class.

#### tables
- remove the usage of the `Datatable` trait as it no longer exists. You may search for `use LaravelEnso\Tables\app\Traits\Datatable;` and remove any traces;
- refactor all the table builders to implement the new `Table` contract and expose the required `query()` and `templatePath()` methods. You can follow as example the refactor of the [permissions table](https://github.com/laravel-enso/permissions/commit/707255e3a95a6e8fd87b581db689dfb623449ed5#diff-04ef87d5f506cd5a1ed3d19c5fe0c96b)
- the `protected $templatePath` property has become `protected const TemplatePath`;
- if you have extended any of the core tables in your local project make sure to take into account the changes
- add in the tables.php config file the cache key and update (if required) the notifications value' => `['email', 'broadcast', 'database']`
- add in the tables.php config file under the export key => ``sheetLimit => 1000000``
- where used in templates, rename `count` with `countCache` or set it to `true` globally in the config
- where missing, add the `buttons` property in all templates  (empty array)
- see the above `filters` mentions regarding `dbDateFormat`
- add the `AuthenticatesOnExport` contract on tableBuilders that need the authenticated user on exports

## 3.5.0

### front-end

We've created individual packages for resources that map on their back-end siblings for:
- calendar
- files
- data-import
- activity-log
- people
- companies
- teams
- roles
- permissions
- menus
- localisation
- tutorials
- how-to

This allows much easier customisation...

#### switch
- fixes not clickable bug on IOS

#### tables
- cleans up vResponsive
- fixes file download on default download button

### back-end

#### cli
- fixes menu creation w/o model bug
- updates table template stub
- updates form builder stub to use `static` vs `self`
- updates stubs for the new aliases in enso-ui 2.x

#### companies
- makes `status` required in form validator
- fixes person form in edit mode, the user field is now readonly

#### core
- adds an upgrade for the new data-import

#### data-import
- refactors, cleans & increases accuracy for the progress tracking strategy

#### forms
- exposes `sectionVisibility` & `tabVisiblity` helpers by making them public
- fixes `unknownMetaAttributes()` validation error reporting

#### helpers
- fixes inCents when having null cent attributes
- adds `CarsadesMorphMap` trait. You can use this in combination with Laravel's `Relation::morphMap()` and have a single alias for all children classes. The convention is to use the singular camel case name of the model's table

#### rememberable
- refactored `self` vs `static` in model retrieving

#### tables
- fixes `cents` flag appeared as true when no cent columns defined bug

### Upgrade Steps

- update in `package.json` the following
    - "@enso-ui/accessories": "~2.0.0",
    - "@enso-ui/bulma": "~2.0.0",
    - "@enso-ui/directives": "~1.0.1",
    - "@enso-ui/filters": "^1.1.1",
    - "@enso-ui/mixins": "~1.0.0",
    - "@enso-ui/select": "~1.1.1",
    - "@enso-ui/themes": "~1.0.0",
    - "@enso-ui/transitions": "~1.0.1",
    - "@enso-ui/ui": "~2.0.0",
- replace in `webpack.mix.js`

```js
'@core-routes': `${__dirname}/node_modules/@enso-ui/ui/src/bulma/routes`,
'@core-pages': `${__dirname}/node_modules/@enso-ui/ui/src/bulma/pages`,
'@core-middleware': `${__dirname}/node_modules/@enso-ui/ui/src/middleware`,
'@core-modules': `${__dirname}/node_modules/@enso-ui/ui/src/modules`,
```

with

```js
'@core': `${__dirname}/node_modules/@enso-ui/ui/src`,
```

- search and replace:
    - `@core-modules` => `@core/modules`
    - `@core-pages` => `@core/bulma/pages`
    - `@core-middleware` => `@core/middleware`
    - `@core-modules` => `@core/modules`
- update in `router.js`:
    - add `import routes from '@core/bulma/routes';`
    - remove `const routes = routeImporter(require.context('@core-routes', false, /.*\.js$/));`
- run `yarn upgrade`
- update your front-end patches if the case requires
- run `yarn` (to apply the patches)
- run `composer update`
- run `php artisan enso:upgrade`

Enjoy!

## 3.4.0

### front-end

#### accessories
- adds permission checks for various document operations

#### filters
- cascades enso select event handlers in select filter
- adds v-model to date filter, with value required
- adds a `title` prop to date-filter
- fixes tooltip in date-filter
- adds watcher for `value` prop in date-filter
- fixes horizontal padding in vue-filter

#### forms
- allows passing `params` in select fields
- avoids scrollIntoView erorrs (eg when using hidden fields)

#### select
- adds watcher for `source`
- no longer fetches on click when the component is readonly / disabled
- locks selection when params / pivot-params / custom-params are changed until the new list of options is fetched
- removes `disable-filtering` prop
- disables front end filtering when using server-side

#### tables
- improves vResponsive directive
- refactors dtRowId
- adds a `FilterState` helper component
- renames bulma `Controls` component names
- minor visual refactor

#### typeahead
- adds automatic route translation in enso-typeahead
- cascades clear

#### ui
- the `route` helper is no longer defined as global and must now be injected in every component
- fixes menu label padding
- improves tag group template in search, adds horizontal scrolling
- fixes checkbox alignment in checkbox manager
- fixes params in dataimport index template

### back-end

#### addresses
- removed superfluous validation
- removes address observer
- add laravel-enso/enums
- improves form extending, removes formTemplate from config
- adds lat and long fields in form, with custom validation rules
- renames DefaultAddress controller to SetDefault
- improves scopeFor to work with morphMap
- removes deprecated Addresses trait
- refactors exceptions

#### avatars
- removes redundant method call in default avatar
- upgrades laravolt/avatars to 3.0

#### calendars
- adds laravel-enso/enums
- adds enums service provider for registering calendars

#### charts
- small refactor

#### cli
- adds a package option. Now you can generate whole structure boilerplates directly in your `vendor/my-vendor/my-package` folder
- adds session saving. You can now configure a structure, exit (or encounter an error :P) then come back and continue from where you left
- adds unit tests
- adds laravel-enso/enums

#### comments
- removed superfluous validation
- small refactor

#### companies
- implements dependency injection in controllers
- adds rememberable, avoids deletion conflicts and relations traits to the company model
- adds laravel-enso/enums
- improves form for easier customization
- adds `fiscal_code`, `reg_com_nr` and `status` fields in table migration
- adds `CompanyStatuses` enum
- adds a `EnumServiceProvider`
- removes `companies.php` config file
- removes default restrictions in Options controller
- adds fiscal_code to $queryAttributes in Options
- refactors exceptions

#### core
- adds laravel-enso/enums
- adds `EnumServiceProvider`
- fixes email unique validation in user form validation
- removes duplicate trait use in UserGroup
- adds rememberable on UserGroup
- adds rememberable, avoids deletion conflicts and relations traits to User
- improves user and group form for easier customization
- removes versionings as a requirement
- updates `Upgrade` command for 3.4.0

#### data-export
- adds a chunk option in config for setting the default value
- updates policies: view, share, destroy
- upgrades box/spout to 3.0
- implements the new AuthorizesFileAccess

#### data-import
- small refactor
- updates contracts (beforehook, importable, afterhook) to receive the authenticated user as well
- adds laravel-enso/enums
- implements AuthorizesFileAccess contract
- updates policies: view, share, destroy
- upgrades box/spout to 3.0
- refactors exceptions

#### discussions
- small refactor

#### documents
- removed superfluous validation
- updates policies: view, share, destroy
- implements AuthorizesFileAccess

#### dynamic-methods (new)
- a set of traits that allow adding methods / relations / mutators / accessors in models from a local service provider

#### enums (new)
- Enso Enum was moved from laravel-enso/helpers in itw own package
- has an EnumServiceProvider that allows registering enums that are sent by the app state builder to the front-end. The provider can be extended in any package or locally

#### files
- greatly improves the authorizan strategy
- adds AuthorizesFileAccess contract
- adds an UploadPolicy for view, share and destroy
- refactors exceptions

#### forms
- removes deprecated `allow-filtering` option from meta
- adds `params` to meta for select fields
- allows use of nested attributes
- refactors exceptions

#### helpers
- adds an optional precision for all methods in Decimals
- adds floor and ceil to Decimals
- fixes an edge case bug in Obj's filled method
- adds DatabaseSeederProgress and SeederProgress traits that allow displaying a progress bar in the seed process
- updates InCents to do floor on converting in cents
- removes Enum (now lies in its own package)

#### how-to
- small general refactor
- refactors exceptions

#### image-transformer
- refactors exceptions

#### io
- adds laravel-enso/enums

#### localisation
- refactors the `localisation` key to `language`
- renamed form & table (builders & templates)
- improves form for easier customization
- refactors exceptions

#### logs
- refactors exceptions

#### menus
- small refactor
- improves form for easier customization

#### notifications
- removes unused vars in notification

#### people
- improves form for easier customization
- adds AvoidsDeletionConflicts, Relations, Rememberable on Person
- adds laravel-enso/enums
- adds EnumServiceProvider
- adds bank and bank_account to the table's migration
- adds uid to $queryAttributes in Option
- removes people.php config file

#### permissions
- small refactor
- improves form for easier customization

#### rememberable
- cacheGet($id) now return null if the model does not exist in the database

#### roles
- adds rememberable on Role
- adds laravel-enso/enums
- improves form for easier customization
- refactors exceptions

#### searchable
- casts labels sent to the front-end as strings
- refactors Finder.php
- improves the logic in Search.php

#### select
- refactors the option builder

#### tables
- small refactor & cleanup of redundant logic
- refactores filters
- dtRowId is now configurable and defaults to "id"
- the box/spout dependency was upgraded to the v3 version
- adds/uses `laravel-enso/enums`
- now uses the Laravel 6 Arr class instead of the global helpers
- adds `model` prop in template for customizing the model
- refactors exceptions

#### track-who
- improves resources logic
- refactors auth helper into facade
- fixes updatedByTest

#### teams
- team now uses rememberable

#### tutorials
- small refactor
- improvements to form customization
- adds/uses `laravel-enso/enums`

#### versions (new)
- alternative package to versioning where the version is kept on the model vs using a separate table

#### versioning
- improves flow, optimizes queries, fixes N+1 problem
- addresses scenario where N+1 queries were being made by using $with
- renames versioning table to precede all other model migrations

### Upgrade steps

#### Local project

- update in composer.json:
    - require
        - "laravel-enso/control-panel-api": "2.3.*", // optional, if you are using it
        - "laravel-enso/core": "4.4.*",
        - "laravel-enso/enums" "1.1.*",
    - require-dev
        - "codedungeon/phpunit-result-printer": "^0.26.0",
        - "facade/ignition": "^1.4",
        - "nunomaduro/collision": "^3.0",
        - "phpunit/phpunit": "^8.0"
- update in package.json
    - "@enso-ui/accessories": "~1.1.0",
    - "@enso-ui/bulma": "~1.2.0",
    - "@enso-ui/forms": "~1.2.0",
    - "@enso-ui/select": "~1.1.0",
    - "@enso-ui/tables": "~1.1.0",
    - "@enso-ui/ui": "~1.5.0",
- rename `structuremanager` test suite to `cli` in phpunit.xml
- remove from the local `User` model the `Addresses` & `Documents` traits
- update the `CompanyFactory` with the one from the github repo (of course, retain any local additions if necessary)
- update `enso/exports.php`, `enso/tables.php`, `laravolt/avatar.php` config files with the ones from the github repo
- delete the `enso/people.php` & `enso/companies.php` deprecated configs
- make sure to refactor any customisation to the people / companies forms or tables using dependency injection / binding in your `AppServiceProvider`. The old customization mechanisms which were using configs have been removed.
- search and replace `LaravelEnso\Helpers\app\Classes\Enum` => `LaravelEnso\Enums\app\Services\Enum`
- either refactor all table builders and remove the `dtRowId` alias for the id, or update your local table templates and add `"dtRowId": "dtRowId"`
- make sure you inject `route` in all the VueJS components where the helper is used. Search for "route()" in your resources folder and refactor
- refactor any customizations to documents, uploads, imports, exports to make use of the `AuthorizesFileAccess` contract
- update all importers and classes implementing the `BeforeHook`, `Importable` and `AfterHook` contracts, as the `before`, `run` and `after` method signatures have changed
and a and `$user` parameter was added
- add a `value` parameter to all `date-filters` or `enso-date-filters` component use
- if you are currently using the [Versioning](https://github.com/laravel-enso/versioning) package, manually add it as a dependency in your composer.json under `require`, as it was removed as a dependency from [Core](https://github.com/laravel-enso/core)
- run `php artisan enso:upgrade`
​
Optional:
- now you can register/add Enums directly from your packages, to the application state, by using an `EnumServiceProvider`.
Take a look at the `EnumServiceProvider` from the [People](https://github.com/laravel-enso/people) package as an example.
If using this method, you won't need to add them in the project's `LocalState`.#### Local project

- update in composer.json:
    - require
        - "laravel-enso/control-panel-api": "2.3.*", // optional, if you are using it
        - "laravel-enso/core": "4.4.*",
        - "laravel-enso/enums" "1.1.*",
    - require-dev
        - "codedungeon/phpunit-result-printer": "^0.26.0",
        - "facade/ignition": "^1.4",
        - "nunomaduro/collision": "^3.0",
        - "phpunit/phpunit": "^8.0"
- update in package.json
    - "@enso-ui/accessories": "~1.1.0",
    - "@enso-ui/bulma": "~1.2.0",
    - "@enso-ui/forms": "~1.2.0",
    - "@enso-ui/select": "~1.1.0",
    - "@enso-ui/tables": "~1.1.0",
    - "@enso-ui/ui": "~1.5.0",
- rename `structuremanager` test suite to `cli` in phpunit.xml
- remove from the local `User` model the `Addresses` & `Documents` traits
- update the `CompanyFactory` with the one from the github repo (of course, retain any local additions if necessary)
- update `enso/exports.php`, `enso/tables.php`, `laravolt/avatar.php` config files with the ones from the github repo
- delete the `enso/people.php` & `enso/companies.php` deprecated configs
- make sure to refactor any customisation to the people / companies forms or tables using dependency injection / binding in your `AppServiceProvider`. The old customization mechanisms which were using configs have been removed.
- search and replace `LaravelEnso\Helpers\app\Classes\Enum` => `LaravelEnso\Enums\app\Services\Enum`
- either refactor all table builders and remove the `dtRowId` alias for the id, or update your local table templates and add `"dtRowId": "dtRowId"`
- make sure you inject `route` in all the VueJS components where the helper is used. Search for "route()" in your resources folder and refactor
- refactor any customizations to documents, uploads, imports, exports to make use of the `AuthorizesFileAccess` contract
- update all importers and classes implementing the `BeforeHook`, `Importable` and `AfterHook` contracts, as the `before`, `run` and `after` method signatures have changed
and a and `$user` parameter was added
- add a `value` parameter to all `date-filters` or `enso-date-filters` component use
- if you are currently using the [Versioning](https://github.com/laravel-enso/versioning) package, manually add it as a dependency in your composer.json under `require`, as it was removed as a dependency from [Core](https://github.com/laravel-enso/core)
- run `php artisan enso:upgrade`
​
Optional:
- now you can register/add Enums directly from your packages, to the application state, by using an `EnumServiceProvider`.
Take a look at the `EnumServiceProvider` from the [People](https://github.com/laravel-enso/people) package as an example.
If using this method, you won't need to add them in the project's `LocalState`.
​
#### Laravel 6 file changes
- `bootstrap/app.php`:
    - update the `$app` variable value
    ```
    $app = new Illuminate\Foundation\Application(
        $_ENV['APP_BASE_PATH'] ?? dirname(__DIR__)
    );
    ```
    - be sure to clear the cache (? `php artisan cache:clear` )
​
- `configs/app.php`:
    - add `'asset_url' => env('ASSET_URL', null),`
    - add `'faker_locale' => 'en_US',`
    - add the following aliases to the `aliases` array
    ```
    'Arr' => Illuminate\Support\Arr::class,
    'Str' => Illuminate\Support\Str::class,
    ```
​
- `configs/auth.php`:
    - add the following value to `guards.api` configuration array: `'hash' => false,`
​
- `configs/broadcasting.php`
    - replace `'encrypted' => true,` with `'useTLS' => true,` in the `connections.pusher.options` configuration array
​
- `configs/cache.php`
    - add the dynamodb configuration to the `stores` configuration array
    ```
    'dynamodb' => [
        'driver' => 'dynamodb',
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
        'table' => env('DYNAMODB_CACHE_TABLE', 'cache'),
        'endpoint' => env('DYNAMODB_ENDPOINT'),
    ],
    ```
    - update the `prefix` value with `env('CACHE_PREFIX', Str::slug(env('APP_NAME', 'laravel'), '_').'_cache'),`; Remember to import `Str` (Illuminate\Support\Str) class.
​
- `configs/database.php`
    - add the following values to the `connections.sqlite` configuration array:
    ```
    'url' => env('DATABASE_URL'),
    'foreign_key_constraints' => env('DB_FOREIGN_KEYS', true),
    ```
    - add the following values to the `connections.mysql` configuration array:
    ```
    'url' => env('DATABASE_URL'),
    'prefix_indexes' => true,
    'options' => extension_loaded('pdo_mysql') ? array_filter([
        PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
    ]) : [],
    ```
    - add the following values to the `connections.pgsql` configuration array:
    ```
    'url' => env('DATABASE_URL'),
    'prefix_indexes' => true,
    ```
    - add the following values to the `connections.sqlsrv` configuration array:
    ```
    'url' => env('DATABASE_URL'),
    'prefix_indexes' => true,
    ```
    - the `redis` configuration array should be updated:
    ```
    'redis' => [
        'client' => env('REDIS_CLIENT', 'predis'),
        'options' => [
            'cluster' => env('REDIS_CLUSTER', 'redis'),
            'prefix' => env('REDIS_PREFIX', Str::slug(env('APP_NAME', 'laravel'), '_').'_database_'),
        ],
    ```
- `configs/filesystems.php`
    - the following key values should be updated for the  `disks.s3` configuration array:
    ```
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION'),
    ```
       Note that the AWS configuration keys have changed and should be updated within the env file as well.
​
- `configs/logging.php`
    - for the `channels.stack` configuration array:
        - add the following value `'ignore_exceptions' => false,`
        - update `channels` to `'channels' => ['single'],` // or 'daily'
    - update the `channels.daily` value to `'days' => 14,`
    - add the new `papertrail` value to the `channels` configuration array:
    ```
    'papertrail' => [
        'driver' => 'monolog',
        'level' => 'debug',
        'handler' => SyslogUdpHandler::class,
        'handler_with' => [
            'host' => env('PAPERTRAIL_URL'),
            'port' => env('PAPERTRAIL_PORT'),
        ],
    ],
    ```
    - add the new `formatter` value to the `channels.stderr` configuration array: `'formatter' => env('LOG_STDERR_FORMATTER'),`
​
- `configs/mail.php`
    - add the following value: `'log_channel' => env('MAIL_LOG_CHANNEL'),`
​
- `configs/queue.php`
    - add the following value to the `connections.beanstalkd` configuration array: `'block_for' => 0,`
    - add the following values to the `connections.sqs` configuration array:
    ```
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'prefix' => env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
    'queue' => env('SQS_QUEUE', 'your-queue-name'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    ```
- `configs/services.php`
    - add the following value to the `mailgun` configuration array:: `'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),`
    - add the `postmark` configuration:
    ```
    'postmark' => [
        'token' => env('POSTMARK_TOKEN'),
    ],
    ```
    - update the `ses` configuration:
    ```
    'ses' => [
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    ],
    ```
    - remove the `stripe` and `sparkpost` configurations
- `configs/session.php`
    - update the `cookie` configuration array:
    ```
    'cookie' => env(
        'SESSION_COOKIE',
        Str::slug(env('APP_NAME', 'laravel'), '_').'_session'
    ),
    ```
    Be sure to also import the `Str` class.
- `configs/view.php`
    - update the `compiled` configuration array:
    ```
    'compiled' => env(
        'VIEW_COMPILED_PATH',
        realpath(storage_path('framework/views'))
    ),
    ```
​
- `resources/lang/en/validation.php`
    The following translation keys and their values have to be added:
    - 'date_equals'
    - 'ends_with'
    - 'gt'
    - 'gte'
    - 'lt'
    - 'lte'
    - 'not_regex'
    - 'starts_wit'
    - 'uuid'
- `tests/Bootstrap.php` file was added.​
- `app/Http/Kernel.php`
   - the `ThrottleRequests` middileware was added to the `$middlewarePriority` variable.
- `.env`
    - add if necessary `MAILGUN_ENDPOINT=api.eu.mailgun.net`

## 3.3.6

### front-end

#### datepicker
- adds support for `readonly` (acted as disabled before)
- adds `disable-clear`

#### directives
- adds `v-long-click` directive; should provide the duration when used (`v-long-click:2000`)

#### forms
- disables `dirty` monitoring when `disable-state` is used
- adds `self` to the ready event; now the whole form component can be used as an object from the outside

#### select
- improves fetching / debouncing strategy
- adds a `selection` event that returns option objects
- fixes non string labels highlighing / matching
- fixed issue with matching when using non-lower case query string
- fixes issue with highlighting special chars

#### tables
- shrinks default row text to `0.9em`
- adds support for cents
- adds support for `searchModes`, `searchMode`

#### ui
- adds vuecal2 support; the calendar menu is still WiP
- fixes `numberFormat` filter to always display the specified digits
- adds support for `font-awesome-layers-text` component; can be accesed under the global `<falt/>`
- fixes a bug in bookmarks when trying to focus the bookmark before the page was mounted
- fixes default logo

#### uploader
- adds `open-file-browser` event

### back-end

#### addresses
- adds tests

#### calendar
- adds reminders; still WiP

#### companies
- updates the form and table classes to allow easier extenting via service container

#### cli
- fixes stub for table builder

#### documents
- return a document resource from `Store.php` controller

#### forms
- adds tests
- adds support for `disable-filtering` select option

#### helpers
- adds `DateAttributes` trait
- adds `InCents` trait

#### history-tracker
- rewrites logic that handles tracked attributes

#### localisation
- fixes routes for `localisation:merge` command

#### people
- updates the form and table classes to allow easier extenting via service container

#### ro-addresses
- adds an option resource

#### roles
- updates `warning` to `warn` in `enso:roles:sync` command

####  tables
- adds `searchMode` / `searchModes` to allow full use of table indexing on huge tables
- adds support for cents
- adds tests
- fixes search with multiple arguments on relations
- fixes max / min filters

#### versioning
- improves logic
- fixes error repoting
- fixes various edge case bugs

### Upgrade steps
- `composer update`
- `php artisan enso:upgrade`
- `yarn upgrade && yarn`

Enjoy!

## 3.3.5

### front-end

### accessories
- adds an `icons` boolean prop to the `Accessories.vue` component
- improves `Document.vue` for long names
- adds a `compact` boolean prop for `Comments.vue`
- adds `disable-state` on `EnsoForm` in `AddressForm`

### card
- improves (reduces) card control spacing

### datepicker
- adds Ukranian language support

### filters
- fixes `IntervalFilter` (now works with `v-model=interval`) & `DateIntervalFilter`

### forms
- cascades `fetch()`, `setOriginal()`, `hideTab()`, `showTab()` from the core component
- adds a `ref="field"` on the used form field component in `FormField.vue`
- fixes vuex state handling => keeps a copy of the form data
- automatically hides tabs with empty sections

### mixins
- adds a `files.js` mixin

### select
- emits an `update` event when a change is made from inside the component
- fixes `fetch()` cascading from the core component
- allows multi argument search with highlighting matched

### tables
- fixes custom totals
- adds support for nested attributes
### ui
- fixes `.` (dot) date separator handling
- adds a `setPageTitle` action in store.js that handles page title & bookmark renaming
- adds `hideFooter` / `showFooter` mutations in `layout.js` store module
- extracts `AvatarList.vue` component from `Team.vue`
- fixes settings bar padding that was causing the appearance of a horizontal scroll in some cases

### uploader
- adds a compact option

### back-end

#### addresses, comments, discussions, documents
- fixes avatar loading for `TrackWho` resource
- adds a `MorphOne` relation besides the `MorphsMany`
- adds `UpdatesOnTouch

#### data-export
- adds missing imports in `ExcelExport` service

#### data-import
- changes sheet normalisation from camel case to snake case
- ignores empty rows on import

#### examples
- fixes `DateInterval` filter use

#### files
- fixes avatar loading for `TrackWho` resource

#### helpers
- adds translation in `EnsoException`
- adds `AvoidsDeletionConflicts` model trait => reports `ConflictHttpException` when a model cannot be deleted due to DB restrictions
- adds `MapsRequestKeys` request validator => adds a `mapped()` method to the request validator that maps the keys to snake case
- adds `UpdatesOnTouch` model that ensure that parent models trigger the `updated` event when using the `protected $touches` property. Does that by rewriting `Model`'s `touchOwners()` method.
- adds `Decimals` class that exposes a set of static helpers for decimals operations / comparisons using bcmath

#### forms
- adds `hideSection($fieldName)` / `showSection($fieldName)` & `hideTab($tabName)` / `showTab($tabName)` helpers for the form object

#### io
- fixes avatar loading for TrackWho

#### people
- adds missing `position` & `is_main` pivot information on `company()` & `companies()` relations

#### ro-addresses
- adds county `Options` controller & route

### roles
- refactors the `Sync` command

#### select
- allows multi argument searching
- adds a `comparisonOperator` option in `select.php` config
- adds tests

#### tables
- refactors excel export to work with authenticated user (needed in some scopes)
- fixes interval filters (both date & non date)
- implements dependency injection for resolving the table class
- adds `searchable` ability for relations / nested attributes
- adds `cents` option in meta that divides totals to 100, if the case

#### teams
- fixes n+1 query problem when loading resources in index controller

#### track-who
- refactors resource to enfore correct pre-loading of relations

#### ui
- fixes enums translations

#### versioning
- adds a `lockFor($version)` method
- refactors the trait

### Upgrade
- `composer update && yarn upgrade && yarn`

## 3.3.4

Bug fixes, small additions & refactors, dependencies updates

### BE

#### calendar
- fixes the request validator and `allowed` scope
#### data-export
- fixes contracts import `ExcelExport` service
#### data-import
- fixes excel seeder in
- adds a small refactor in `Template.php`
#### roles
- fixes `enso:roles:sync` throwing error when the roles folder was missing
#### tables
- fixes multiple select filters in tables
- fixes `filters` prop parsing
- fixes interval filters
- refactors excel export to work with scopes that need the authenticated user

### FE

#### forms
- cascades `setOriginal()` helper in `vue-form` and `enso-form`
#### ui
- adds a `disable-state` boolean prop for forms that don't need state
- adds a toaster confirmation when writing role config files
- adds dot separator support for date format in enso-ui
#### tables
- adds payload to postEvents
- fixes `clickable` on columns hidden due to responsiveness
#### wysiwyg
- patches the `Link` extension to open links in new tab / windows

### Upgrade
- `composer update && yarn upgrade && yarn`

## 3.3.3

### ui
- adds bookmarks store module
- fixes bookmark focus
- adds ability to hold state

### forms
- enhances the errors & changes control, adding the ability to undo
- integrates with the new bookmark's state to hold changes
- adds a fill helper
- exposes dirty & fill in vue form / enso form

### general
- fixes small bugs
- updates dependencies

Run `composer update` / `yarn upgrade && yarn` to upgrade existing projects

## 3.3.2
- adds preview in tables
- fixes excel export when using filters / sorts / search in tables
- fixes multiple select filter in tables
- refactors AddressForm to allow easier customization
- fixes in CLI controllers / routes / model bindings generation
- fixes dateinterval filter max value
- fixes menus treeBuilder to consider only permissions available to the auth user's role
- fixes other minor bugs

Run `composer update` / `yarn upgrade && yarn` to upgrade existing projects

## 3.3.1

- improved forms
    - added a reusable `Action` component
    - added visual indicators when a form is dirty or has errors
    - fixed a bug when constructing the `formData` object
- fixed all templates where text fields were declared null as default instead of an empty string
- fixes table's db date format handling. We have now a config option for that
- fixes examples

When upgrading you should consider refactoring custom form action, if any, using the new `Action` component.

## 3.3.0

# Purpose
- rename BE repos - when the organization was started we had not really followed
a consistent naming convention for the packages. But now we do :)
- use the same naming convention for migrations
- refactor controllers and request validators towards SRP,
with an invokable controller for each route endpoint
- switch to using dependency injection wherever possible in controllers,
to allow easier & cleaner customization of Models ($fillable, relations etc),
request validators, from builders, table builders, etc.
- replace the class registration part of the configs with service providers
- refactor `is_null($var)` usages to `$var === null`, following best practices
- remove `activity-log`'s default inclusion from all packages except from `teams`
- following several requests and real world requirements,
change the relationship between people and companies from `N - 1` to `N - N`

# Changes

Note that all back-end packages (and repositories) were renamed,
even if in some cases, only the casing changed. Where needed namespaces were updated.

Below you'll find the old package name in parenthesis.

## Back-End:

### action-logger (old ActionLogger)

### activity-log (old ActivityLog)
- will be soon refactored from scratch;
- the Model linking mechanism will be updated to using a registration service provider
- that this package is not yet production-ready

### addresses (old AddressesManager)
- renamed namespace from `AddressesManager` to `Addresses`
- renamed migration (applied by the rename-migrations command)
- refactored controllers
- added `$fillable` for the `Address` model and `$request->validated()` in the controllers
- improved request validators
- does not allow to delete the default address if secondary addresses are present
- touches parent on model creation

### avatars (old AvatarManager)
- renamed namespace from `AvatarManager` to `Avatars`
- renamed `Classes` folder to `Services`
- refactored controllers

### calendar (old Calendar)
- refactored controllers
- small refactor
- this package is work in progress, will be updated and is not yet production-ready

### comments (old CommentsManager)
- renamed namespace from `CommentsManager` to `Comments`
- renamed migration (applied by the rename-migrations command)
- refactored controllers
- improved request validation
- added a `TaggedUser` resource
- touches parent on comment creation
- removed the `LogsActvity` trait from the model

### control-panel-api (old ControlPanelApi)
- refactored controllers
- adds `.styleci.yml`

### charts (old Charts)
- renamed `Classes` to `Factories`
- dropped that `Chart` suffix for all builders (eg. `BarChart` to `Bar`)

### cli (old StructureMigration)
- added support for namespaced models
- updated stubs for single responsibility controllers
- added `.styleci.yml`

### companies (old Companies)
- renamed migration (applied by the rename-migrations command)
- refactored controllers
- refactored request validation
- added `$fillable` to the model and used `$request->validated()` in controller methods
- removed the `LogsActvity` trait from the model
- renamed `scopeTenants` to `scopeTenant`
- `$company->mandatary()` is now a helper method
- `$company->people` was added for the new relation

### core (old Core)
- refactored controllers
- refactored request validators
- added the `UserGroups` enum, bound to the app's service container under the `user-groups` alias;
the enum is also present in the app state
- added the `enso:rename-migrations` command
- updated the `enso:upgrade` command for a smoother upgrade
- web sockets is available in the app state
- `UserGroup::Admin` constant has been removed

### data-export (old DataExport)
- added an `ExcelExport` service
- implements `FileServiceProvider`

### data-import (old DataImport)
- renamed migration (applied by the rename-migrations command)
- renamed `Classses` to `Services`
- refactored controllers
- removed the `LogsActvity` trait from the model

### discussions (old Discussions)
- renamed migration (applied by the rename-migrations command)
- refactored controllers
- refactored request validators
- removed the `LogsActvity` trait from the model
- touches parent on model creation

### documents (old DocumentsManager)
- renamed migration (applied by the rename-migrations command)
- renamed namespace from `DocumentsManager` to `Documents`
- refactored controllers
- removed the `LogsActvity` trait from the model

### files (old FileManager)
- renamed namespace from `FileManager` to `Files`
- renamed `FileManager` service to `Files`
- added a publishable `FileServiceProvider` that allows registering the visible files in the File menu
and drops the `VisibleFiles` enum
- added a `FileBrowser` facade
- improved the `files.php` config
- added an `attach` method to the `Attachable` contract that takes a `Illuminate\Http\File` object
- added explicit exceptions
- refactored controllers
- improved services
- added return types for `Attachable` & `VisibleFile` contracts

### forms (old FormBuilder)
- renamed namespace from `FormBuilder` to `Forms`
- renamed `Classes` to `Services`

### helpers (old Helpers)
- refactored `Obj` to extend `Collection`
- exposed the `constants()` method in `Enum`

### history-tracker (old HistoryTracker)

### how-to (old HowToVideos)
- renamed migration (applied by the rename-migrations command)
- refactored controllers
- removed the `LogsActvity` trait from the model

### impersonate (old Impersonate)
- refactored controllers

### localisation (old Localisation)
- refactored controllers
- refactored validation
- renamed `Classes` to `Services`

### logs (old LogManager)
- renamed migration (applied by the rename-migrations command)
- renamed namespace from `LogManager` to `Logs`
- refactored controllers

### menus (old MenuManager)
- renamed namespace from `MenuManager` to `Menus`
- refactored controllers
- refactored request validators
- added the organize action - allows drag & drop menu reordering for menus having the same parent

### multitenancy
- moved `Connection` enum to `Enums` folder
- renamed `Classes` to `Services`

### migrator (part of the old StructureMigration)
- moved to its own package
- renamed class `StructureMigration` to `Migration`

### people (old People)
- refactored controllers
- refactored request validation
- added `$fillable` to the model and used `$request->validated()` in controller methods
- removed the `LogsActvity` trait from the model
- changed the relationship with companies from `N - 1` to `N - N`:
    - the pivot table has three additional attributes, `position`, `is_main` & `is_mandatory`
    - `$person->company()` is now a helper method
    - `$person->company()->pivot->position` will return the person's position
    - `$person->companies` was added for the new relation, always loads with `position`

### permissions (old PermissionManager)
- renamed namespace from `PermissionManager` to `Permissions`
- renamed enum from `PermissionTypes` to `Types`
- refactored controllers
- refactored request validation

### rememberable (old Rememberable)

### roles (old RoleManager)
- renamed namespace from `RoleManager` to `Roles`
- refactored controllers
- refactored requests
- added `Roles` Enum, bound to the app's service container under the `roles` alias
it replaces the old `AdminId` and `SupervisorId` role constants;
- the roles enumeration is now also available in the front end via the app state
- renamed `Classes` to `Services`
- allows nullable `menu_id` - useful for users that can't access the app but can still be notified by email

### searchable (old Searchable)
- implements a publishable `SearchServiceProvider` that allows registering the searchable models
- small refactor

### select (old Select)
- renamed the `options` method from the `OptionsBuilder` trait to `__invoke`
- added a `select.php` config that allows customizing the default `trackBy` & `queryAttributes`

### tables (old VueDatatable)
- renamed namespace from `VueDatatable` to `Tables`
- renamed config file from `datatable.php` to `tables.php`
- renamed `Classes` to `Services`
- added `Init`, `Data` traits for invokable controllers
- renamed the `excel` method to `__invoke` in the `Excel` trait
- renamed the `action` method to `__invoke` in the `Action` trait

#### Note
The `Datatable` trait will be deprecated soon,
but if you like the old approach better you can recreate the trait locally and use it as required

### track-who (old TrackWho)
 - removed config & AppServiceProvider
 - fixed `DeletedBy` attribute order in `forceFill()`

### tutorials (old TutorialManager)
- renamed migration (applied by the rename-migrations command)
- renamed namespace from `TutorialManager` to `tutorials`
- refactored controllers
- extracted a `Tutorial` resource from the `TutorialIndex` response
- renamed `TutorialIndex` response to `Show`
- added a `tutorials.php` config
- removed the `LogsActvity` trait from the model

### versioning (old Versioning)

## Front-End / UI

### dropdown
- adds the ability to open the dropdown upwards if the room below is insufficient
- exposes `triggerEvents`, all the components that use dropdown were updated accordingly

### forms
- fixes section slot for tabs
- fixes `switch-field` height

### ui
- added menu drag and drop reorder option via settings switch
- removed deprecated `__.js` module
- echo is now instantiated on window (accessible as `window.Echo`)
- there is a new `websockets` module,
which provides the `ioChannel`, `privateChannel` and `pusher` configurations

### vue-switch
- added support for control-label via slot
- `vue-switch` can now be toggled also with the Enter key

# Upgrade Steps
- update in `composer.json`
    - `core` to 4.3.*
    - `control-panel-api` to `2.2.*` (replace controlpanelapi)
    - `examples` to 1.2.* (if needed)
    - remove `laracasts/generators`
- update in `package.json`
    - `@enso-ui/ui` to `~1.3.0`
- run `composer update`
- run `yarn upgrade && yarn` (if `patch-package` fails, you should update your patches)
- run `php artisan enso:rename-migrations`
- run `php artisan migrate`
- run `php artisan enso:upgrade`
- update `App\User` with the proper imports/namespaces
- remove from your route file the `@options` action method for all select controllers that are using the `OptionsBuider` trait
- remove from your local route file `@excel` action method if you want to keep the old style table controllers
**OR**
- refactor all your table controllers to single responsibility controllers.
Use a package like `tutorials` for an example of how this is achieved.

- configs:
    - remove the paths key from `config/enso/config.php`
    - update `config/enso/files.php` according to the one from the `files` package
    - rename `config/enso/datatable.php` => `config/enso/tables.php`
    - update `config/enso/imports`, if necessary (example importer)
    - update `config/enso/searchable` according to the one from the searchable package. To add your models publish and use the new `SearchServiceProvider`

- factories and seeders:
    - update `MenuFactory`
    - update `PermissionFactory`
    - update `TutorialFactory`
    - update `CommentFactory`
    - update `RoleFactory`
    - update `UserFactory`
    - update `PersonFactory`
    - update `CompanyFactory`
    - update `CountrySeeder`
    - update `LocalitySeeder`
    - update `UserGroupSeeder`
    - update `UserSeeder`
    - update `RoleSeeder`

- search and replace (where applicable)
    - `LaravelEnso\StructureManager\app\Classes\StructureMigration` => `LaravelEnso\Migrator\app\Database\Migration`
    - ` extends StructureMigration` => ` extends Migration`
    - `LaravelEnso\Charts\app\Classes` => `LaravelEnso\Charts\app\Factories`
    - `LaravelEnso\Charts\app\Classes\BarChart` => `LaravelEnso\Charts\app\Factories\Bar`
    - `LaravelEnso\Charts\app\Classes\BubbleChart` => `LaravelEnso\Charts\app\Factories\Bubble`
    - `LaravelEnso\Charts\app\Classes\DoughnutChart` => `LaravelEnso\Charts\app\Factories\Doughnut`
    - `LaravelEnso\Charts\app\Classes\LineChart` => `LaravelEnso\Charts\app\Factories\Line`
    - `LaravelEnso\Charts\app\Classes\PieChart` => `LaravelEnso\Charts\app\Factories\Pie`
    - `LaravelEnso\Charts\app\Classes\PolarChart` => `LaravelEnso\Charts\app\Factories\Polar`
    - `LaravelEnso\Charts\app\Classes\RadarChart` => `LaravelEnso\Charts\app\Factories\Radar`
    - `LaravelEnso\FileManager\app\Classes\FileManager` => `LaravelEnso\Files\app\Services\Files`
    - `LaravelEnso\Permissions\app\Enums\PermissionTypes` => `LaravelEnso\Permissions\app\Enums\Types`
    - `LaravelEnso\FormBuilder\app\Classes` => `LaravelEnso\Forms\app\Services`
    - `LaravelEnso\AddressesManager` => `LaravelEnso\Addresses`
    - `LaravelEnso\CommentsManager` => `LaravelEnso\Comments`
    - `LaravelEnso\DocumentsManager` => `LaravelEnso\Documents`
    - `LaravelEnso\VueDatatable` => `LaravelEnso\Tables`
    - `LaravelEnso\Tables\app\Classes\Table` => `LaravelEnso\Tables\app\Services\Table`
    - `LaravelEnso\PermissionManager` =>  `LaravelEnso\Permissions`
    - `LaravelEnso\RoleManager` => `LaravelEnso\Roles`
    - `LaravelEnso\FileManager` => `LaravelEnso\Files
    - `UserGroup::Admin` constant has been removed and should be replaced with the `UserGroups::Admin` enum
    - `Role::AdminId` and `Role::SupervisorId` constants are no longer available and should be
        replaced with `Roles::Admin`, `Roles::Supervisor`; make sure to import the `LaravelEnso\Roles\app\Enums\Roles` enum
    - since the `Company` model's `scopeTenants` was renamed to `scopeTenant` search for its use and update as needed
    - `LaravelEnso\VueDatatable` with `LaravelEnso\Tables`
    - `LaravelEnso\Tables\app\Classes` with `LaravelEnso\Tables\app\Services`

- refactor local forms, if required:
    - local `person.json` template (`company_id` changed to company)
    - local `company.json` template (`mandatary_id` changed to mandatary)

- if using/customizing/extending addresses, people or companies (eventually any package):
    - you should switch to leveraging dependency injection and bind your local implementations to the package's models, validator classes
    - note that for both Person, Company and Address models the `$guarded` property was replaced with the explicit `$fillable`.
    - if extending any of these models, don't forget to overwrite the `$fillable` property
- if you're using/extending validators, controllers, models from the refactored packages, at minimum,
you will need to update your imports
- update `phpunit.xml` with the one from this repo
- make sure that in `webpack.mix.js` you don't have `sourceMaps()` for production
- don't forget to implement Searchable and Files for your required models. You can use `LaravelEnso\Companies\SearchServiceProvider` as example.

Enjoy!

## 3.2.3
- fixes minor bugs
- updates dependencies
- updates changelog for 3.2.1

## 3.2.2
- updates changelog for 3.2.1

## 3.2.1

### Changes
- adds RTL
- brings back excel export in dataimport main table
- fixes the multi root render bug in Tabs
- exposes a `key` method in CoreTabs
- visually refines Adresses, Comments, Documents, Discussions and People widgets
- adds docker setup
- exposes `constants()` from `Enum`
- fixes a bug in IOStatuses when running async operations
- fixes example table page
- other minor bugs and fixes

## Upgrade existing projects
- update `webpack.mix.js` to add the rtl themes
- copy `patches/bulma-rtl+0.7.1.patch` from Enso's repo to your local project
- `composer update`
- `yarn upgrade && yarn && yarn run dev`
- add to your `config/enso/themes/php`
```php
'light-rtl' => '/themes-rtl/light/bulma.min.css',
'dark-rtl' => '/themes-rtl/dark/bulma.min.css',
```
- make sure that you have the update versions for `LanguageFactory` & `LanguageSeeder`, in your project

## 3.2.0

### Changes -> laravel-enso

#### ActivityLog
- uses Enso's `dateFormat` in interval filter

#### AddressesManager
- corrects a label
- refactor params validation in a method to allow easier customization of the request validator

#### CommentsManager
- adds a `humanReadableDates` config option that defaults to true

#### Core
- adds RTL support, still WiP
- adds `ioStatuses` to state enums
- fixes `enso` mail theme
- removes the duplicate favico from index.blade.php
- refactors/improves the password validator

#### DataExport
- adds `created_by` to fillable
- adds an `ExcelExport` class helper; will be documented soon.

#### DataImport
- adds a time column in the main table
- sorts the main table by the latest imports as default
- makes the type selector filter the main table too
- adds `created_by` to fillable
- improves row sanitization
- fixes a bug on imports that don't have a custom validator
- fixes the importer / validator reusability; saves several instantiations on larger imports
- fixes the statuses to work with IO

#### Examples
- fixes the example table bugs

#### FileManager
- refactors / improves the interval filter; now enso's `dateFormat` is used

#### FormBuilder
- fixes a bug when using custom routes
- adds autosave support
- adds a `labels` config & template option that turns labels into placeholders when set to `false`
- fixes the validation message for template's `columns` attribute
- hides forbidden actions instead of just disabling
- adds a debounce option, useful with autosave forms

#### IO
- moves the broadcast channel from the main repo in the IO package
- improves progress reporting for imports / exports. Now admins / supervisors can see all IO operations while lower roles can only see their own activity

#### Localisation
- adds RTL support
- fixes the `Flag` label in the edit form

#### LogManager
- improves the index page
- adds `reload` and `delete` controls to the show page

#### Notifications
- moves the notifications broadcast channel from the main repo in the notification package

#### People
- fixes `person.json` form template

#### Rememberable
- refactors the package from scratch
- the two traits were merged into just one
- added the option to cache models `forever`
- easier interface
- better key naming
- allows caching models with non standard id's

#### Select
- fixes pagination
- adds support for api resources instead of models

#### StructureManager
- uses the model to determine the table name in `index.stub`
- removes redundant `animated fadeIn` in form stubs
- uses the correct table component in `index.stub`
- fixes the index page name

#### TrackWho
- updates the logic to allow manual management when no `auth()->check()` is available

#### VueDatatable
- uses Enso's `dateFormat` when for interval filters
- fixes new sheet generation when exporting more than 1 mil rows
- improves `cacheTrait` to autodetect the model's table
- fixes a bug when using a custom `lengthMenu`
- makes the tables controls customizable
- fixes the default sort when used in template

#### TutorialManager
- fixed bug: tutorial background was sometimes blocking the highlighted element

### Changes -> enso-ui

#### accessories
- changes the classes for comment dates and controls to ensure a better contract when using the dark theme
- adds back the `controls` prop for documents
-
#### card
- removes the card in the nextTick after emitting the `remove` event. This way the event can be used for custom logic, like router navigation

#### chart
- adds the fetched data to the `fetched` event

#### filters
- adds a `disabled-options` prop in date-filter

#### forms
- improves error focusing on submit (scrollIntoView)
- correctly cascades tabs events
- adds a template prop

#### tables
- adds axios request canceler for concurrent data fetch()
- fixes a visual issue on edge when table is reloading
- fixes debounce

#### themes
- fixes tag counter `EnsoTabs` when using the dark theme
- fixes the navbar-end disapearing when window width was 1039px-1087px
- makes vue filters scrollbars invisible
- fixes the `ModalCard` background when using the dark theme

#### transitions
- names all transitions
- adds `HorizontalFade` && `HorizontalSlide` for RTL

#### ui
- fixes ravenKey in store
- allows using `:` in lang keys
- adds a `_filter()` helper for the `Enum` to work with Enso's filters
- fixes filter change in files
- makes the logo clickable in the AuthForms; on click navigates to the login form
- adds `unicode2php` convertor for dates

### Upgrade steps

- refactor the deprecated FE helpers (global mixins) with the new injected ones available in v3.x:
  - `__` to `i18n`
  - `handleError` to `errorHandler`
- refactor the `Rememberable` use according with the new [version](https://docs.laravel-enso.com/packages/rememberable.html)
- when `TableCache` trait is used you can safely drop the `protected $cachedTable = 'tableId';` property; now the trait autodetects the table's name
- update the core dependency in `composer.json` to: `"laravel-enso/core": "4.2.*"`
- update the ui dependency in `package.json` to: `"@enso-ui/ui": "~1.2.0",`
- run the following:
  - `composer update`
  - `php artisan vendor:publish --tag=localisation-factory --force`
  - `php artisan vendor:publish --tag=dataexport-config`
  - add the `labels` config option in `config/enso/forms.php`
  - add the `humanReadableDates` config option in `config/enso/comments.php`
  - rename the `buildingTypes.Comercial` to `buildingTypes.Commercial` in `config/enso/addresses.php`
  - if you are using the `enso` theme for mails then run `php artisan vendor:publish --tag=enso-email --force`
  - remove from `routes/channels.php` both `App.User.{id}` and `operations.{userId}` entries
  - if you're not using multitenancy remove from `config/databases.php` the `system` and `tenant` connections and update your env to use `mysql`
  - `php artisan enso:upgrade`
  - `yarn && yarn upgrade && yarn run dev`

## 3.1.1

- fixes typo in calendar
- fixes comment tag notifications
- improves data import cell sanitization
- improves new operation handling in `IO.vue`
- improves slot exposure in forms
- fixes bug that was preventing hiding sections without visible fields
- adds back submit button animation in forms
- fixes selected value handling in vue select when using objects

To upgrade:

- remove `v-click-outside` from extracted vendors in `webpack.mix.js` and from `package.json`
- `yarn upgrade && composer update && yarn run dev`

## 3.1.0

### Changes

- improves custom fields in forms (slots). Now you can use the generic `FormField` in almost all cases. If you want to use the specific fields (`SelectField`, `InputField`...) don't forget to manually add the label
- unifies `phpDateFormat` and `jsDateFormat` in one single `dateFormat` prop, in `config/enso/config.php`
- adds a new Calendar package. Note that the calendar is still WiP
- fixes various bugs
- fixes npm dependencies to keep track of minor versions

### Upgrade steps:

- update in `package.json` all `@enso-ui/...` deps by replacing the `^` with `~` (`"@enso-ui/accessories": "~1.0.0",`)
- update in `package.json` the `form` and `ui` deps to
```
"@enso-ui/forms": "~1.1.0",
"@enso-ui/ui": "~1.1.0",
```
- update in `composer.json` -> `"laravel-enso/core": "4.1.*"`
- replace `phpDateFormat` and `jsDateFormat` with `dateFormat` in `config/enso/config.php`
- search the whole frontend by `-field` and replace all the specific fields with `form-field` in custom forms. Don't forget to also import `FormField.vue` from the same location.
- `composer update && yarn install && yarn upgrade`
- `php artisan migrate`
- publish the calendar config and provider if you need customizations (will be documented in the near future)
- `yarn dev`

## 3.0.3

- adds `horizontalBar` chart type in Charts
- exposes
- fixes a bug in Filemanager for filenames containing non ascii chars
- adds a `responsive` boolean flag in vue table config / template that controls if the table is horizontally responsive / uses scroll
- fixes the table stubs in StructureManager
- fixes label generation in AddressManager when having `country_id` null
- fixes `VueTable`'s unique `key` for `tr` that was causing table freezes in some edge cases
- fixes `expanded` management in `VueTable`
- adds missing `notificationEvents` in `Notifications`
- adds `Tag` to export list in the select package

## 3.0.2

- fixes two bugs related to hidden rows (due to responsivity)
- fixes closing modal on deleting from forms
- minor other bug fixes
- adds the `ProgressCircle` component (@enso-ui/progress-circle)
- updates all deps
- adds a `localisation(bool)` helper in `Enum`
- adds an `option()` helper to the `Chart` builder

## 3.0.1

- tens of small bugs fixed
- improves file index page
- improved docs
- adds scroll to top

### Upgrade

- update in your `router.js`:

```js
const router = new Router({
    mode: 'history',
    routes,
    scrollBehavior(to, from, savedPosition) {
        return savedPosition || { x: 0, y: 0 };
    },
});
```

## 3.0.0

## General

### Goals

We are always trying to move towards logic normalization (be it back end or front end), having the packages encapsulated, easy to work on, maintain, extend and customize.

Keeping the front-end assets together with the back-end code as well as having to publish everything on updates, managing what to overwrite or keep separate, was clearly not natural.

V3 is a big step in the right direction with the extraction of the front-end assets from the Composer packages and their move to individual NPM repositories.

### Rewrite

All the VueJS components have been rewritten (around 20k LOC have been updated/refactored), and now there is a more logical flow, components communicate better with each other, there's a greater degree of re-usability, removed duplicated logic, less lines of code (the old middleware is gone) and even a bit of extra functionality.

We went for "composition over inheritance" favoring slots over props.

Where it was feasible we created renderless components.

We made use of dependency injection to replace global mixins or to share the state in specific components / libs.

After the refactor most of the middlewares were removed.

We tried to remove all the `scoped` scss styling from the vue components, opening them up for local customization

We added friendly aliases for imports.

### NPM packages

We strived to create packages for every piece of functionality. This is still an ongoing process.

All the new packages can be found under the @enso-ui organisation on both github and npmjs.

For the active components we went for encapsulating the front end behavior in renderless components, and creating template wrappers.

### Theming and styling

As before, Enso ships with two themes, one dark and one light.
The themes and the overall styling have been organized better, offer the possibility of easier customization and can be found in the @enso-ui/themes package.

It's easier to style specific components on both themes by creating a single scss file that uses variables, and place this file under the `/components` folder

### Development & Customization

If previously, the best/only way to customize some of the pages was to create your own local copies and then making sure you overwrite the default Enso pages with your own versions, now you can customize the assets much easier. You can do this by either rewriting core-routes in your local project and point to local pages, or you can use (patch-package)[https://www.npmjs.com/package/patch-package] and customize anything in a package without having to manually maintain the differences.

You can easily write your own version for any asset while taking advantage of the existing behaviour contained in the renderless components. This even makes switching Enso from Bulma to the CSS framework of your choice much easier.

Therefore, for most packages, you have the possibility to:
- customize the components within the packages and then use patch-package, or
- locally create your own version of the component  and change the imports to use your local component

For the theme customization you can:
- customize the styles within the theme package and then use patch-package, or
- create your own theme, locally, and change the theme import in webpack.mix.js

You can develop your own components and pages by importing just the bits and pieces you need.

Remember, should you need a custom behavior for a component, or your own version of a component with different styling you can build it your own way as most complex components have the core logic encapsulated in renderless components.

If making package fixes we kindly ask you to also open a github issue and a pull request, since this helps the whole community.

### Enso vs Standalone

In the past, even if we're done our best to make some of the components work outside of the Enso ecosystem, there hasn't been a clear distinction between the integrated and the standalone components.

With the rewrite, all the packages were designed to be also Enso independent, and may be used in any vue project.

If you are developing your project within the Enso ecosystem, the Enso versions of the components offer a tighter integration into the framework,
automatically determining and using:
- the user's locale
- dynamically determined routes
- the internationalization helper
- the app's error handling
- the user's date format

### Bug Fixes & Improvements
- page transitions are in better sync
- the theme changing system was refactored and it's more efficient
- the bookmarks bar is sticky
- the document title is properly handled / translated
- totals & numbers alignment in vue table
- several levels of span removed in vue table
- several edge cases fixed in vue-select

## New Packages

### Accessories (@enso-ui/accessories)

#### Addresses.vue, Comments.vue, Documents.vue
- the `controls` property is no longer available

#### AddressesCard.vue, CommentsCard.vue, DocumentsCard.vue
- the `open` property has been replaced to `collapsed`

### Charts (@enso-ui/charts)

#### Chart.vue
- a new `formatter` property is available, type `function` used to format the datalabels values

#### ChartCard.vue
- a new `errorHandler` property is available

#### EnsoChartCard.vue

### Forms (@enso-ui/forms)

#### VueForm.vue
- a new `errorHandler` property is available
- whole sections can now be inserted into custom slots made available for this purpose
- the following events are available:
    - `ready`
    - `loaded` - each time the template gets fetched
    - `submit`
    - `show`
    - `destroy`
- the Tabs component events are cascaded

### Datepicker.vue (@enso-ui/datepicker)
- the `name` property is no longer available

### Divider.vue (@enso-ui/divider)
- has a correspondent divider.scss in @enso-ui/themes, now looks good on the dark theme.

### Money.vue (@enso-ui/money)

### VueSwitch.vue (@enso-ui/switch)
- the `required` property is no longer available
- the `type` & `size` props is no longer available
- Bulma classes can be set directly on the component (`is-large is-warning`)

### Wysiwyg.vue (@enso-ui/wysiwyg)
- `tiptap` was updated from 0.17.* to 1.7.*
- now supports tables

### Select.vue (@enso-ui/select)

#### VueSelect
- the `limit` property has been renamed to `paginate`
- the trackBy is now sent from the front-end to the back-end, which means this property is no longer needed in the back-end
- the following events are now available:
    - `select`
    - `deselect`
    - `clear`
    - `add-tag`
    - `input`

#### EnsoSelect
- new

### Filters (@enso-ui/filters)

#### VueFilter.vue
- the `length` property has been replaced with `paginate`
- the `validator` property has been removed
- if `icons` is used then the options object will use the `icon` key instead of `label`

#### EnsoFilter.vue
- new

#### DateFilter
- last week and last month were changed to 7 days & 30 days

#### EnsoDateFilter.vue
- new

#### EnsoDateIntervalFilter.vue
- new

#### EnsoIntervalFilter.vue
- new

#### VueSelectFilter.vue -> SelectFilter.vue

#### VueSelectFilter.vue -> SelectFilter.vue

#### EnsoSelectFilter.vue
- new

#### IntervalFilter.vue
- is located in the `@enso-ui/filters` package

### Notification.vue -> Toastr.vue (@enso-ui/toastr)
- the `container` property has been removed and `toastr-notifications` is used by default
- the `i18n` property has been removed
- the `html` property has been added

### Card.vue (@enso-ui/card)
- the `nested` property has been removed. The nesting is handled automatically
- the `icon` & `title` properties have been removed, in favor of using the default slot of the  `CardHeader` component
- the `search` property has been deprecated & removed
- the `badge` property has been removed, in favor of using the default slot of the `CardBadge` component
- the `refresh` property has been removed, in favor of using the `CardRefresh` component
- the `fixed` property has been deprecated & removed. The card by default is non collapsible but when using the `CardCollapse` component within the `controls` slot, it becomes collapsible
- the `removable` property has been removed in favor of the `CardRemove` component
- the `controls` property has been deprecated & removed
- the `overlay` property has been renamed as loading
- the `scrollable` property has been deprecated & removed
- the `transition` property has been added and is required if using transitions

Note that now the card has become more modular, so instead of giving properties, you'll be using other components to build the card to your heart's desire, achieving the previous functionality and going beyond.

### Dropdown.vue (@enso-ui/dropdown)
- added `disabled` property
- `height` & `width` were removed and need to be managed in the wrapper component
- `hidesManually` has been renamed to `manual`
- used the new dropdown-indicator
- built upon a renderless component
- handles keyboard events: Esc, Tab, Enter

#### DropdownIndicator.vue (@enso-ui/dropdown-indicator)
- reusable arrow with state

### Modal (@enso-ui/modal)

#### Modal.vue (@enso-ui/modal)
- the `card` property has been removed
- the `container` property has been replaced with `portal`

#### ModalCard.vue
- the `container` property has been replaced with `portal`

#### Overlay.vue -> Loader.vue (@enso-ui/loader)
- the component has been removed and replaced with `Loader`
- `Loader` is now located in the `@enso-ui/loader` package
- the loader now has an improved animation and uses a transition for a better experience

#### Popover.vue -> Confirmation.vue (@enso-ui/cofirmation)

### Tabs (@enso-ui/tabs)

#### Tabs.vue
- the component design has been updated under the hood, switching from event based communication to dependency injection
- the following events are now available:
    - `registered`, when a new tab is registered
    - `removed`, when a tab is removed
    - `selected`, when a tab is selected
    - `activated`, when a tab is made active

#### EnsoTabs.vue
- the `alignment` property has been removed

#### Tab.vue
- the `disabled` property has been removed
- the following methods are exposed:
  - activate
  - enable
  - disable
  - remove

### Typeahead

#### Typeahead.vue (@enso-ui/typeahead)
- is now located in the `@enso-ui/typeahead` package
- the `length` property has been replaced with `paginate`
- the `validator` property has been removed as now the regex validation is always used and can be customized

#### EnsoTypeahead.vue
- new

### Uploader (@enso-ui/uploader)

#### FileUploader.vue -> Uploader.vue

#### EnsoUploader.vue (@enso-ui/uploader)
- new

### ProgressBar.vue (@enso-ui/progress-bar)
- new

### Tables

#### EnsoTable.vue
- new

#### Themes (@enso-ui/themes)
- it contains the two themes (light & dark) that come with Enso by default.
- it contains components scss

### Transitions (@enso-ui/transitions)
- this is a new package

#### Fade
#### FadeDown
#### FadeLeft
#### FadeRight
#### FadeUp
#### SlideDown
#### SlideLeft
#### SlideRight
#### SlideUp
#### Zoom

#### UI (@enso-ui/ui)
- it contains the main `App.vue` component as well as all the core dependencies such as layouts, middleware, pages, filters, mixins, plugins, routes, etc.

### VueComponents
- was deprecated and split into multiple packages

#### InfoBox.vue
- the component has been removed, we now have the `info-box` class that can be added to any box

#### InfoItem.vue
- the component has been removed

#### Paginate.vue
- the component has been removed for now, but a new component is in development that will work with the Laravel
pagination

## Upgrade steps

- note that this update also upgrades Laravel to v5.8.x, Vue to v2.6.x, and Horizon to 3.0.x. It is important to take a look at their respective update notes & guides to determine if there any ugrade steps that apply to your project (this is irrespective of Enso)

- remove from `package.json` the following dependencies
```json
"accounting-js": "^1.1.1",
"bulma-extensions": "^2.2.1",
"chart.js": "^2.7.2",
"chartjs-plugin-datalabels": "^0.3.0",
"css-element-queries": "^1.0.2",
"date-fns": "^2.0.0-alpha.7",
"driver.js": "^0.7.1",
"dropzone": "^5.5.1",
"favico.js": "^0.3.10",
"file-saver": "^1.3.8",
"flag-icon-css": "^3.0.0",
"flatpickr": "^4.5.0",
"highlight.js": "^9.12.0",
"intro.js": "^2.9.3",
"laravel-echo": "^1.4.0",
"lodash": "^4.17.10",
"popper.js": "^1.14.3",
"quill": "^1.3.6",
"textarea-caret": "^3.1.0",
"tiptap": "^0.20.1",
"tiptap-commands": "^0.7.1",
"tiptap-extensions": "^0.23.0",
"tooltip.js": "^1.2.0",
"v-click-outside": "^1.0.5",
"video.js": "^7.0.3",
"vue": "^2.5.16",
"vue-quill-editor": "^3.0.6",
```

- add the following new dependencies to `package.json` (note the new VueJS version)
```json
"@enso-ui/accessories": "^1.0.0",
"@enso-ui/bulma": "^1.0.0",
"@enso-ui/directives": "^1.0.1",
"@enso-ui/forms": "^1.0.1",
"@enso-ui/mixins": "^1.0.0",
"@enso-ui/select": "^1.0.2",
"@enso-ui/tables": "^1.0.0",
"@enso-ui/themes": "^1.0.0",
"@enso-ui/transitions": "^1.0.1",
"@enso-ui/ui": "^1.0.0",
"patch-package": "^6.0.2",
"popper.js": "^1.14.7",
"vue": "^2.6.8",
```

- ensure you have these depenedencies in `package.json` under devDependencies:
```json
"@babel/plugin-syntax-dynamic-import": "^7.2.0",
"@vue/eslint-config-airbnb": "^4.0.0",
"babel-eslint": "^10.0.1",
"cross-env": "^5.1.6",
"eslint": "^5.0.1",
"eslint-plugin-vue": "^5.0.0",
"laravel-mix": "3.0.0",
"node-sass": "^4.11.0",
"webpack-cli": "^3.2.1"
```

- update the `postinstall` section to this:
```json
"postinstall": "opencollective-postinstall && patch-package"
```

- update `composer.json` by removing the following dependencies:
```json
"laravel-enso/addressesmanager": "2.5.*",
"laravel-enso/commentsmanager": "2.4.*",
"laravel-enso/discussions": "1.1.*",
"laravel-enso/documentsmanager": "2.4.*",
"laravel-enso/how-to": "2.2.*",
```

- update `composer.json` by updating the following dependencies:
```json
"laravel-enso/core": "4.0.*",
"laravel/horizon": "^3.0",
"laravel/framework": "5.8.*",
"laravel/telescope": "^2.0",
"sentry/sentry-laravel": "^1.0.0"
```

- remove the following commands from `post-update-cmd`
```json
"php artisan vendor:publish --force --tag=enso-assets",
"php artisan rolcris:update-assets"
```

- sync the `webpack.mix.js` file with the Enso version:
```js
const mix = require('laravel-mix');

mix
    .webpackConfig({
        resolve: {
            extensions: ['.js', '.vue', '.json'],
            alias: {
                '@core-routes': `${__dirname}/node_modules/@enso-ui/ui/src/bulma/routes`,
                '@core-pages': `${__dirname}/node_modules/@enso-ui/ui/src/bulma/pages`,
                '@core-middleware': `${__dirname}/node_modules/@enso-ui/ui/src/middleware`,
                '@core-modules': `${__dirname}/node_modules/@enso-ui/ui/src/modules`,
                '@root': `${__dirname}/resources/js`,
                '@pages': `${__dirname}/resources/js/pages`,
                '@store': `${__dirname}/resources/js/store`,
                '@components': `${__dirname}/resources/js/components`,
            },
        },
    })

    .options({
        hmrOptions: {
            port: '3030',
        },
        processCssUrls: false,
        uglify: {
            parallel: true,
            cache: true,
            uglifyOptions: {
                mangle: true,
                compress: true,
            },
        },
    })
    .copyDirectory('resources/images', 'public/images')
    .sass('resources/sass/enso.scss', 'public/css')
    .sass('node_modules/@enso-ui/themes/bulma/light.scss', 'public/themes/light/bulma.min.css')
    .sass('node_modules/@enso-ui/themes/bulma/dark.scss', 'public/themes/dark/bulma.min.css')
    .js('resources/js/enso.js', 'public/js')
    .extract([
        '@fortawesome/fontawesome-free', '@fortawesome/fontawesome-svg-core',
        '@fortawesome/free-brands-svg-icons', '@fortawesome/free-regular-svg-icons',
        '@fortawesome/free-solid-svg-icons', '@fortawesome/vue-fontawesome', 'accounting-js',
        'axios', 'chart.js', 'chartjs-plugin-datalabels', 'css-element-queries', 'date-fns',
        'dropzone', 'file-saver', 'flatpickr', 'laravel-echo', 'lodash', 'popper.js',
        'pusher-js', 'quill', 'raven-js', 'textarea-caret', 'tiptap', 'tiptap-commands',
        'tiptap-extensions', 'tooltip.js', 'v-click-outside', 'v-tooltip', 'vue',
        'vue-quill-editor', 'vue-router', 'vuedraggable', 'vuex',
    ])
    .js('resources/js/tableExample.js', 'public/js')
    .js('resources/js/selectExample.js', 'public/js')
    .sourceMaps();

if (mix.inProduction()) {
    mix.version();
}

```
- The folders below must be kept until you update your app to use the new npm packages. Once you're using the new versions, you may safely delete them:
    - `resources/js/classes/enso`
    - `resources/js/components/enso`

- delete the following folders since the respective functionality was moved to @enso-ui/ui
    - `resources/js/core`
    - `resources/js/middleware`
    - `resources/js/modules/enso`
    - `resources/js/modules/importers`

- delete the following files since the respective functionality was moved to @enso-ui/themes
    - `resources/sass/extensions.scss`
    - `resources/sass/helpers.scss`
    - `resources/sass/flags.scss`
    - `resources/sass/v-tooltip.scss`

- update - `resources/sass/enso.scss` to match the one from `laravel-enso/enso` repo

- delete the following `resources/js/pages` subfolders (except for customizations!!):
    - `activityLog`,
    - `administration`,
    - `auth`,
    - `dashboard`,
    - `dataimport`,
    - `files`,
    - `how-to`,
    - `notifications`,
    - `system`

- delete the following `resources/js/routes` subfolders (except for customizations!!):
    - `administration`,
    - `system`,
    - `activityLog.js`,
    - `administration.js`,
    - `auth.js`,
    - `dashboard.js`,
    - `dataImport.js`,
    - `files.js`,
    - `howToVideos.js`,
    - `notFound.js`,
    - `notifications.js`,
    - `system.js`,
    - `unauthorized.js`

- delete the following `resources/js/store` subfolders:
    - `layout`,
    - `auth.js`,
    - `bookmarks.js`,
    - `layout.js`,
    - `localisation`,
    - `menus.js`,
    - `preferences.js`

- update the following files from the `resources/js` folder:
    - `enso.js`
    - `router.js`
    - `selectExample.js`
    - `store.js`
    - `tableExample.js`

- `composer install && composer update`

- `php artisan enso:upgrade`

- run `php artisan horizon:install`

- republish the resources: `php artisan vendor:publish --tag=horizon-assets --force`

- update the Horizon `gate()` method in the published `HorizonApplicationServiceProvider` to:
```php
{
    Gate::define('viewHorizon', function ($user) {
        return auth()->check() && $user->isAdmin();
    });
}
```

- if necessary, update `App\Exceptions\Handler` to include the new sentry reporting syntax

- update the sentry config and remove the `user_context` option which is now deprecated

- `yarn install && yarn upgrade`

- `canAccess` must be injected where it is used

- if you have customized Enso, use `patch-package` to reapply those customizations for each individual package. Note that when using yarn, the [postinstall-postinstall](https://github.com/ds300/patch-package#why-use-postinstall-postinstall-with-yarn) package is also needed.

- build

- replace all relative RouterView imports such as `const RouterView = () => import('../../../core/Router.vue');` with the package import `const RouterView = () => import('@core-pages/Router.vue');`

- replace relative routeImporer imports such as: `import routeImporter from '../modules/importers/routeImporter;` with the package import : `import routeImporter from '@core-modules/importers/routeImporter';`

- replace relative date-fns imports such as: `import format from '../../../modules/enso/plugins/date-fns/format;` with the package import `import format from '@core-modules/plugins/date-fns/format';` (notably `format`, `formatDistance`)

- comment out the import of the `tiptap-extensions` from `/resources/js/components/enso/vueforms/Wysiwyg.vue`

- in `resources/images` ensure you have `earthlink.svg` & `enso-favicon.png`

- when adding your own local routes that overwrite or reuse part or the core routes, ensure that
within the route file you expose only the `path` and the `children` properties. If you also set the `meta` property, that would result in having the core routes overwritten by your local routes vs having the local routes merged into the core routes.

- move the icon imports from `resources/js/core/structure/menu/icons/app.js` to `resources/js/app.js`

- Migrate all pages/components by looking at the [New Packages section](#new-packages).

- inject `i18n` and `errorHandler` everywhere they're used

## 2.16.3
Small bug fixes, composer & npm packages updates

## 2.16.2

### Improvements
- adds a new system for collection missing translation keys, optimizing the number of needed server requests
- moves the IO logic in its own package, `laravel-enso/io`
- refactors / improves the IO ui
- refactors DataImport / DataExport to make use of the new helpers available for IO Operations
- removes the chunk option from `config/enso/datatable.php`. The chunk is determined dinamically now
- fixes missing header bug in VueDatatable excel exports, on every sheet
- fixes exporting hidden columns (!visible) in vue datatable
- fixes icon rendering bug in menu manager table when using fa icons with other prefix than `fas`
- updates all Enso's tables to use the new cache feature

### To upgrade
- run `composer update`
- run `yarn run dev`

## 2.16.1
The public assets were removed from the git repo.

If you would like the same approach for your own project match the .gitignore file with the one from the main repo (the public folder in particular) and make a commit with the new file.

After run `git rm -r --cached ./`, perform a second commit and that's it.

Beware that if you do that you will have to compile the assets in the deployment process.

## 2.16.0
Starting with this version Enso gets native multitenancy support,
thanks to the our newest package [laravel-enso/multitenancy](https://github.com/laravel-enso/multitenancy)

### Improvements
- for more information on multitenancy, take a look at the documentation
- adds caching support for totals in tables; this can be have a great positive impact in large tables.
For more info check the [docs](https://docs.laravel-enso.com/packages/vue-datatable.html#caching-support)
- strengthens the user -> person -> company -> userGroup -> roles policies, getting ready for MT :D
- upgrades horizon to 2.0.x

### Bug Fixes
- fixes a bug in vue select when the selected value is (int) 0
- fixes a bug in typeahead when using the filter function. This bug affected the searchable functionality
- other minor bug fixes

### Upgrade steps:
- update in `composer.json`: `"laravel-enso/core": "3.7.*"`
- update your `database.php` config file and make sure that you have a `system` connection  that is also configured as default and an optionally `tenant` connection.  Use the file from the main repository as an example.
- run `composer update`
- run `php artisan enso:upgrade`
- update `CompanyFactory` with the one from the demo repository
- update `.env.example` && `.env.testing` if needed
- update the `horizon.php` & `datatable.php` configuration files with the ones from the main repository

## 2.15.3

### Improvements
- improves `vue-table` BE filtering
- makes `fullInfoRecordInfo` available in `vue-table` templates
- refreshes the table example page
- allows `Obj` properties to contain dash
- updates the default values in `config/enso/auth.php`
- makes the `position` field require a company to be selected, in People
- adds FE permissions check for company people management
- upgrades the filters (`vue-filter`, `vue-select-filter`, `date-filter`, `date-interval-filter`, `interval-filter`)
    - adds a `compact` prop
    - makes the filters of the same height in both compact and non compact mode
    - allows stacking of more filters horizontally
    - adds an `all` option for DateFilter
    - changes selection in `vue-filter` to `warning`

### Bug Fixes
- fixes filtering reporting bug in `vue-table`'s ui
- fixes a bug when using `fullInfoRecordInfo`
- fixes `money` format in `vue-table`
- fixes the `.is-naked` helper class for `.button`

### Upgrade instructions
- `composer update`
- `yarn upgrade`
- `yarn run dev`

## 2.15.2

### Changes
Starting now Enso supports custom password policies via config.

You have the option to configure the password's:
    - lifetime (in days)
    - length
    - min upper case letters
    - min numeric characters
    - min special characters
    - max login attempts per minute

If you leave the lifetime null or 0 the user will never be required to change his password.

Once the lifetime is configured the user will receive notifications upon login when he has less than 3 days until his current password becomes invalid.

### Bug Fixes
- fixes a bug when clearing unread notifications
- fixes a warning in `<password-strength>`

### Upgrade instructions
- run `composer update`
- run `php artisan enso:upgrade`
- publish the core configs if you want to customize the auth params
- configure in `.env` your desired password params -> see `config/enso/auth.php` for the available options

## 2.15.1
In this version we focused on greatly improving the assets compiling process. With the new configuration build times dropped by ~ 75% for production.

### Changes

#### General
- improves webpack.mix.js
    - enables use of multiple cores
    - disables [processCssUrls](https://laravel.com/docs/5.7/mix#url-processing)
    - enables [vender extraction](https://laravel.com/docs/5.7/mix#vendor-extraction)
- includes manifest.js and vendor.js in index.blade.php to support vendor extraction
- updates in all the js file (with the new linter / rules)

#### Core
- moves UserGroup pages to the publishing list
- adds AR and PT languages support in local date-fns i18n
- adds `manifest.json` and `vendor.js` to `index.blade.php` to make use of webpack's vendor extraction

#### Charts
- renames `get()` => `fetch()` in `<chart-card>`

#### Addresses, Comments, Documents, Discussions, CompanyPeople
- renames `get()` => `fetch()` in `<*-card>` wrapper

### Bugs
- fixes `<address-card>` refresh (`get` => `fetch`)

### Upgrade instructions
- update in `composer.json`: `"laravel-enso/core": "3.6.*"`
- run composer update
- delete your local `node_modules`, `yarn.lock`, `package-lock.json`
- update the following local files with the ones from the main repo
    - `webpack.mix.js`
    - `.eslintrc.js`
    - `package.json`
    - `.babelrc`
- run `yarn`
- compile
- run in tinker the following command:
    - `LaravelEnso\PermissionManager\app\Models\Permission::where('name', 'LIKE', 'administration.companies.contacts.%')->delete();` (it was a typo in the `enso:upgrade` command)

## 2.15.0

### Changes
This version aimed to allow direct association of users to companies via persons.
This will provide a good structure for creating users that will belong to different organisations (clients for instance)
and the related restrictions when accessing application's resources.

The old contacts structure is deprecated. The associated people are now called `company people`.

An upgrade command is provided that takes care of all the database structural updates and transforms the old
contacts / mandataries to company people.

#### Addresses, Comments, Discussions, Documents
- refactors the count update tracking

#### Companies
- removes deprecated command
- removes the deprecated contact request validation (including customization)
- removes `mandatary_position` from the table / form
- reorganizes the company form
- restricts the `mandatary` to the list of associated people
- creates the `adminstration.companies.people` structure
- limits the company selection when using the `CompanySelectController` for users that do not belong to `AdminGroup`
- reuses the `PersonSelectController` for company people
- updates the `people()` relation in `Company.php`
- removes the deprecated `contactFormTemplate` from `companies.php` config file
- updates the `CompanyFactory`
- removes the deprecated `ContactFactory`
- replaces the deprecated `/resources/js/components/enso/contacts/` components with `/resources/js/components/enso/companies/`
- updates the implementation of `accessories` in the `Edit.vue` page
- updates the routes
- replaces `ContactTest` with `CompanyPeopleTest`

#### Core
- updates the `Upgrade` command to take care of 3.3.* => ^3.4 upgrades
- refactors the role change authorization in `UserController`
- adds the `AdminGroupId` constant to the `UserGroup` model
- adds the `belongsToAdminGroup()` helper to the `User` model
- refines the user delete error messages
- updates the `UserSeeder`
- fixes a bug when having more than 2 level nested menus

#### Discussions
- fixes discussion delete

#### DataImport
- fixes cell sanitization
- fixes header normalization
- fixes tests

#### FormBuilder
- adds selected tab name to `_params` on submit
- fixes modal visibility in an edge case

#### People
- adds `PersonPolicy`
- adds `appellative` & `position` to `PersonSelectControllers`'s query attributes
- drops the `gender` column and adds a `gender()` helper that determines the gender by the `title` value; Adds a `isMandatary()` helper
- adds a `company()` relation to the `Person` model
- makes the form tabbed; adds `company_id` and `position` to the table / form
- updates the `PersonFactory`
- updates the implementation of `accessories` in the `Edit.vue` page
- updates the tests

#### Select
- fetches the option list when clicking on the `No options` label
- adds `cursor:pointer` to the `.select-value` class
- makes the request object (optional) available for the select controllers

#### StructureManager
- updates the stubs for select controllers and form pages

#### TrackWho
- adds return type to relations. This will help when requesting the relations in contracts

#### VueComponents
- refactors `accessories`; now it can use any kind of accessory
- updates `tabs` to emit the `selected` event when mounted

### Upgrade instructions - estimated time per project ~ 5min
- update in `composer.json`: "laravel-enso/core": "3.5.*"
- run `composer update`
- run `php artisan migrate`
- run `php artisan enso:upgrade`
- update `CompanyFactory` and `PersonFactory` and `UserSeeder` with the ones from the packages
- remove `ContactFactory`
- remove `/resources/js/components/enso/contacts/`
- remove `Contact` from `config/enso/searchable.php`

Note:
If you customized the company / person form / table / pages you will have to manually update them accordingly...

## 2.14.1

### Bug Fixes
- fixes header normalization in Data Import
- fixes the role configurator
- adds the missing searchOperator from datatable config that was breaking the table search
- fixes tabs position in formbuilder to properly display select's dropdown
- updates structure manager's from create / edit stubs for `enso-form`
- removes a redundant test in Searchable that was causing problems on certain env's
- prevents form submisison when used in a form for `file.vue`

### Improvements
- adds an exception on export when another export is running for the same user / table
- adds a `compact` prop to `vue-filter`
- adds translations for the tutorial navigation buttons

### Note
The Documentation is up to date now

## 2.14.0

### Changes
This is one of the biggest releases until now, with changes such as the complete rewrite of the Data Import package, the rewrite and improvement of the DataTable Export functionality, enhancements and new functionality for the VueForm and much more.
The improvements brought to the DataTable Export and the DataImport now allow the export of practically unlimited records from a datatable, as well as the import of xlsx files limited only by your ability to create them and the limitations of the file format.
That's not all though, as the new mechanisms also become much much more efficient due to the parallelization of the operations. This is made possible by leveraging Laravel's queueing facilities and impressive load balancing.
Together with the refreshed web socketed operations' progress reporting we now have hugely powerful, high throughput solutions for I/O operations.
This is yet another step towards our vision for Enso and rest assured, there is more to come.

#### Core
- adds IO structure for monitoring background export/import operations progress in real-time (needs websockets). It will soon be refactored and extracted to its own separate package
- fixes the global search on medium screen sized devices
- refactors the request management helpers
- adds params support for translations, thanks to @jlsjonas
- fixes translation for the `auth` layout
- adds a `shortNumber` filter ( `{{ 1000 | shortNumber }} // 1k`)
- globally adds the `font-awesome-layers` component under the name of `fal`
- both the `dataimport` and `companies` packages are now required by `core` and are no longer optional

#### DataExport
- adds `type`, `entries`, `status` and `created_by` columns to the table
- uses the `CreatedBy` trait
- integrates with the new background operations management system (IO) for real time progress in the FE

#### DataImport
- completely redesigned the package and import philosophy. Adds support for a virtually infinite number of rows that can imported in the same import with very low memory consumption, by splitting the import file in chunks and processing them in queued jobs
- adds queue management
- generates a downloadable xlsx rejected rows summary if there are import validation errors. The summary has the same structure as the import file with an extra column (on each sheet) that will describe all the validation errors for each row. This will streamline the import operations when dealing with large files
- improves local (dev's) import and validation classes
- adds `before` and `after` hooks which are available in the importing process
- integrates with the new background operations management system (IO) for real time progress in the FE
- comes with a new `import-uploader` component that can be placed anywhere in the applications for local imports

#### Helpers
- enhances the `Obj` class. Now it can receive any object or associative array, including Laravel collections, and even Models with loaded relations.
- changed the `Obj@get($key)` method to return `null` for an unset `$key`, instead of throwing an exception
- enhances the Enum by reordering the data source priority. Take a look at `LaravelEnso\Examples\app\Enums\SeniorityEnum` for an example

#### FormBuilder
- adds the `tabs` property to the form template root. If provided, it will require a `tab` property for each section, which will represent the tab's label. The sections will be grouped in tabs using their given labels
- the delete modal has the commit button focused by default
- exposes a series of getters/helpers from `vue-from` and `enso-form` that can be accessed via `$refs`:
    - computed:
        - `data` - represents the whole object
        - `customFields` - represents  custom fields array
        - `errors` - represents the errors object
    - methods
        - `formData()` - returns the params that are sent to the server on POST / PATCH
        - `field(field)` - returns the field object for a given label
        - `param(param)` - returns the specified param from the optional `params` object
        - `routeParam(param)` - returns the route param from the `routeParams` object
        - `fetch()` - form's fetch method for getting the template

#### VueComponents
- removes the deprecated `MorpableContainer`
- adds a new `enso-tabs` component. The old `tabs` component is visually limited to the Bulma available options. `enso-tabs` has less props and displays the custom tabs used in the Files menu, the `accesories` component and in `vue-form` (new!)
- adds compact mode to `accesories`

#### VueDatatable
- adds practically unlimited excel export functionality by greatly improving the table fetcher. The whole process is done in the background and uses a small amount of memory. You should consider using appropriate values for the configuration options `enso.datatable.exports.timeout` and for the `queues.connections.yourConnection.retry_after`
- improves the builder logic and reusability
- optimizes the Builder for date / enum / translatable computing
- renamed the `translation` template param to `translatable`
- the (delete) modal accepts `shift-enter` as a keyboard shortcut for the commit action
- changes the way actions are processed. Now, in the `CustomAction@process` class / method only one `$row` at a time will be available
- adds options for customizing the export & notification queues
- integrates with the new background operations management system (IO) for real time progress in the FE

### Upgrade instructions - estimated time per project ~ 10-15min
- update in `composer.json`: "laravel-enso/core": "3.4.*"
- from `composer.json`, remove the packages:
    * "laravel-enso/companies"
    * "laravel-enso/dataimport"
- run `composer update`
- run `php artisan migrate`
- run `yarn upgrade`
- run `yarn run dev`
- run `php artisan enso:upgrade`
- add the new route in your `routes/channels.php` file
    ```php
    Broadcast::channel('operations.{userId}', function ($user, $operationId) {
        return (int) $user->id === (int) $operationId;
    });
    ```
- in your `config/queue.php` file make sure that you set `retry_after` to a higher value for the imports / exports connection (we are using 1800)
- update the configuration files with the newly introduced options:
    * `config/enso/imports.php` with `vendor/laravel-enso/dataimport/src/config/imports.php`
    * `config/enso/datatable.php` with `vendor/laravel-enso/vuedatatable/src/config/datatable.php`
- configure your `config/horizon.php` to make sure that you have the appropriate queues for both local and production envs. You can use the config from this repo as an example.
- refactor your import classes and validators to match the new structure
- if necessary, in your table templates, rename the attribute `translation` to `translatable`
- sync `phpunit.xml` with the one from the main repo

## 2.13.17

- fixes small bugs
- upgrades date-fns to the latest alpha

To upgrade existing projects:

- run `composer update`
- update in your package.json `"date-fns": "^2.0.0-alpha.7"`
- run `yarn install`
- update in `config/enso/config.php` `jsDateFormat => 'dd-MM-yyyy'`
- read [this](https://github.com/date-fns/date-fns/blob/master/docs/unicodeTokens.md)
- update in your code the date format [accordingly](https://date-fns.org/v2.0.0-alpha.26/docs/format)

## 2.13.16

### Changes and upgrade instructions:

#### General
- renames `initialised` to `ready` in `Auth.vue`, `activityLog/Index.vue`, 'teams/Index.vue`. If you were using this flag be sure to update your local code.

#### VueDatatable
- adds label and tooltip support for row buttons
- renames `getData()` to `fetch()`. If you were calling `this.$refs.table.getData()` in the code be sure to rename it

#### FormBuilder
- adds template fetching logic VueForm similar to VueTable
- adds EnsoForm for using VueForm in the Enso environment. VueFormSS is be deprecated and must be replaced with EnsoForm. For existing projects you can safely search & replace all instances of `vue-form-ss` with `enso-form` and `VueFormSS` with `EnsoForm`
- adds & refactors field helpers in VueForm / EnsoForm:
    - `field(value)`
    - `param(param)`
    - `routeParam(param)`
    - `customFields` - computed property

To upgrade besides the above notes you must manually bump the core version in your composer.json:
    - "laravel-enso/core": "3.3.*"

Run `composer update`, `yarn upgrade`, compile and enjoy





## 2.13.15
- fixes the default spa redirect to allow Laravel routes caching see [#169](https://github.com/laravel-enso/Enso/issues/169)

Upgrade steps:

- update `telescope.php` with the one provided in the project
- in `web.php` file change the SPA redirect from

```php
Route::get('/{any}', function () {
    return view('laravel-enso/core::index');
})->where('any', '.*');
```

to

```php
Route::view('/{any}', 'laravel-enso/core::index')
    ->where('any', '.*');
```

## 2.13.14
- upgrades telescope to 1.x
- minor improvements
- minor bug fixes

## 2.13.13
- added support for using hasMany relations to determine selected values in the formbuilder
- dropped the `roleList()` helper from the `HasRoles` trait (as a consequense of the above)
- adds discussions tests
- adds ModalCard.vue
- fixes many small bugs

For existing projects publish the `discussions-factory` and add the test suite to phpunit.xml, if applicable

## 2.13.12
- added wysiwyg field to vue-select based on tiptap
- upgrades telescope, less bugs

For existing projects:

- run `yarn add tiptap tiptap-commands tiptap-extensions`
- compile, including enso's light & dark themes
- update in telescope.php `Watchers\RequestWatcher::class => env('TELESCOPE_REQUEST_WATCHER', true),`

## 2.13.11
- from now on Enso ships with only two themes, a light one and a dark one. If you enjoyed bulmaswatch it's pretty easy to keep the old functionality in place, you just have to customize the `themes.php` config file, the `themeSelector.vue` component and the local `webpack.mix.js`
- the vue select was improved visually and extended with a `readonly` prop
- lots of minor fixes

Upgrade steps:
- run `composer update; yarn upgrade`
- run `art vendor:publish --tag=enso-preferences --force`
- manually overwrite the `config/enso/themes.php` config file with the one provided by the core package
- update `webpack.min.js` accordingly - you can use the one from this repo
- run `php artisan enso:preferences:clear`
- compile & enjoy (you should compile the themes at least the first time -> uncomment the two lines from webpack.js)

## 2.13.10
- improved searchable; added tests
- added `nullLast` sorting option to vuedatatable
- fixed a bug in vueform when using a different id key in edited models
- improves the menu behaviour (auto toggle on parent menus)

For existing projects check the repo's `phpunit.xml` file and make sure you have all the test suites for your instance.

Note: temporarily disable the `RequestWatcher` in telescope.php (`Watchers\RequestWatcher::class => env('TELESCOPE_REQUEST_WATCHER', false)`) until the problem will be fixed -> https://github.com/laravel/telescope/pull/357

## 2.13.9
- adds categories filtering for searchable

## 2.13.8
- fixes searchable with multiple words
- improves menu behavior laravel-enso/core#80
- adds telescope back for local. If you need it in production be sure that you have it in the right section in composer.json

## 2.13.7
- adds tests for people / company / company contacts
- fixes bugs

Note: For existing projects replace the old ContactFactory with the one provided by the Companies package.

## 2.13.6
- adds comments to company's edit form
- updates `Dropdown.vue`, now it uses `em` instead of `px` for sizing
- improves all filters
- improves toastr
- refactors vuecomponents

## 2.13.5
- major FE refactor for `vue-forms`. Docs update soon but don't worry, should be backward compatible
- lots of minor bug fixes

## 2.13.4
- now the contacts structure is a part of companies. The old package will be no longer maintained. If you have already contacts make sure that you migrate them before upgrading...

Steps for upgrade:

- `composer remove laravel-enso/contacts`
- update in componse.json `"laravel-enso/companies": "1.1.*",`
- `composer update`
- `php artisan migrate`
- `rm config/enso/contacts.php`
- remove the `Contacts` trait from `App\User`

## 2.13.3
- adds Telescope and drops debugbar
- adds `Uploads` section to the `Files` menu
- small improvements to the `Files` menu
- adds a `storageLimit` option in the `enso/files.php` config
- droppes deprecated columns

Upgrade an existing project:
  - `composer require laravel/telescope`
  - remove `"barryvdh/laravel-debugbar"` from `require-dev` in your composer (optional)
  - `composer update`
  - `php artisan telescope:install`
  - `php artisan migrate`
  - `php artisan enso:upgrade`
  - if used, remove `\Debugbar::disable();` from your `AppServiceProvider`'s `boot` method
  - Add `App\Providers\TelescopeServiceProvider::class,` to the Application Service Providers in `config/app.php`

  Please also note that telescope has a dependency on the `ext-bcmath` php extension

## 2.13.2

- improved activityLog. For existing projects **update** the syntax in the `protected $loggable` property for relations from `[Model::class, $attribute]` to `[Model::class => $attribute]` if any local models are using that. Adds optional `$loggedEvents`
- improves searchable
- adds `fixed-width` for menu icons
- fixes some UI bugs

## 2.13.1
- minor bug fixes
- improves search to work with model relations
- adds `DateFilter.vue` - implemented in Files menu

## 2.13.0

### General
This version greatly improves the permission management system by simplifiyng parts of the core structure and generally allowing for more flexibility.

It also adds a set of changes that widen convention based matchings (for routes, parameters, models, etc.) while reducing a significant amount of lines of code and improving readability.

The permissions table provides all the needed information when checking user access for both routes and menus. That said, the `menu_role` pivot table was dropped as it's no longer needed. The menus section from the role configurator was also dropped and the UI streamlined.

The menu table was improved by replacing the `link` column, that was previously string and stored the permission name, with `permission_id` (nullable for parent menus).

The `Permission Groups` were also dropped (menu, table, relation to permissions). The grouping for permission is determined dynamically based on the route name prefixes. This permits  any type of nested routes structure and removes the previous restriction of having to provide the same number of depth levels for all the route subgroups. Now we can have `administration.companies.routeNames` and also `administration.companies.contacts.routeName` and the improved interface will handle this structure.

The frontend routing was adjusted slightly to better match the backend routing, in the sense that all the route parameters are now named after the model instead of the generic `id`  (for instance, `adminisration/users/:id/edit` became `administration/users/:user/edit`) similar to Laravel conventions.

Read all the notes below before jumping to the `Upgrade steps`.

### AddressManager
- removed the `requestValidator` property from `addresses.php` config file (you may remove this from your local config)
- to provide your own request validator create a class that implements the `ValidatesAddressRequest` contract and update the binding to the contract into a service provider

    ```php
    $this->app->bind(
        ValidatesAddressRequest::class, MyAddressRequestValidator::class
    );
    ```

### Charts
- added i18n to `ChartCart.vue`. Now the labels, legends and data series are translated.
- added `fillBackgroundOpacity` in the `charts.php` config file.
- rearranged the default color order.

### CommentsManager
- refactored the back-end
- to provide your own, custom, `CommentTagNotification`, create a notification that implements the `NotifiesTaggedUsers` contract and update the binding to the contract into a service provider

    ```php
    $this->app->bind(
        NotifiesTaggedUsers::class, MyCustomNotification::class
    );
    ```

### Companies
- removed the `requestValidator` property from `companies.php` config file (you may remove this from your local config)
- to provide your own request validator create a class that implements the `ValidatesCompanyRequest` contract and update the binding to the contract into a service provider

    ```php
    $this->app->bind(
        ValidatesCompanyRequest::class, MyCompanyRequestValidator::class
    );
    ```

### Core
- removed deprecated commands (`enso:update`, `enso:track-who:update`, `enso:filemanager:upgrade`)
- renamed `enso:clear-preferences` to `enso:preferences:clear`
- renamed `enso:update-global-preferences` to `enso:preferences:update-global`
- added an `enso:upgrade` command for v2.13.x - update forms, pages, tables and structure migrations
- replaced `implicitMenu` with `implicitRoute` in the store
- renamed the `core.index` route to `core.home.index`
- refactored the frontend sidebar / menu / menuItem Vue components

### FormBuilder
- now you can disable the back button through the `actions` helper
- refactored action computing
- added a `routeParams` bag useful for nested routes or custom contexts. From now on, the model's id will be available here in the edit forms
- updated the `vue-form` component to work with model matched route params / segments
- improved the `vue-form-ss` component by adding default `routeParams`

### MenuManager
- removed the `link` column and added `permission_id` from the `menus` table
- updated the forms, pages, table and the structure migration
- refactored the menu tree generation using the `permissions` table instead of the deprecated `role_menu` table
- updated the factory

### People
- removed the `requestValidator` property from the `people.php` config file (you may remove this from your local config)
- to provide your own request validator create a class that implements the `ValidatesPersonRequest` contract and update the binding to the contract into a service provider

    ```php
    $this->app->bind(
        ValidatesPersonRequest::class, MyPersonRequestValidator::class
    );
    ```

### PermissionManager
- dropped the deprecated `PermissionGroup` structure
- dropped support for `ResourcePermissions`
- updated the forms, pages, table and the structure migration

### RoleManager
- dropped the `menus` relationship from the Role model

### StructureMigration, CLI
- removed the deprecated `PermissionGroup` creation / support. Now the `permissionGroup` option is used only for the route prefix. This resulted in a substantial code cleanup for both the CLI and StructureMigration
- renamed `link` to `route` in the array menu definition
- updated the table writer with the new template changes - updates `getTableData` route to `tableData`
- updated the crud controller to generate the `'param' => ['model' => $model->id]` respose on storing new models
- removed `:route-params=....` from the create and edit page stubs
- updated the FE routes generation to use the model name param insteand of `id`
- added the option to generate the assets without performing validation

### VueComponents
- added a `keep-alive` boolean prop for `Tab.vue`

### VueDatatable
- `readSuffix` was renamed to `dataRouteSuffix` and it's now optional, being defined globally in the `datatables.php` config file, with a default value of `tableData`. If needed, you may overwrite it per each table template
- added a 'highlight' option to the config that defaults to 'has-background-info',

### Upgrading existing projects

#### Important Notes
- make sure you read all of the above.
- the upgrade steps presented below will work only for Enso **v2.12.8**. If you are not already at this version, make sure that you upgrade to v2.12.8 before jumping to v2.13.x

#### Upgrade steps
- update in your `composer.json`: "laravel-enso/core": "3.2.*",
- run `composer update`
- run `php artisan vendor:publish --tag=menus-factory --force
- run `php artisan vendor:publish --tag=roles-seeder --force
- run `php artisan enso:upgrade`

**search & replace**

- search the whole project for `protected $permissionGroup` and remove the property from all structure migrations (optional)
- search for `getTableData` and replace it with `tableData` in all the route files and structure migrations
- search for `readSuffix` in your table templates and remove it if you want to use the global `dataRouteSuffix` from the config or replace it with `dataRouteSuffix` if you need a custom one
- add the `'dataRouteSuffix' => 'tableData',` line in your `config/enso/datatable.php` config file
- search for `'link' => '` and replace it with `'route' => '` in all your structure migrations
- search for `'id' => $` in all your crud controllers (store() methods) and update the returned array from
`'id' => $model->id,` to `'param' => ['model' => $model->id],` where `model` will correspond to the according path segment (model name)
- search for `:id` in all your frontend routes and replace `id` with `model` where model is the actual camelCase model, matched with the one from the backend route.
- search for `:route-params="[$route.name, null, false]"` in your 'Create' pages and remove it. Now the vue-form-ss defaults to this. (optional)
- search for `:route-params="[$route.name, $route.params.id, false]"` in your edit pages and remove it. (optional)


## 2.12.8
- mostly a BE refactor
- some deprecated classes where removed
- minor bugs fixes
- minor new improvements
- dependencies were updated

UPGRADE:

make sure that `config/form.php` contains the new `back` button. Look here for the format - `vendor/laravel-enso/formbuilder/src/config/forms.php`

## 2.12.7

### Important
- updated `QUEUE_DRIVER` key to `QUEUE_CONNECTION` in `config/queue.php`
- updated `SENTRY_DSN` to `SENTRY_LARAVEL_DSN` in `config/sentry.php`

### Fixes & improvements
- added a `readonly` boolean prop to `vue-filter`
- fix: removes the first (default) `selected` emitted event in tabs
- added `highlight(dtRowId)` & `clearHighlighted()` helpers to the FE `vue-table` api
- improved `vue-form-ss` to use the `params` prop in the template fetching reuqest
- fixed publsih tag in companies

## 2.12.6
- vuedatatable's `ModelTable` class now provides a `templatePath()` method
- added configs for customizations in people and companies
- fixed bugs in impersonate and teams
- improved the customization for addresses
- updated composer & npm deps

To update an existing project change in `composer.json`: "laravel-enso/addressesmanager": "2.5.*"

## 2.12.5
- improved menu's animations
- added a `compact` option for documents manager where files can be seen in the old format
- some minor bug fixes

## 2.12.4
- added delete restrains/cascading options for the morphable packages - Addresses, Comments, Contacts, Discussions and Documents. To make use of the add in the local configs `'onDelete' => 'type'` where type can be `cascade` or `restrict`
- improved the bookmarks, now we can unstick the first bookmark when it's single
- fixed a bug in select, now the selection can be deselected in single mode
- hided the vue select dropdown's scrollbar
- added missing exception import in companies / people models
- hided the menu's scroll bar
- added scroll to settings

## 2.12.3
- bug fixes for v2.12.x

## 2.12.2
- improved the factories & seeders. `PersonSeeder` was removed
- improves comment and user tests

## 2.12.1
- adds `has-background-light` on most of the focusable elements in pages
- updates fonts for the *clean* theme

## 2.12.0

Facing our latest challenges we decided to change the way users are handled in Enso by introducing a new structure of *people*. This was the main objective of this upgrade.

Some of the people will be users (all users are people), some can be contacts (soon), some can be clients or employees, and some can be of all types at once. This structure will handle all the personal information for persons that are relevant to the app.

The second objective was cleaning up and improving the code, trying to make everything simpler and more consistent. We tried to rename what was was confusing, to move logic to where it belongs and so on.

The majority of tests were also improved.

### Upgrade steps
For existing projects we created an upgrade command that will take care of most of the changes, like migrating the current user table into two tables, users & people, and so on.

Make sure you have a backup of your database before starting. If you find any problems use the issue tracker to let us know.

- update `composer.json` dependencies:
    - "laravel-enso/addressesmanager": "2.4.*",
    - "laravel-enso/commentsmanager": "2.4.*",
    - "laravel-enso/companies": "1.0.*",
    - "laravel-enso/contacts": "2.3.*",
    - "laravel-enso/dataimport": "2.5.*",
    - "laravel-enso/discussions": "1.1.*",
    - "laravel-enso/documentsmanager": "2.4.*",
    - "laravel-enso/how-to": "2.2.*",
    - "laravel-enso/teams": "1.0.*",
- run `composer update`
- run `php artisan enso:upgrade`
- run `php artisan migrate`
- run `php artisan enso:upgrade` (again, don't ask :) )
- run `php artisan enso:update-global-preferences`
- run `php artisan enso:track-who:update`
- read the individual package changes below, and where you find upgrade instructions follow those steps.
- run `yarn dev` / `npm run dev`

Note: The upgrade command will do the following:
- rename migrations to match the new names (for example the owner related migrations)
- rename the `owners` & `owner_role` tables and relevant relation columns
- prepares the `users` table to work with `people`
- splits users data into `users` and `people`
- removes all the deprecated permissions and renames one that were changed (`selectOptions` => `options` and so on)
- updates the menus to reflect the new structures;

### ActionLogger
#### Changes
- renamed the `HasActionLogs` trait to `ActionLogs`
- improved test

#### Upgrade
This change should not affect existing projects.

### ActivityLog
#### Changes
- renamed the `LogActivity` trait to `LogsActivity`
- the logger will not attempt to persist data when there is no authenticated user - this was causing problems when using seeder / playing in tinker etc

#### Upgrade
Search in the whole project for `LogActivity` and replace it with `LogsActivity`.

### AddressesManager
#### Changes
- **changed how the morphable relation is handled** <a id="morphable"></a>
- the front-end component works now takes the destination model's *classname* instead of an alias
-  the `addressable_type` and `addressable_id` are dynamically assigned in the form object inside the `AddressForm` component
- the index request is now validated and helps the dev properly configure the front-end component
- as a result of these changes:
    - the back-end logic is more natural without having to create a custom store method
    - there is no need for the `addressable` key from the `addresses.php` config, it can now be removed
    - the `ConfigMapper` was deprecated and removed

- an observer was added that will automatically set the first added address as the default
- the `countriesSelectOptions` route/permission was renamed to `countryOptions`

#### Upgrade
To upgrade, manually replace the provided `type` property where the front-end component is used, replacing the old alias with the mapped class from the `addresses.php` config. Afterwards, remove the `addressable` key from the config. (see [this change](https://github.com/laravel-enso/Enso/commit/be5743c80bf028468ae5dbf30956b5c87d30c634#diff-c55ea2ae73bcf4f5d68ad75da15d5546) for an example)

### AvatarManager
#### Changes
- improved tests

#### ToDo
- this package needs a refactor to exclude the edge cases where users don't get a generated avatar and the front-end breaks

### CommentsManager
#### Changes
- upgraded the way that the *morphable* relation is handled similar to [AddressManager](#morphable) was changed
- added a publishable `CommentFactory`
- improved validation
- dropped the `TaggableUsers` structure (controller, response, route/permission) in favour of the core's `UserSelectController`
- improved the tests

#### Upgrade
The upgrade steps are similar to [AddressManager](#morphable)

### Companies (*New*)
#### Features
- this package will handle company management in Enso
- full crud / menu
- addresses, contacts, documents, discussions and comments
- provides a publishable `CompanyFactory`

#### Installation
It comes by default in an fresh Enso. To install it in an existing project:
 - `composer require laravel-enso/companies`
 - `php artisan migrate`
 - `php artisan vendor:publish --tag=companies-assets`
 - `yarn dev` / `npm run dev`
 - `php artisan vendor:publish --tag=companies-factory` (optional)
 - `factory(LaravelEnso\Companies\app\Models\Company::class, xx)->create()` (optional)

#### ToDo
Plans for the near future:
- extend it to support customizations through publishable form and table templates
- customize validation rules through the config
- add a dedicated *contacts* structure based on `People`

### Contacts
#### Changes
- upgraded the way that the *morphable* relation is handled similar to [AddressManager](#morphable) was changed
- improved the `ContactFactory`
- improved the request validations
- improved tests
- changed the form icon to a more relavant one

#### Upgrade
The upgrade steps are similar to [AddressManager](#morphable)

### Core
#### Changes
- transformed / renamed the old `Owner` into `UserGroup`
- dropped personal information from the users table, except the email needed for login
- integrated the `User` with the new `Person`
- `selectOptions` routes were renamed to `options`
- added missing `themes` config in `AppServiceProvider`
- moved `teams` in a dedicated package
- updated back-end & front-end to work with the new `people` structure
- added `user_id` to fillable in `Preference`
- improved user policy
- removed the `ownerModel` from config
- improved `UserFactory`
- added publishable `UserGroupFactory`
- added a default order for `Dashboard`, `Administration`, `System`, `Users` & `UserGroups` menus
- renamed *historyTabs* into *bookmarks* and enhanced the store logic
- droped for the moment support for the `Touch` layout. If it will be of any interest in the future we can look again in this direction
- added an `enums` key in vuex store
- replaced the use of deprecated `$bus` with `$root` for vue events
- refactord the notifications front-end logic
- adds translation to typeahead labels in `Search.vue`
- improved tests
- **added the `Upgrade` command**

#### Upgrade
- replace the use of `Owner` with `UserGroup` if the case
- replace `this.$bus` with `this.$root` where you emit/listen to events
- remove the `ownerModel` key from `enso/config.php`

### DataExport
- makes the `created_by` nullable

### DataImport
- changed the issue summary icon
- added a default order for the menu in the structure migration
- changed the default testing structure from *owner* to *userGroup*
- improved the tests

### Discussions
#### Changes
- upgraded the way that the *morphable* relation is handled similar to [AddressManager](#morphable) was changed
- improved validation
- dropped `TaggableUsers` structure (controller, response, route/permission) in favour of the core's `UserSelectController

#### Upgrade
The upgrade steps are similar to [AddressManager](#morphable)

### DocumentsManager
#### Changes
- upgraded the way that the *morphable* relation is handled similar to [AddressManager](#morphable) was changed
- improved validation

#### Upgrade
The upgrade steps are similar to [AddressManager](#morphable)

### Examples
- updated the provided import to work with `UserGroup`
- refactored the `ExampleFactory` and `SeniorityEnum`

### FileManager
- improved the tests
- added a default menu order

### FormBuilder
- enhanced the use of selects in templates. Now the `options` property can be provided with and `Enum`
- also strengthened the validations for selects
- added traits helpers for tests: `CreateForm`, `EditForm` & `DestroyForm`
- updates the switch css class form `is-success` to `is-info`

### Helpers
#### Changes
- adds a `null` default return in `Enum@attributes()`
- renames the `IsActive` trait into `ActiveState`

#### Upgrade
Search in the whole project for `IsActive` and replace it with `ActiveState`, mind the casing.

### HistoryTracker
- improved test

### Impersonate
- improved tests

### Localisation
- added a publishable `LocalisationFactory`
- improved tests

### LogManager
- renamed `canBeSeen` to `visible` for the returned response
- added a reload control on the log card
- improved the tests

### MenuManager
- added missing `parent_id` in request validator
- improved `MenuFactory`
- improved tests

### Notifications
- cleaned up things in the controller
- renamed routes/permissions
- replaced the use of `vm.$bus` with `vm.$root`
- improved the tests

### People (*New*)
#### Features
- this package will handle people management in Enso
- full crud / menu
- multiple addresses
- a publishable `PeopleFactory`
- `Genders` and `Titles` enums.

#### Installation
It comes by default in an fresh Enso. To install it in an existing project follow the main upgrade steps provided above.

#### ToDo
Plans for the near future:
- extend it to support customizations through publishable form and table templates
- customize validation rules through the config

### Select
#### Changes
- added a default limit of 100 to the backend builder
- renamed `optionsLimit` prop to `limit` for the `VueSelect` component and makes it optional
- renamed the default placeholder from `Please choose` to `Choose`
- added support for nested `$queryAttributes`. Check the `UserSelectController` for an example ;)

#### Upgrade
Replace in all instances where the component is used `optionsLimit` prop to `limit`. The prop being optional, the impact is minor even if the prop is not renamed

### StructureManager
#### Changes
- changed the default css class for edit & create pages to `<div class="column is-three-quarters-desktop is-full-touch">`
- renamed the `selectOptions` permission/route to `options`
- refactored test

#### Upgrade
In order to have a consistent look search in the app for `<div class="column is-three-quarters-desktop">` and replace it with `<div class="column is-three-quarters-desktop is-full-touch">`

### RoleManager
- fixes search in main table
- fixes `SupervisorId` constant

### Teams (*New*)
- initially part of the *core*, the structure was moved in its own package
- adds missing loading flag in `Index.vue`

#### Installation
It comes by default in an fresh Enso. To install it in an existing project:
 - `composer require laravel-enso/teams`
 - `php artisan migrate`
 - `php artisan vendor:publish --tag=teams-assets`
 - `yarn dev` / `npm run dev`

### TrackWho
- changed the traits to work only when the user is authenticated
- updated the `TrackWho` resource for the new core
- improved tests

### TutorialManager
#### Changes
- added a publishable `TutorialFactory`
- refactored the `Placement` Enum, positions start at 1 now.
- improved tests

#### Upgrade
Run this query in MySql: `update tutorials set placement = placement + 1`

#### VueComponents
- corrected typo in typeahead prop: `notResults` => `noResults`

### VueDatatable
- added support for nullable enum columns
- added a trait for tests: `DatatableTest`

## 2.12.0-beta

You definately shouldn't update to this version. In the next days we will refine the upgrade process and commit a new version with the full changelog. Stay tuned...

## 2.11.13
Improves history tabs. When updating existing apps use the delete button to clear previous tabs from the local storage to fully make use of the new behavior.

## 2.11.12

After a thorough analysis we decided to slighly change the behaviour of `TrackWho`. In all the traits `auth()->user()->id` was changed to `optional(auth()->user())->id`. This way we allow easier tests, seeders, tinker playing etc., on models that use one ore more of the three traits. In conjunction with this move, all the tables that have `created_by` should update the column to be `nullable()`. For Enso's tables we added a command for this `enso:track-who:update`
- removes unnecessary logic from `UserSeeder` and `OwnerSeeder`
- fixes tabs/custom tabs css

Upgrade steps:
- run `composer update`
- run `php artisan enso:track-who:update`
- update user and owner seeders with the ones from `laravel-enso/core` if they are not customized already (optional)

## 2.11.11
- fixes team filtering and updating bugs
- adds `scopes` to searchable models
- replaces `uniqid` with `Str::random(40)` for avatar generation
- throws and error in dataimport when importing blank sheets
- minor fixes in examples

## 2.11.10

- adds the new searchable package. Users have now the ability to search from a central place to any model from the application that is defined in the searchable config.

## 2.11.9

### Changes

#### Main project
- removes the users table migration from the main project - this migration is included in the core package
- updates composer and npm dependencies

#### Core
- improves the progress bar
- removes opacity from `.raises-on-hover`
- improves `GuestState`'s extensibility laravel-enso/core#69
- adds `touch` route to excluded list for history tabs
- updates user & owner seeders
- updates history to false in default preferences
- adds `created_at` in user & owner table
- adds morphable traits back to the owner until having a proper example structure for this packages

#### Contacts
- adds `created_at` in main table

#### FormBuilder
- adds `dateFormat` attribute in `forms.php` config file
- automatically converts `datepicker` field types to the default (config) format if no specific format is provided in the field's `meta` array

#### Impersonate
- fixes tests laravel-enso/impersonate#5

#### Localisation
- removes `updated_at` from the main tables.

#### MenuManager
- removes `updated_at` from the main tables.

#### PermissionsManager
- removes `updated_at` from permissions and permissions groups tables.

#### RolesManager
- removes `updated_at` from the main tables and adds the default menu instead.
- improves `RoleSeeder`

#### StructureManager
- fixes generation for multi word models

#### TestHelper
- removes max execution time laravel-enso/testhelper#2

#### VueDatatable
- adds `notExportable` option
- makes `ExportExcel` dispatchable

#### VueComponents
- fixes custom tabs colors
- updates info box to play nice with .raises-on-hover

### Updating existing projects
- `composer update`
- publish the above mentioned seeders if needed
- `yarn dev`

## 2.11.8

- refactors all controllers to extend `Illuminate\Routing\Controller`
- adds morphable models traits in `App\User` instead of `Core\User`;
- excludes auth routes from history tabs
- fixes teams edit/store form validation handling

## 2.11.7

- fixes `ProgressBar`'s position
- makes pages layout consitent. All tables have now `class="box is-paddingless raises-on-hover is-rounded"` and all forms class="box raises-on-hover animated fadeIn"
- tweaks navbar and aside shadow
- removes the ` Index` termination from index pages title (fe routes)
- fixes laravel-enso/structuremanager#10
- moves the following packages from core composer json to the project's composer json: "addressesmanager","commentsmanager","contacts","controlpanelapi","dataimport","discussions","documentsmanager","how-to"

Upgrade: apply [these](https://github.com/laravel-enso/Enso/commit/daa1d5b1473c800cbdde1fcbd91249765bd2acd4#diff-b5d0ee8c97c7abd7e3fa29b9a27d1780) changes to `composer.json`, followed by a `composer update`

## 2.11.6

### Improves History Tabs
- adds a clear control
- prevents `notFound` and `unauthorized` for being pushed to the history tabs
- integrates with vuex and saves / loads configuration to / from localStorage

## 2.11.5

- adds `showQuote` to core's config (`config/enso/config.php`), a boolean flag that allows showing or disabling the home screen
- fixes history tabs title
- minor refactors

## 2.11.4

- makes history tabs draggable
- replaces intro.js with driver.js.
- fixes some inconsistencies in dataimport -> templates
- to upgrade an exising project run
    - `yarn add driver.js vuedraggable`
    - `yarn remove intro.js`
    - `yarn dev`

## 2.11.3

- adds history tabs for the default layout. Users can control the history mode from the settings bar.
- fixes some small bugs
- small refactoring for the store
- adds `enso:update-global-preferences` command

To upgrade an existing app after `composer update` run `php artisan enso:update-global-preferences' and you're done.

## 2.11.2

- rename `/resources/js/core/structure/settings/` to `/resources/js/core/structure/menu/
- `php artisan localisation:merge` was renamed to `php artisan enso:localisation:merge`
Update the command signature in your `comopser.json` in `"post-update-cmd"` event.


### Changes and Upgrade steps:

- cleans `preferences.json`, now it contains only global settings

Moves the remaining demo files / classes / routes into the `examples` package:
    -  `app/Classes/LocalState.php` (delete your local one if not used)
    -  `app/Http/Controllers/ChartController.php` (delete your local one if not used)
    -  `app/Http/Controllers/ChartController.php` (delete your local one if not used)
    -  `app/Importers/*` (delete your local one if not used). If you stil want to use the example importer update in `/config/enso/imports.php` the template path to `'template' => 'vendor/laravel-enso/examples/src/app/Imports/Templates/owners.json',`
    - `routes/api.php` is now empty
    - dashboard Index.vue file

Finally, moves into core:
    - the front-end route for dashboard
    - the dashboard structure migration (delete your local one)
    - an empty dasbhoard `Index.vue` file

- after updating run `art vendor:publish --tag=enso-preferences --force`;

## 2.11.1

This update adds the WIP touch layout. Run `php artisan enso:clear-preferences` after the update.

## 2.11.0

This version is a step forward in the direction of abstracting Enso from a clean Laravel project.

Changes and upgrade instructions:

- update in your `composer.json` the `core` requirement to `"laravel-enso/core": "3.1.*",`
- the examples were moved in a dedicated `examples` package. To upgrade, remove everyting related to examples:
    - remove the files (copy everything below in one take and paste it into the terminal)
        ```
        rm app/Example.php
        rm -R app/Http/Controllers/Examples
        rm database/factories/ExampleFactory.php
        rm database/migrations/2018_01_29_204255_create_examples_table.php
        rm -R resources/views/examples
        rm -R resources/assets/js/tableExample.js
        rm -R resources/assets/js/selectExample.js
        ```
    - remove the routes under the `Examples` namespace from the `routes/web.php` file:
        ```php
        Route::namespace('Examples')
            ->prefix('examples')->as('examples.')
            ->group(function () {
                Route::view('table', 'examples.table.index')->name('table');

                Route::prefix('table')->as('table.')
                    ->group(function () {
                        Route::get('init', 'TableController@init')->name('init');
                        Route::get('data', 'TableController@data')->name('data');
                        Route::get('exportExcel', 'TableController@exportExcel')->name('exportExcel');
                    });

                Route::view('select', 'examples.select.index')->name('select');

                Route::prefix('select')->as('select.')
                    ->group(function () {
                        Route::get('employee', 'EmployeeSelectController@options')->name('employee');
                    });
            });
        ```
    - remove from webpack the following lines:
        ```js
        .js('resources/js/tableExample.js', 'public/js')
        .js('resources/js/selectExample.js', 'public/js')
        ```
    - NOTE: if you still need examples in your project (the dashboard for instance) run `composer require laravel-enso/examples`, put back in `webpack.js` the two lines from the previous step and run `php artisan vendor:publish --force --tag="examples-assets"
- the `Owner` & `User` models were moved to `core`. To upgrade
    - remove `app/Owner.php`. If in the future you will need customization over this model you can create it locally but be sure to extend the one from core.
    - update `app/User.php` content to:
        ```php
        <?php

            namespace App;

            use LaravelEnso\Core\app\Models\User as EnsoUser;

            class User extends EnsoUser
            {
                //
            }
        ```
        If you have customizations, add them as well
- the form and tables (buiders, template, controllers) and the corresponding routes were moved to the `core` package. To upgrade, remove the following files/routes (if you customized some of the files then skip those and the corresponding routes if appliable):
    - `app/Forms/Builders/UserForm.php`
    - `app/Forms/Builders/OwnerForm.php`
    - `app/Forms/Templates/user.php`
    - `app/Forms/Templates/owner.php`
    - `app/Tables/Builders/OwnerTable.php`
    - `app/Tables/Builders/UserTable.php`
    - `app/Tables/Templates/owners.php`
    - `app/Tables/Templates/users.php`
    - `app/Http/Controllers/Administration/*`
    - `app/Http/Requests/ValidateOwnerRequest.php`
    - `app/Http/Requests/ValidateUserRequest.php`
    - `database/migrations/2017_01_01_108000_create_owners_table.php`
    - `database/migrations/2018_01_29_204255_create_examples_table.php`
    - from the `api.php` remove the lines related to user & owner:
        ```php
        Route::middleware(['auth', 'core'])
            ->group(function () {
                Route::namespace('Administration')
                    ->prefix('administration')->as('administration.')
                    ->group(function () {
                        Route::namespace('Owner')
                            ->prefix('owners')->as('owners.')
                            ->group(function () {
                                Route::get('initTable', 'OwnerTableController@init')
                                    ->name('initTable');
                                Route::get('getTableData', 'OwnerTableController@data')
                                    ->name('getTableData');
                                Route::get('exportExcel', 'OwnerTableController@excel')
                                    ->name('exportExcel');

                                Route::get('selectOptions', 'OwnerSelectController@options')
                                    ->name('selectOptions');
                            });

                        Route::resource('owners', 'Owner\OwnerController', ['except' => ['show', 'index']]);

                        Route::namespace('User')
                            ->prefix('users')->as('users.')
                            ->group(function () {
                                Route::get('initTable', 'UserTableController@init')
                                    ->name('initTable');
                                Route::get('getTableData', 'UserTableController@data')
                                    ->name('getTableData');
                                Route::get('exportExcel', 'UserTableController@excel')
                                    ->name('exportExcel');

                                Route::get('selectOptions', 'UserSelectController@options')
                                    ->name('selectOptions');
                            });

                        Route::resource('users', 'User\UserController', ['except' => ['index']]);
                    });
            });
        ```
- the user & owner tests were moved to the `core` package. to upgrade:
    - add in your `phpunit.xml` the `core` test suite
        ```xml
        <testsuite name="core">
            <directory suffix="Test.php">./vendor/laravel-enso/core/tests/features</directory>
        </testsuite>
        ```
    - remove `tests/Feature/OwnerTest.php`
    - remove `tests/Feature/UserTest.php`
- the `UserPolicy` was moved to the `core` package and consolidated with the `ImpersonatePolicy`. Also the `Horizon` authentication was moved to the `core` `AuthServiceProvider` upgrade:
    - remove `app/Policies/UserPolicy.php`
    - update `app/Providers/AuthServiceProvider.php` to to following content:
        ```php
        <?php

        namespace App\Providers;

        use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;

        class AuthServiceProvider extends ServiceProvider
        {
            protected $policies = [
                //
            ];

            public function boot()
            {
                $this->registerPolicies();
            }
        }

        ```
- update the `Owner` namespace in the following files:
    - `app/Imports/Importers/OwnerImporter.php`
    - `config/enso/addresses.php` (if used)
    - `config/enso/contacts.php`  (if used)
    - `config/enso/comments.php`  (if used)
    - `config/enso/documents.php`  (if used)
    - `config/enso/discussions.php`  (if used)
    - `config/enso/config.php` (the `ownerModel`  key)
    - `database/factories/UserFactory.php`
    - `database/seeds/OwnerSeeder.php`
    - `database/seeds/UserSeeder.php`
- Note: If you used the `Owner` class for morphable packages, update the `morphable_type` in the `addresses`, `contacts`, `comments`, `documents` tables from `App\Owner` to `LaravelEnso\Core\app\Models\Owner`

## 2.10.8

- adds `laravel-enso/discussions`.

Steps for adding discussions in an existing project:

- `composer require laravel-enso/discussions`
- `php artisan vendor:publish --tag="discussions-config"` and then configure your desired model.
- `yarn add quill`
- `yarn add vue-quill-editor`
- compile
- add to `/resources/js/pages/administration/owners/Edit.vue` the `discussions` prop to `morphable-container`

## 2.10.7

### Changes

- moves `FileUploader.vue` & `Uploader.vue` from `laravel-enso/vuecomponents` to `laravel-enso/filemanager`
- adds a new `MorphableContainer.vue` component. An use example can be seen in owner's edit page
- renames old `Addresses.vue` to `AddressesCard.vue`. Adds new `Addresses.vue` component to work with `MorphableContainer`
- renames old `Contacts.vue` to `ContactsCard.vue`. Adds new `Contacts.vue` component to work with `MorphableContainer`

### Upgrading existing projects:

- update `/resources/js/pages/administration/owners/Edit.vue` to match the file from the repo to use the new `MorphableContainer.vue`
- run `php artisan enso:documents:remove-deprecated-permissions`

## 2.10.6

- adds the new `Files` menu. The users can see their files in a centralised way.
- adds datatable and files integration. Your exports can now be downloaded from the app.
- for existing projects run:
- `composer require laravel-enso/dataexport`
- `composer update`
- `php artisan migrate`
- `npm run dev`

## 2.10.5

### Changes & Fixes

#### Helpers
- adds a `JsonParser` helper class that is used now by dataimport, vuedatatable & formbuilder

#### Dataimport
- improves the template validations
- improves the uploaded file validation
- updates the config file - adds option to toggle validations depending the env (vuedatatable style)
- implements `JsonParser`

#### StructureManager
- fixes tests
- adds missing classes to structuremanager's table stub (index.vue)

### Core, VueDatatable, FormBuilder, Localisation
- implements `JsonParser`
#### General
- fixes issue in user form where the encrypted password was sent to front-end

### Upgrade an existing project
- update in `composer.json`: "laravel-enso/dataimport": "2.4.*",
- `composer update`
- `npm run dev`
- update the `config/enso/imports.php` to match the enhanced structure

## 2.10.4

- fixes structure manager to match the new resources folder
- fixes toastr css

## 2.10.3

- fixes user form template (`app/Forms/Templates/user.json`) `password` & `password_confirmation` fields hidden property - it needs to be a boolean. Update this manually in your local project.

- changes the unique-request-at-once-rule implemented in v2.10.1 to apply only on non `get` requests. I'm still waiting feedback for this ;)

- fixes some edge cases potential bugs in `vue-select` and `vue-form`

## 2.10.2

Laravel 5.7 adds, as usual, small changes to the core / config files. A new thing is the flat resources folder.

This update aligns everything in Enso with Laravel 5.7's changes.

Updating an existing project:

- move everything from `resources/assets/*` to `resources/*`
- manually update/add the following files to match the ones from Enso's repo:
    - `app/Http/Controllers/Auth/VerificationController.php`
    - `app/Http/Kernel.php`
    - `app/Http/Middleware/Authenticate.php`
    - `app/Http/Middleware/VerifyCsrfToken.php`
    - `app/Providers/RouteServiceProvider.php`
    - `config/app.php`
    - `config/enso/config.php`
    - `config/hashing.php`
    - `config/logging.php`
    - `config/services.php`
    - `config/session.php`
    - `tests/CreatesApplication.php`
    - `webpack.mix.js`

- update in `composer.json`
    - `"laravel-enso/charts": "2.5.*",`
    - `"laravel-enso/core": "2.15.*",`

## 2.10.1

Laravel 5.7 upgrade

We decided to cleanup the project's root and to try to make Enso installable on any existing or new Laravel application. This is a direction / objective that we'll follow in the near future.

### Changes

- Laravel 5.7 upgrade :)
- improved Enso's `Toastr`, now allowing 6 positions (desktop corners)
- new preferences setting that for customizing the toastr position
- bulma dropdown now hides after a selection is made by default. Has a new `hides-manually` prop
- updated the vuedatatable style selector and columns visibility dropdowns
- updated the dropdowns from setttings (right aside bar)
- moves the auth controllers to the core package, leaving the ones from the base project back to Laravel's original.
- removed the deprecated `Nprogress.vue` component from `vue-components` repo
- replaces `nprogress` dependency with an in house progress bar implementation that is integrated in the core. Now the animation is indeed controlled and the effect more natural
- adds a `requests` array to the app's state that tracks all the pending requests. From now on the application won't allow a second requests to the same endpoint / method before receiving the response for the initial one. Le me know your thoughs on this...
- adds the missing `StructureManager` tests to `phpunit.xml`
- adds desktop notifications - ref laravel-enso/enso#136

### Upgrading an existing project

- first be sure that you follow [L5.7 upgrade guide](https://laravel.com/docs/5.7/upgrade)
- update in your `composer.json`: `"laravel/framework": "5.7.*",`
- update in your `composer.json`: `"sentry/sentry-laravel": "dev-laravel-57@dev",`
- unless you already customized the auth routes already remove from your `api.php` routes file the whole route group under the `Auth` namespace. - now they are loaded from the core package
- replace the four auth controllers with the ones from this repo (`app/Http/Controllers/Auth/*`)
- add to your `phpunit.xml` the test suite for `StructureManager`
- run `php artisan enso:clear-preferences`
- run `php artisan vendor:publish --tag=enso-preferences --force`
- remove `nprogress` from your `package.json` and run `yarn upgrade`

## 2.10.0

This is a mostly a back end refactor.

Among the goals:
- dropping all the accessors (appends) that were using relationships in favor of getters
- adding query scopes where they were missing
- implementing resources ... something that we wanted for months
- making all FormBuilders DRY
- cleaning up and aligning all the service providers
- refined tests
- improving the form request validators
- getting the project mature...

### Additions & Changes

#### Activity Log
- refactored main query into scopes

#### AddressesManager
- adds `Address` resource
- adds `buildingTypes` and resource attributes to the config

#### AvatarMangager
- drops the `getAvatarIdAttribute`.
- adds an `created` event listener on the `User` model which automagically generates a new avatar for every created user
- adds the `generateAvatar()` method that can be called on any User. Note, in order to use this method you will have to be authenticated because the avatar relies on the `File` model that uses the `CreatedBy` trait.
- adds `php artisan enso:avatars:generate` - command that generates all the missing avatars

#### CommentsManager
- adds `Comment` resource. Major backend refactor

#### Core
- `Resource::withoutWrapping()` was added in the `AppServiceProvider`. Let's hope that this is a good decision :)
- `avatarId` was removed from the user's model `protected $fillable` array. Don't forget to do the same in your existing project(s). Read **Upgrade Instructions** for more details
- adds a `Team` resource
- adds the `Update` command

#### DocumentsManager:
- added document request validation
- added a new `ordered()` scope (most recent first)
- added the `Document` resource

### HowToVideo
- clean up, added resources

#### TrackWho
- we have now a `TrackWho` resource and a `trackWho` config (publishable). You can customize the attributes in the `TrackWho` resource from the config.

#### FileManager
- added the `File` resource.

#### FormBuilder
- fixed a validation for multiple selects with mutated value.

### RolesManager
- turned the `getRoleListAttribute` accessor into a getter - `rolesList()` in `HasRoles` trait. Updated the formbuilders for the models that were using this trait to use the getter instead of the accessor

### Upgrade Instructions *~ 3-5 mins*
- update in composer.json: "laravel-enso/core": "2.14.*"
- run `composer update`
- run `php artisan enso:update` - this command will align some inconsistent column types and clear unused columns
- remove the `avatarId` field from the `protected $fillable` array in your `App\User` model
- update the avatar column definition in your `app/Forms/Templates/users.json` table template to
```json
{
    "label": "",
    "name": "avatarId",
    "data": "avatars.avatarId",
    "meta": ["slot"],
    "class": "is-paddingless"
},
```
- remove from the same template (`users.json`) the deprecated `avatarId` from the appends array. The result should be `"appends": ["fullName"],`
- update in `app/Tables/Builders/UserTable.php` the query method to:
```php
public function query()
{
    return User::selectRaw(
            'users.id, users.id as "dtRowId", avatars.id as avatarId, owners.name as owner,
            users.first_name, users.last_name, users.phone, users.email, roles.name as role,
            users.is_active'
        )->join('owners', 'users.owner_id', '=', 'owners.id')
        ->join('roles', 'users.role_id', '=', 'roles.id')
        ->leftJoin('avatars', 'users.id', '=', 'avatars.user_id');
}
```
- replace both `app/Forms/Builders/OwnerForm.php` & `app/Forms/Builders/UserForm.php` with the ones from the repo (this is not mandatory, and must be done with care if you have already customized your local builders)
```
- sync the `config/enso/config.php` keys with the keys from `vendor/laravel-enso/core/src/config/config.php`
- replace `tests/Feature/OwnerTest.php` &&  `tests/Feature/UserTest.php` with the one from the repo - or manually update if you have local changes
- modify the slot rendering in `resources/assets/js/pages/administration/users/Index.vue` to
```vue
<img class="is-rounded"
    :src="avatarLink(row.avatarId)"
    v-if="row.avatarId">
```
- add in 'database/seeds/UserSeeder.php` after the actual seed the following line`\Artisan::call('enso:avatars:generate');`

## 2.9.0

This version is a major backend refactor. It has breaking changes so read carefully the needed steps for upgrading existing projects. We created an artisan command that does all the hard work during the upgrade, so don't worry.

### Changes

#### File System
- the file system has been rewritten around a single `FileManager` class that makes full use of Laravel's `UploadedFile` class
- there is a `files` table now that keeps track of all the files in the application. The `File` model has a polymorphic 'attachable` relationship to any needed model.
- to develop new packages that work with file uploads all you need is the new `HasFile` trait and implementing the `Attachable` contract.
The trait creates a `file` `morphOne` relationship to the base model and makes available all the needed methods: `inline()`, `download()`, `upload(UploadedFile $file)`. There are also helpers (check the contract / trait) and protected properties that can be used for configuring the specific of the model related to files, like:
    - `folder`: string the storage folder for the model's files
    - `mimeTypes`: array
    - `extensions`: array
    - `resizeImages`: array(width, height)
    - `optimizeImages`: boolean
- the trait adds a `deleting` event on the base model that makes sure the to associated files are delelted on `$model->delete()`
- when the env is testing `FileManager` uses a `testing` folder
- upgraded packages: AvatarManager, DataImport, DocumentsManager, FileManager, HowToVideos

#### Seeders
- until now the app was using migrations instead of seeders for inserting the default roles, owner and user. This version adds seeders for roles, default user, default owners, and countries (for the addresses package)
- the seeders can be published with `php artisan vendor:publish --tag=enso-seeders`. Use the `--force` flag if needed.

### Roles
- we have now a `php artisan enso:roles:sync` command that will help keeping the all the environments up to date.

### Upgrade steps for existing projects

- update in composer.json the following:
    - "laravel-enso/core": "2.13.*",
    - "laravel-enso/dataimport": "2.3.*",
    - "laravel-enso/documentsmanager": "2.3.*",
    - "laravel-enso/how-to": "2.1.*",
- run `composer update`
- run `php artisan migrate`
- run `php artisan enso:filemanager:upgrade`. This command will translate all the tables from the old format to the new one. It's recommended to make a backup of the database before the update, just to be sure that nothing goes wrong.
- run `php artisan vendor:publish --tag=enso-seeders --force` to update the seeders (Database, Role, Owner & User) if you didn't make any customizations to the existing ones.

#### Files & Folders to delete
- remove the `insert_default_owner` & `insert_default_user` migrations
- remove the `app/storage/temp` folder, it's no longer needed

#### Files that need to be replaced & edited according to the repo
- sync the `config/enso/config.php` keys with the keys from `vendor/laravel-enso/core/src/config/config.php`
- replace `tests/Feature/OwnerTest.php` with the one from the repo.
- replace `tests/Feature/UserTest.php` with the one from the repo.
- replace `resources/assets/js/pages/administration/users/Index.vue` with the one from the repo.
- edit `storage/app/.gitignore` file and replace `temp` with `testing`
- add in `app/User.php` the `avatarId` attribute to fillable
- add in `app/Tables/Builders/UserTable.php` `users.id` to the table select (`users.id, users.id as "dtRowId"`). We need this for showing the avatar in the users index table
- replace `app/Tables/Templates/users.json` with the one from the repo.

### Notes
- this is a pretty heavy upgrade, if you find any problems open issues in github, issues for this upgrade will be prioritized

## 2.8.29
- adds ability to delete individual notifications
- for existing projects run `php artisan enso:notifications:add-missing-permissions`

## 2.8.28
- fixes a series of small bugs in stub filling for StructureMigration
- adds "selectable" to the vue table - check the [example table](https://www.laravel-enso.com/examples/table)
- improves the form build when having an edit form. Now you can mutate field values for edit forms too with the `values()` method using the fluent syntax
- updates all composer & npm dependencies

## 2.8.27

### Notifications improvements

- adds a notifications index page that allows control over notifications from mobile devices too
- adds an icon attribute in the notification array
- to upgrade an existing project run `php artisan enso:notifications:add-missing-permission`

## 2.8.26

### Bug Fixes / Improvements for VueTable

- header label is now clickable for sortable columns
- overlay is moved to cover the whole component
- fixes slots for hidden columns in responsive mode
- auto refreshes the hidden columns in expanded rows on resize

## 2.8.25

### Bug Fixes
- VueSelect's search input padding
- ActivityLog's timeline background
- rotation of the burger on mobile devices
- missing args in store module `auth.js`

## 2.8.24

- fixes table export file name

## 2.8.23

- major redesign of vue-table component. The title / icon props were removed.

Upgrade steps to make your current project look like the demo.
    - update in `datatable.php`
        - **row** button classes to `is-row-button` (optional, old classes still work)
        - **global** button classes to null (optional)
        - `'style' => [ 'default' => ['hover', 'center'] ... ]`
    - update in all custom buttons in your templates, if it's the case
    - remove the `icon` and `name` props from all your table templates
    - replace all `vue-table` components class from `box` to `is-raised is-rounded`
    - add to all `vue-form` components `is-raised` class
    - compile all themes (uncomment everything from webpack.mix.js and run `yarn production` / `npm run prod`)

## 2.8.22

- improves user `show` page
- adds `.is-raised` helper
- adds link to author's profile in activity log

## 2.8.21

- adds ability to change the password from the user form. Users can change only their own password.

To upgrade an existing project you will have to copy by hand from a fresh Enso project the following files:

- `app/Forms/Builders/UserForm.php`
- `app/Forms/Templates/user.json`
- `app/Http/Controllers/Administration/User/UserController.php`
- `app/Http/Requests/ValidateUserRequest.php`
- `app/Policies/UserPolicy.php`
- `resources/assets/js/pages/administration/users/Edit.vue`

## 2.8.20

- adds the `Support Services` & `Sponsor` sections
- fixes a bug related to activitLog's FE route
- updates composer.json and packages.json dependencies

## 2.8.19

- improves the Teams menu
- adds the new Activity Log menu.

Now you can audit your user's activity within the application from the new menu.

To upgrade an existing project update in your `composer.json`: "laravel-enso/core": "2.12.*" and after the update run the migrations. If you want smarter logging for contacts, addresses, comments & documents update their configs matching the ones from a blank project.

The documentation will be updated soon.

Meanwhile, take a look at the new `LogsActivity` trait. For examples peek at the `User` model from a blank project and for polymorphic relations at the `Comment` model from the `CommentsManager` packages.

## 2.8.18

- adds custom totals in VueTable.

## 2.8.17

- upgrades Laravel to 5.6.31
- adds `app/Http/Middleware/CheckForMaintenanceMode.php` to the project. In an existing project you should copy it by hand if needed.
- improves the `users/Show.vue` controls
- improves the navbar, adds notifications indicator - WIP

## 2.8.16

- bugfixes
- dependencies update

## 2.8.15

- updates documentation
- updates composer and npm dependencies
- Breaking Change: updates fontawesome to 5.2.x. Please read FA [upgrade instructions](https://github.com/FortAwesome/Font-Awesome/blob/master/UPGRADING.md#50x-to-510)

Upgrade steps:
- update in `composer.json`:
    - core: `"laravel-enso/core": "2.11.*",`
    - charts: "laravel-enso/charts": "2.4.*",
- run composer update
- update in your packages.json file the fontawesome deps (replace the old with):
```json
"@fortawesome/fontawesome-free": "^5.2.0",
"@fortawesome/fontawesome-svg-core": "^1.2.2",
"@fortawesome/free-brands-svg-icons": "^5.2.0",
"@fortawesome/free-regular-svg-icons": "^5.2.0",
"@fortawesome/free-solid-svg-icons": "^5.2.0",
"@fortawesome/vue-fontawesome": "^0.1.1",
```

- replace in your whole project:
    - `import fontawesome from '@fortawesome/fontawesome'` with `import { library } from '@fortawesome/fontawesome-svg-core'`
    - `import FontAwesomeIcon from` with `import { FontAwesomeIcon } from`
    - `@fortawesome/fontawesome-free-regular/shakable.es` with `@fortawesome/free-regular-svg-icons`
    - `@fortawesome/fontawesome-free-solid/shakable.es` with `@fortawesome/free-solid-svg-icons`
    - `@fortawesome/fontawesome-free-brands/shakable.es` with `@fortawesome/free-brands-svg-icons`
    - `fontawesome.library.add` with `library.add`

## 2.8.14

- we have just launched the new documentation [website](https://docs.laravel-enso.com)
- on touch devices the menu hides once an option is selected
- refactor in menu drawing, the code is now DRY
- fixes bug in dataimport for rows that were ending in null cells
- cleans deprecated commands
- composer and node dependencies update

## 2.8.13

- upgrades the vue select to use Bulma's tag list in multiselect mode
- adds teams management. User can now be organized in teams. To enable the teams menu run `php artisan migrate`
- fixes the login redirect bug when session is expired and page is reloaded
- fixes inconsistency in vueSelect when the query became `null` instead of `''`, and unwanted requests were made
- hides the delete button for tags when the component is disabled

## 2.8.12

- updates json assertions in tests to work with Laravel's latest changes (laravel/framework#b41330319e954852d62bf955ca201ae371c29bce)
- You should manually update the `OwnerTest` & `UserTest` in existing projects.
- adds `InfoBox` and `InfoItem` in `vuecomponents`

## 2.8.11

- adds `laravolt/avatar` for creating default avatars. Avatars can be "refreshed" now
- vuedatatable: adds `dateFormat` template attribute for individual columns
- improves the overall flow for the structuremanager CLI
- fixes / improves tests (adds tests for structuremanager)
- fixes an edge case bug in vueselect multiple when clicking outside of the dropdown with no options selected

## 2.8.10

- adds animated hamburger for the main menu
- animates the notification dropdown arrow
- moves the Owner & User Tests in the local project & updates the phpunit.xml (**NOTE** you will have to do this yourself in an existing project)
- fixes laravel-enso/vuedatatable#67

## 2.8.9

- adds validations to structure manager's CLI
- updates the breadcrumbs for bulma 0.7.*
- improves the Enum, now it can handle constants
- fixes the comment manager dropdown (atwho)
- sets the card position to static (card.vue)
- fixes dataimport summary loading bug

## 2.8.8

### VueDatatable

NOTE: we removed the unused `writeSuffix` template attribute. Make sure that you remove it from all the existing templates.

### StructureManager

Finalizes the implementation for `php artisan enso:make:structure` - a CLI designed to help creating new ready for production Enso structures in minutes.

From the CLI you easily generate the following files:

- model
- `create_structure_for_model` migration
- front-end route files for crud actions `index`, `create`, `edit`, `show`
- crud views boilerplate
- form structure:
    - builder
    - json template boilerplate
    - request validator,
    - controller
- table structure:
    - builder
    - json template boilerplate
    - controller
- select structure
    - controller

and the needed backend routes (api.php)

### RoleManager

Adds the new system that allows roles management in development with the posibility to easily sync them with the live instance of the app though a seeder.

To run the syncronization, after generating each config file run on the live instance `php artisan db:seed --class=RoleSeeder.php

To use this run `php artisan enso:roles:add-missing-permission` after upgrading, and publish the [seeder]in your local project: `php artisan vendor-publish --tag=roles-seeder`

## 2.8.7

- compiles all the themes with latest bulma & bulma-extensions
- fixes navbar shadow

## 2.8.6

Pay attention, has one breaking change. See the upgrade section below.

### Contacts
- removes the obsolete `DropCreatedBy` command for contacts
- add the position field to the form & table
- moves the observations under a hoverable info icon
- changes the observations form field to a textarea

### Comments

- removes the obsolete `UpdateCommentsTable` command for comments
- raises the pagination default from 5 to 100

### Core

- removes the obsolete `DBRenameReserved` command

### DocumentsManager

- removes the obsolete `UpdateDocumentsPermissions` command
- adds authorization for link generation

### FormBuilder

- adds the `resize` boolean template attribute for textareas in formbuilder
- moves the validation error messages under the field

### RoleManager

- refactors the `HasRoles` trait - breaking change

### PermissionsManager

- removes the obsolete `AddMissingPermissions` command

### StructureManager

- finally adds a CLI for handling new structures. This is work in progress so what you see is what you get :)
To play with it run `php artisan enso:make:structure`.

### General

- updates composer and npm dependencies

### Upgrade an existing project

- Replace in your project's OwnerController file form
```
$owner->updateWithRoles(
    $request->all(),
    $request->get('roleList')
);
```

to

```
$owner->updateWithRoles($request->validated());
```

and do the same for `storeWithRoles`
## 2.8.5

- brings back the `webpack.mix.js` file
- fixes a bug in vuedatatable when saved start position is > total filtered

## 2.8.4

### Core
- refactors the FE menu initialisation
- fixes a bug when toggling menu visibility for touch devices

### Charts
- add support for vertical labels & removes skipping labels
- fully reactive when datasets / labels change, including in structure

### VueDatatable
- adds auth()->onceUsingId() for export jobs, useful for authorization
- fixes the `align` attribute for hidden columns in responsive mode

### General
- updates composer and npm dependencies

## 2.8.3

- adds `align` attribute for columns in vuedatatable templates
- removes the old alignment functionality from the FE
- removes the deprecated `customRender` function prop in favour of `slot` || `class`

## 2.8.2

### Improvements

- upgrades composer and npm dependencies

### Core
- adds jessenger/date as a requirement
- adds `showQuote` flag to `config/enso/config.php` which allows disabling the qoute from the home page
- after password reset the user is redirected to the login page

### Localisation
- integrates jessenger/date with the `SetLanguage` middleware.

### Vuedatatable
- adds a `request()` getter in table builders classes
- adds a `class` option for columns in template
- make the `loading` boolean flag available in scoped slots
- fixes a bug when exporting with rogue columns

### Formbuilder
- adds `Number` to vueswitch's `value` type

## 2.8.1
- fixes a routing problem for the login page.
- updates packages

## 2.8.0
This release is one of the biggest upgrades in a long time
- better organization for the FE files
- tons of bugs fixed on both the FE and the BE
- heavy refactoring
- flows optimisation

Changes overview:
- separated site layouts: `Auth`, `Home`, `Default`
- better management of transitions between different UI stages, such as authentication to main
- optimizations to the app routing
- middleware is now used for the router; The users access will be filtered in the front-end too, based on their permissions; This means that all the FE permissions must be present in the `permissions` table and attached to the according roles. In the near future you'll be able to also add your own middleware too
- improved nprogress usage - applied through a router middleware
- all layouts show the loading progress bar
- easier access to the nprogress object via the router, previous management via events has been removed as is no longer necessary
- refactored the authentication pages with the reuse of common elements
- the login, password reset and home pages are also themed
- resolved a situation where the login form would not be visible until refresh
- resolved visual issues during theme loading
- improved the 'Page not found' page; added the 'Unauthorized' page
- improved title management for pages with a dedicated middleware, fixed issue where the title was missing in some scenarios and also translation issues
- addressed a role configurator bug when having more than one menu with the same name
- moved the logic for handling missing translation keys to the store `localisation` module
- many other front-end cleanup & optimizations
- tree permission builder refactor for the back-end role configurator
- added logic to handle front-end only permissions, with no corresponding back-end routes

For an existing project the upgrade estimated time is ~ 5min. **TESTED**

To upgrade a project do the following:
* update `composer.json` for the new core version to `2.10.*` (please double check all the enso requirements against a composer.json from a fresh project)
* run `composer update`
* run `php artisan enso:add-missing-permissions`
* make sure to manually add to the permissions table all the FE-only permissions and attach them to the according roles
* following is the reorganized structure (read with care!!!) of the core application layout files:
    - `js/core`
        - `structure`: the structural sub-components of the app
            - `navbar` (top)
            - `sidebar` (left) -> bring your own `/icons/app.js` file under this folder
            - `settings` (right sidebar)
            - `AppFooter.vue`: -> use your own file
            - `Breadcrumbs.vue`
            - `PageHeader.vue`
            - `VueAside.vue`
        - `App.vue`
        - `NotFound.vue`
        - `Router.vue` -> Update the path to this file in all the routes / pages that use the Router
        - `Unauthorized.vue`

* remove the old `js/pages/layout` with all its content

* nprogress usage
    - if using the nprogess events, replace old logic as these events have been removed:
        - `nprogress-add-request`
        - `nprogress-add-response`
        - `nprogress-done`
    - the nprogress instance is now directly available in the Vue root instance with `this.$router.app.$nprogress` with `incRequests()` / `incResponses()` methods

* middleware
    - the referenced files are:
        - `js/middleware/before/allow.js` -> used for restricting access on forbidden routes
        - `js/middleware/before/auth.js`
        - `js/middleware/before/nprogress.js`
        - `js/middleware/before/guest.js`
        - `js/middleware/after/nprogress.js`
        - `js/middleware/after/documentTitle.js`

* authentication pages/components, will be published automatically on update
    - the referenced files are:
        - `js/pages/auth/AuthForm.vue`
        - `js/pages/auth/Login.vue`
        - `js/pages/auth/password/Email.vue`
        - `js/pages/auth/password/Reset.vue`

* dashboard
    - the referenced file is:
        - `js/pages/dashboard/Index.vue` -> it needs to be copied from the Enso repository, overwriting the existing file

* administration routes
    - the referenced files are:
        - `js/routes/administration.js`
        - `js/routes/administration/owners.js`
        - `js/routes/administration/users.js`
    - the above files have been updated and need to be copied from the Enso repository,  overwriting the existing files

* run `npm run dev`
* sync the routes in `routes/api.php` with the ones from a fresh project

## 2.7.12
- fixes the publishing path for `HowToVideo.vue`
- fixes keys in `Documents.vue`
- refactors CommentsManager with a breaking change.
To update an existing project first change the composer requirement to : "laravel-enso/commentsmanager": "2.3.*", and after the update run `php artisan enso:comments:update-table`

## 2.7.11
General BE refactor.

Steps for upgrade:
- update in your composer.json file the requirement for core: `"laravel-enso/core": "2.9.*"`
- `php artisan enso:update-action-logs-table`
- `composer update`
- `php artisan vendor:publish --tag=charts-config --force` for an updated color list.
- optionally list of files with small refactors which can be manually replaced from a fresh project: 'UserController.php', 'UserSelectController.php', 'ValidateOwnerRequest.php', 'ValidateUserRequest.php', 'User.php'

## 2.7.10
We finally ported the 'How To Videos' menu from to the SPA version of Enso.

To use it in an existing project do the following steps:
- `composer update`
- `composer require laravel-enso/how-to`
- `php artisan vendor:publish --tag=howToVideos-storage`
- `npm install --save vue-video-player`
- compile
- add in your `config/enso/config.php`, to the `paths` array the following entry: `'howToVideos' => 'howToVideos'`
- add in `storage/app/.gitignore` => `!howToVideos/`

## 2.7.9
- improves `laravel-enso/versioning` - read the updated documentation. It's a breaking change so be sure to update the code accordingly, and then in composer.json also update the require for `"laravel-enso/versioning": "1.1.*"`
- fixes a bug in auth.vue

## 2.7.8
- improves the mail templates
- adds to `config/enso/config.php` the following keys that are used for links in all the email notifications:
    - 'facebook' => ''
    - 'googleplus' => ''
    - 'twitter' => ''

To make use of the new templates in an existing project do the following steps:
    - publish the assets with `php artisan vendor:publish --tag=enso-mail-assets` (with `--force` if needed)
    - add the keys mentioned above to the `config/enso/config.php` file
    - update in `config/mail.php` the key `markdown.theme` from `default` to `enso`

## 2.7.7
- adds the ability to set a local state in the same request that builds Enso's state, by using the new config option `stateBuilder`. To use this feature point `stateBuilder` to a class that implements `LaravelEnso\Core\app\Contracts\StateBuilder` contract, and then make sure that you have the `resources/assets/js/localState.js` plugin, that should look like this:
    ```
    export default (context, state) => {
        // initalise the local state
    };
    ```
    where `state` is the what your local `StateBuilder` is returning.
- refactors `GuestController` by adding a `GuestState` Response
- adds the new laravel-enso/versioning package
- improves compatibility with PostgreSQL by renaming columns that are named with reserved words:
    - renames the "order" column to "order_index" in "menus" and "tutorials" tables
    - renames in "permissions" table the "default" column to "is_default"

Upgrade instructions:
- update `composer.json` to require `"laravel-enso/core": "2.8.*"`
- run `composer update`
- run `php artisan enso:db-rename-reserved` to update the database tables (`permissions`, `tutorials`, `menus`).
- update all your structure migrations (including Dashboard) / db seeders the columns accordingly `["order" => "order_index", "default" => "is_default"]`

## 2.7.6

- fixes missing login redirect
- removes the obsolete created_by column in laravel-enso/contacts

For existing projects first update your `composer.json` to require:`"laravel-enso/contacts": "2.2.*"` and after updating run `php artisan enso:contacts:drop-created-by` to drop the fk/column.

## 2.7.5
- removes the created_by column in addressesmanager
- upgrades the share link modal for documents
- updates all composer / npm  packages

For existing projects first update your `composer.json` to require:`"laravel-enso/addressesmanager": "2.3.*"` and after updating run `php artisan enso:addresses:drop-created-by` to drop the fk/column.

## 2.7.4
- adds temporary link generation to Documents. To use this feature do the following steps:
    - run `php artisan enso:update-documents-permissions`
    - and after attach the desired roles to the new `core.documents.link` permission
    - you also have to add to the `documents.php` config file the new `linkExpiration` option
    - make sure that you have the lastest `app/Http/Kernel.php` file, or add `'signed' => \Illuminate\Routing\Middleware\ValidateSignature::class,` to the `protected $routeMiddleware` array
- fixes localisation in auth views
- adds `disable-clear` prop to vue-select
- in structuremanager the created / deletion is wrapped now in transactions; adds generic exception when attribute validation in not passed
- removes the old and unused `config/enso/labels.php`. Make sure that you seach your whole project for `config('enso.labels` and clean everything up.

## 2.7.3
- the new structuremanager has now validations for all properties.
- all the tests are updated to use the new `ownerModel` option from the config.

Upgrade instructions:
- be sure that every `create_structure_migration` in your project that creates a menu has in the menu array the `order` key. You can default it to 999.

## 2.7.2
- refines the `Responsable` implementation
- adds `config('enso.config.ownerModel')` option to the config. By default it point to `App\Owner` class
- updates all the packages to use the new `ownerModel` option in config
- refactors the structuremanager package
- fixes a bug in tutorial.vue

Upgrade instructions:

- Copy from a fresh project the 'app\Http\Controllers\ChartController.php'. Copy the `resources/assets/js/pages/dashboard/Index.vue` component as well, if you didn't already for v2.7.1. Sorry about that, but what I did to the poor charts was an abomination and I had to roll it back.

## 2.7.1
- implements `Responsable` contract in the whole project
- refactors the BE

Upgrade instructions and detailed changes:

### Enso
    - renamed the `DashboardController` to `ChartController` and shortened all the routes / methods names for charts. Copy from a fresh project the 'app\Http\Controllers\ChartController.php' and remove the old `DashboardController.php`. Copy the `resources/assets/js/pages/dashboard/Index/vue` component as well.
    - update the `routes/api.php` to reflect the changes. Check `api.php` from a fresh project to see the exact changes.
    - update requirement in composer.json: "laravel-enso/core": "2.7.*",
    - update requirement in composer.json: "laravel-enso/charts": "2.3.*",

### Core
    - run `php artisan enso:clear-preferences'
    - publish the new preferences.json from the core package (with --force)

### Charts
    - Charts implements now the `Responsable` contract. You don't need to call `get()` anymore in your controller

### Comments
    - rename `editableTimeLimitInHours` to `editableTimeLimit` in `config/comments.php`

### Documents
    - rename `editableTimeLimitInHours` to `editableTimeLimit` in `config/documents.php`

### Forms
    - adds `route-params` prop that replaces the functionality of the old `params`
    - the old `params` prop is now and object and it's passed down to `vue-form`.
    - update the owner / user views (create / edit) accordingly, and the other files from your project where you are using `vue-form-ss`

## 2.7.0
We finally decided to start refactoring the store.

### Breaking Changes:
- refines user preferences. Now we have the ability to store local prefs using the view's route name. Docs will be updated soon.
- refactors the store modules
    - `locale.js` was renamed to `localisation.js`
    - `preferences.js` is now responsible for everything related
    - `navbar.js` was renamed to `menu.js`

### Upgrade steps:
- run `php artisan enso:clear-preferences` to truncate the preferences table
- update composer.json requirement for "laravel-enso/core" : "2.6.*"
- run composer update

### Updates composer and npm packages.
- Bulma 0.7.1 ;)

## 2.6.13
- repairs the tests, closes laravel-enso/enso#97
- splits the factories into dedicated files

## 2.6.12
- adds taggable to vue-select - closes laravel-enso/select#14
- fixes laravel-enso/enso#80
- fixes laravel-enso/dataimport#59
- closes laravel-enso/vuedatatable#60

## 2.6.11
- adds mail templates concept - https://github.com/laravel-enso/Core/issues/56#issuecomment-387168277
- moves the users / owners migrations from core to enso
- closes laravel-enso/vuedatatable#59

### Updates composer and npm packages.

## 2.6.10

### Updates

- updates IntroJS use.

### Fixes

- fixes disabled state for vue-select
- fixes laravel-enso/enso#92
- fixes laravel-enso/formbuilder#35
- hides sections w/o visible fields in formbuilder
- adds reactive min/max to datepicker
- improves dataimport for some edge cases

### Updates composer and npm packages.

## 2.6.9

Improves the Enum class by adding an optional attributes method that can be used to set the default `$data` array.

Adds "actions" to `vue-table`. Now you can define a global button responsible for a custom action for all the filtered rows. Check the docs for more details

Improves the `vue-form` sections. Adds `show` helper. `show`, `hide`, `disable`, `readonly` can take now an array of fields too.

Fixes the modal's close button when using the card version.

Adds disabled state for `vue-select`

## 2.6.8

### Fixes
- the notification/toastr overflow-x.
- money bug where was not updated on `value` change from parent

### Enhancements:
- improves the `vue-form` and `vue-table` mobile layout by removing the text labels from global buttons.
- adds `is-reverse-moble` helper for columns.

### Updates composer and npm packages.

## 2.6.7

### Enhancements:
- Adds a "view" button to `vue-form`. Please read https://github.com/laravel-enso/FormBuilder/issues/30
- improves the file uploader scoped slot
- adds `disabled` state for tabs
- adds `is-danger` and `is-warning` boolean props for `datepicker`
- adds animations to comments & documents.
- sets vue-filter's `off-label` default to "".
- enhances and also fixes :), the `UserPolicy` and `UserController`. For existing projects you should copy the two files from this repo.
- implemented the new FE helper`canAccess` where there was the case
- removes `app.scss` from the core packages. This file is the entry point for the local project's scss customization.

### Fixes:
- scroll bug for the menu.
- dataimport index layout.
- various other small bugs.

### Updates composer and npm packages.

## 2.6.6
Fixes the permissions index table.

## 2.6.5
Updates vuedatatable to 1.1.x. This version separates the query from the Table controller in a dedicated ModelTable class. Now the Tables folder follows the structure from the Forms folder, with two subfolders, Builder and Templates. The readme will be updated soon, meanwhile you can check examples from the project.

For exising projects:
    - update in the composer.json "laravel-enso/vuedatatable": "1.1.*"
    - copy the UserTableController and OwnerTableController from this repo
    - copy the app/Tables folder from this repo
    - refactor all exising tables following the new style

## 2.6.4
Fixes bug in DocumentsCard / CommentsCard with loading flag.

Fixes the collapsed menu label.

Updates composer and npm packages.

## 2.6.3
Splits Documents.vue in two separate components. Now we have DocumentsCard as a wrapper and Documents.vue for custom implementations. The same for Comments.vue.

Upgrading existing projects:
    - Update in your composer.json: "laravel-enso/commentsmanager": "2.2.*" and "laravel-enso/documentsmanager": "2.2.*",
    - Update owners\Edit.vue from this repo, and any other views that use the updated components.

## 2.6.2
Improves notifications for vuedatable and comment tags.

Closes laravel-enso/vuedatatable#27

## 2.6.1
Fixes i18n import for date-fns.

## 2.6.0
Replaces `tightenco/ziggy` with an own implementation of the `route` helper. The new helper returns the directly the name route (string). Docs will be updated soon.

Improves the mechanism for switching themes.

Adds i18n support for date-fns. You can use the wrapper from `resources/assets/js/modules/enso/plugins/date-fns`.

Removes the global filter `timeFromNow`. Use instead the `formatDistance` wrapper from the above plugins dir.

Adds adds in the ajax errorHandler `loading = false` if the property exists.

The Card component now accepts both String and Object type for the icon prop.

The vue select autodetects if there is a global function `route` available. If the helper is present, the `source` prop is expected to be a named route and if not, an uri. (only when using the component with serverside)

Adds a dedicated modal for dataimport.

Existing projects:
    - Copy the `PermissionsUpdate` command from the latest release
    - Run `php artisan enso:permissions:update`
    - The new implementation for `route` should be compatible with ziggy's in most of the cases, but please test carefully after upgrade
    - don't forget to replace all occurencies of `timeFromNow`
    - update in `composer.json`: "laravel-enso/core": "2.5.*"

## 2.5.9
Adds a global helper for the FE called `canAccess(route)` than can be used to conditionally display sensible elements in the UI. The helper returns a boolean, and matches the allowed permissions for the user's role.

Allows full configuration over the theme list. You can add, remove or comment themes from `enso/themes.php`. From this version the config for themes is not merged anymore with the default one.

Updates the default datepicker theme to light, in the clean theme.
Improves the new `money` component.

Improves `vue-table` handling of `money` type.

Closes:
    - laravel-enso/vuedatatable#46
    - laravel-enso/vuedatatable#47

Existing projects:
    - run `php artisan cleanup:permissions` to remove `core.home` (not used anymore).

And since v2.5.8, but missed in the changelog:
    - make sure that you get the new webpack.min.js file from this repo.
    - uncomment lines 12 - 32 and run `npm run prod` to compile and minimize all the themes, and after comment the lines back

## 2.5.8
Upgrades the system for switching themes.

Integrates the flatpickr themes with bulmaswatch, closes laravel-enso/formbuilder#25.

Refactors all old customRender functions to the new slot, in vue-table.

Updates composer / npm depedencies.

Changes the tag color for multiple select to info.

## 2.5.7
Adds money type for the formbuilder and vuedatatable packages. To upgrade you need to `npm install --save accounting-js`. The docs will be updated soon.

Changes the `__` from being defined extending the prototype to a mixin. This allows cleaner auto-detecting for the independend components.

Adds the `weekdays` prop to datepicker.

Closes:
    - laravel-enso/vuedatatable#1
    - laravel-enso/enso#86

## 2.5.6
Fixes laravel-enso/localisation#38

## 2.5.5

Adds localisation for the auth pages.

Adds localisation for the datepicker component.

Existing projects upgrade: - remove from `routes/api.php` the `getMeta` route (lines 3 to 5)

```
Route::get('/getMeta', function () {
    return ['appName' => config('app.name')];
})->name('getMeta');
```

Bug Fixes:
    - laravel-enso/formbuilder#24
    - laravel-enso/contacts#10
    - laravel-enso/permissionmanager#14
    - laravel-enso/localisation #35
    - laravel-enso/localisation #36

## 2.5.4
Adds "php artisan vendor:publish --tag='localisation-lang-files'" to composer.json "post-update-cmd". Please add this to existing projects by hand. This is needed to publish that laravel's native lang files when new languages are added.

Removes the auto merge when a new key is added.

Adds a Merge button for localisation that runs `php artisan localisation:merge`. This is available only in `env=local`.

Renames the localisation command from add-route to add-routes, as now it's responsibile for adding the merge route too.

Update composer / npm packages.

And finally adds an issue template for the github repo!

## 2.5.3
Adds enso json lang files to the assets that are published after every composer update. Executes the localisation:merge command after each composer update.

Updates major versions for npm / composer packages.

For existing projects: be sure that you copy the "post-update-cmd" section from laravel-enso/enso/composer.json to your composer.json.

## 2.5.2
Finally updates the charts lib. To upgrade run `npm install --save chartjs-plugin-datalabels file-saver`.

Add to composer.json requirements: "laravel-enso/charts": "2.2.*".

Copy from the demo project the updated `DashboardController`.

Improves the "select" package by adding the `trackBy` property in the BE. laravel-enso/select#13.

Fixes laravel-enso/localisation#28

## 2.5.1
Fix menu overflow-x.

## 2.5.0
Adds collapsible menu.

Adds switch in the settings bar for menu state. The state is saved in user's preferences.

Closes laravel-enso/localisation#15

For existing projects:
- update "composer.json" to require "laravel-enso/core" 2.4.*;
- run `php artisan vendor:publish --force` and choose the following tags:
    "core-preferences", "localisation-assets", "localisation-config", "localisation-lang-files"
- run `php artisan localisation:merge` to make sure that you have the newest lang files.
- run `php artisan localisation:add-route` for the new auto-collection-of-the-missing-keys ;)
- truncate the preferences table.

## 2.4.2
Changes the warning class to bulma's default.

Updates packages.

Fixes:
    - laravel-enso/impersonate#3
    -laravel-enso/core#46. Adds UserPolicy. For existing projects you should do the following steps:

Existing Projects:
- copy App\Policies\UserPolicy
- update App\Providers\AuthServiceProvider
- update App\Http\Controllers\Administration\UserController (update and destroy methods).

## 2.4.1
Fixes #76.

Adds filter for missing translation in Localisation/EditTexts

## 2.4.0
Refactors the enso.js file into dedicated modules.

Adds to the Vue prototype the `__` helper from localisation. Refactors the whole project to use the new helper - removes the mapGetters(['locale/__'])

Improves VueTable, VueForm and VueSelect to autodetect if the new `__` helper is available. This way we don't need to pass the helper every time.

Prepares the FE for the new auto-add-missing-key feature discussed [here](https://github.com/laravel-enso/Core/pull/45)

Moves the `debounce` prop for vuedatatable in the backend. Now `debounce` is a config option with a default of 100 (ms) that can be configured for everytable in its template.

To upgrade be sure that in your composer.json you have "laravel-enso/core": "2.3.*",

## 2.3.15
Brings back the ValidateUserRequest / ValidateOwnerRequest (deleted by mistake).

Updates composer and npm dependecies.

## 2.3.14
Greatly improves the datatables performance for big databases. The package can now handle tens of millions of records by using the new `fullInfoRecordLimit` config option. Read more in the docs.

Improves vuecomponents, vuetable and vueform.

Updates composer and npm dependecies.

## 2.3.13
Adds custom layout for form sections.

Fixes laravel-enso/select #11.

## 2.3.12
Breaking change: Upgrades the form builder to support sections. Beware, you will have to upgrade all the templates and wrapt the current `columns` / `fields` attributes in an `sections` array with at least one object (for only one section). Please look at the template.json example to understand the new structure. [another example](https://github.com/laravel-enso/FormBuilder/issues/9#issuecomment-373896117). Don't forget to also publish the new `forms.php` config file.

Fixes a bug when clearing the vuetable search field.

Updates all composer and npm dependencies.

## 2.3.11
Adds tutorials examples

## 2.3.10
Improves the vuetable to handle array values for its external filters

Upgrades the clear control for all input elements to bulma's default.

## 2.3.9
Small breaking change: The `$class` property from the vue select controllers is now changed to `$model`. You need to update this for `UserSelectController`.

Adds localisation and debounce props for the vueselect component.

Fixes:
    - laravel-enso/formbuilder#19
    - laravel-enso/vuedatatable#38

Updates all npm and composer packages

## 2.3.8
Improves the vuetable responsive calculation strategy.

Adds clear-button for typeahead.

## 2.3.7
Replaces the lib for detecting table resize.

Fixes lodash imports all over the project.

## 2.3.6
Adds hungarian language

Improves the the typeahead / laravel-enso/vuecomponents#12

Fixes the dataimport layout / laravel-enso/dataimport#13

Fixes the vuetable total when is crtNo is missing / laravel-enso/vuedatatable#32
\
Fixes the vuetable hidden controls when missing crtNo / laravel-enso/vuedatatable#36

Adds to the vuetable ability to have a scoped slot when using the `slot` meta attribute. The slot can be accessed using the name of the column. The props available are the `column` object and the `value` / laravel-enso/vuedatatable#34

Adds rogue columns to vuetable / laravel-enso/vuedatatable#33

Adds tooltips for vuetable header / laravel-enso/vuedatatable#31

Adds tooltips for vueform labels / laravel-enso/formbuilder#18

Improves the vuetable reponsiveness directive.

## 2.3.5
Closes laravel-enso/core#43, #44.

Fixes a modal and notification wrappers classes.

## 2.3.4
Improves the main modal component. Now the component uses a render function to make the modal a direct child of the body.

Upgrades the modal for vuedatatable and formbuilder.

## 2.3.3
Fixes laravel-enso/enso#66

Adds mongolian language

## 2.3.2
Fixes laravel-enso/enso#64

## 2.3.1
Fixes laravel-enso/vuedatatable#29.

Fixes laravel-enso/enso#63.

Fixes laravel-enso/enso#56

Puts all the auth routes to the except array for `VerifyCsrfToken` middleware

```
protected $except = ['api/login', 'api/password/email', 'api/password/reset'];
```

(you should do this step manually for existing projects)

## 2.3.0
Please follow the upgrade [instructions](https://github.com/laravel-enso/Enso/issues/62)

## 2.2.2
Packages updates. Bug fixes

## 2.2.1
Fixes bug in VueSelect & adds auto scroll when using keyboard navigation.

## 2.2.0
Removes vue-multiselect dependency. VueSelect has been rebuild from scratch and is now bulma themed. The option list builder has been upgraded too. Helpers/Enum has now a select() method that maps the $data to the expected format. VueSelect now uses an array of objects with the following format: [{id: 3, name: 'Label'}]. Select docs will be updated soon.

Upgrades the whole project for VueSelect, including the example page.

Fixes:
    - laravel-enso/vuedatatable#53
    - laravel-enso/enso#54
    - laravel-core/core#41

## 2.1.35
Adds `is_active` to languages table. A command will run "post-install" / "post-update".

Footer is now customizable larvel-enso/enso#52.

Adds Arabic Language.

## 2.1.34
Fixes the z-index problem for select / filters clear control.

## 2.1.33
Vue Routing refactor.

Vue files refactor to be compliant with eslint@4.3.0

Fixes #34, #38.

Renames init route `getAppName` => `getMeta`

## 2.1.32
Updates Laravel to 5.6.5.

Updates composer / npm packages.

Fixes the shadow for sidebars.

## 2.1.31
Adds Brazillian Portuguese localisation.

## 2.1.30
Updates all dependencies.

Improves vuedatatable's hidden columns.

Improves the typeahead component.
Fixes bug.

## 2.1.29
Upgrades date-fns to v2.0.0.alpha.7 to make full use of tree-shaking.

## 2.1.28
Adds back Sentry.

## 2.1.27
Fixes `vuedatatable` bug when building buttons for users w/o permissions.

Fixes user create form default value for the role select.

## 2.1.26
The app is now managed by Forge. Adds Horizon & Redis for jobs, cache.

## 2.1.25
Adds favicon notifications. Dont forget to npm install --save `favico.js`

Refactors `vuecomponents`. We don't want to enforce unnecessary classes where we can avoid it.

Adds to the `formbuilder` a new wrapper `<vue-form-ss>` that handles the ajax request for the form object. Adds a bunch of helpers methods for the builder. The documentatio will be updated soon, until then you can check any of the forms from the project. `laravel-enso/formbuilder#11'

## 2.1.24
Upgrades Laravel to 5.6 :). All the files from the local project are updated too.

Upgrades `laravel-mix` to 2.0.

Improves the `imagetransformer` package. Now uses for optimization `spatie/image-optimizer`. Adds `width` and `height` public methods.

Improves the use of `flags-icon-css`. The project now includes only the needed flags...

Improves the `fileuploader.vue` component - adds validation errors reporting (422).

Fixes bugs.

## 2.1.23
Fixes the `user_agent` column from the `logins` table, now its text. We use a command for this that executes at `post-cmd-install`/`post-cmd-update`.

Improves shadow for navbar / sidebar / settings bar.

Improves sticky footer, now uses flex instead of js.

Updates `dataimport` to the new version that uses `box/spout` instead of `Maatwebsite/Laravel-Excel`. There are breaking changes here, please read the `dataimport` docs.

Updates packages.

## 2.1.22
Extracted the `VueSelect.vue` and `VueSelectFilter.vue` to the Select package.
Packages update.

Note: the Vue components move means that you should update throughout your pages/components the import path to the
select components and then delete the leftover components from the `vueforms` and `bulma` folders respectively:

...`/vueforms/VueSelect.vue` to ...`/select/VueSelect.vue`

...`/bulma/VueSelectFilter.vue` to ...`/select/VueSelectFilter.vue`


## 2.1.21
Major update in DataImport. Improves interface, replaces Maatwebsite/Excel with Bos/Spout. The packages is now faster and cleaner.

Updates documentation for most of the packages.

Update composer and npm packages.

Note: Unfortunately we tagged wrongly "laravel-enso/menumanager" with 2.1.29 instead of 2.1.21. If you have the project already installed please correct this manually.

## 2.1.20
Fixes `core.index` route.

Packages update.

## 2.1.19
Adds Tabs/Tab vue components.

Makes Notifications sticky.

Improves example page.

Adds `optionsLimit` prop to VueSelect.

Fixes bugs.

## 2.1.18
Packages update.

Fixes VueSelect css.

## 2.1.17
Adds showcase for VueDatatable. The example Will be updated further.

## 2.1.16
Laravel Enso just got rid of jQuery, for good by replacing `atwho`, the latest dependency that was relying on jQuery, with a brand new custom component.

Fixes error reporting in auth views.

Adds zxcvbn for measuring password complexity.

## 2.1.15
Transitions are now fixed / more consistent.

The new toastr uses now Bulma's `notification` class instead of `message`.

## 2.1.14

Adds collapse animation for card.

Adds `extendedDocumentTitle` option to the `enso/config.php`. If this is set true it concats the app's name to the `document.title`. `document.title` is now translated.

Adds `icon` and `clickable` meta attributes for vudedatatable. `icon` is for rendering fa5 icons, while `clickable` can be used to customize behaviour when clicking specific cells from the table. The docs for vuedatatable will be extended soon to cover the new options.

Removes `favicon.ico` and `logo.svg` from the publishable resources. Now you can replace those with custom ones.

Packages update

## 2.1.13

Update to the core package AddressesManager to 2.2.0, which now uses the list of countries from
[webpatser/laravel-countries](https://github.com/webpatser/laravel-countries).

Note that since the old list and the new list are different, this is a breaking change for the existing addresses (backup your data before upgrading). We include a command that will setup the new countries table for you post-install.

## 2.1.12
Packages update

## 2.1.11
Replaced `moment.js` with the great `date-fns`.

## 2.1.10
Imports missing icons.

Adds shadow to the toastr.

## 2.1.9
We're both happy and sad...

Happy because we have finally ditched the old `toastr` lib ($. dependent) and replaced it with our new toastr/message component.

Sad because this introduces a small breaking change. If you still want to use the old toastr you will have to include it yourself (hopefully not)., or you can just replace all the `toastr.${type}` occurencies with `this.$toastr.${type}` and go *nouveau* :).

This version also fixes the fa5 import - it now uses the `shakable.es` resource.

## 2.1.8
The overlay is now red, as Nprogress.

Package updates

## 2.1.7

### General
Registers globally the FontAwesomeIcon as 'fa'. It can be used anywhere in the project with `<fa icon="icon"></fa>`, as long as the needed icon is imported in that file.

Adds a new file where new menu icons should be registered `resources/assets/js/pages/layout/sidebar/icons/app`

Includes a command that will run automatically and update all the icons from the `menus` table to the new format.

Updates all the form & table json templates to work with fa5 icons.

### VueDatatable & FormBuilder
Changes the config file to work with the new style of including fa5 icons. Be sure to overwrite / update the old config file!

## 2.1.6
Upgrades the card vue component.

Minor layout fixes for vuedatatable and formbuilder.

## 2.1.5
Adds placeholder attribute for select field in formbuilder.

Fixes placeholder prop for VueSelect.

Refactors lolcalisation text edit vue.

Fixes routes in AddressesManager.

Package updates.

## 2.1.4
Updates npm dependencies / compiles.

Fixes Select List Option builder merging problem.

Fixes Addresses published form path.

## 2.1.3
Fixes VueDatatable nrcrt alignment.

## 2.1.2
Package updates

## 2.1.1
Fixes Role.php permissions and menus syncing.

Upgrades VueDatatable to the fa5 version.

## 2.1.0

### General
This version brings a major BE refactor for all the packages.

The separation between the M and the C in MVC is much clearer now.

Routes cleanup.

The vue components that were hosted in the generic `laravel-enso/vuecomponents` package and were belonging to specific packages where moved accordingly.

The BE tests are up to date.

Frontend refactor for all dropdowns.

Upgrades icons to Font Awesome 5 in the whole project / packages.

Note: If you have this project already, after pulling the current version and before installing the new packages two commands will run automatically to ensure route compatibility and font awesome icon upgrade for the legacy db table `menus` (composer.json -> "pre-install-cmd")

### Formbuilder
Slighly refactored and brings a dedicated `ModelForm` object.

Docs update comming soon.

### Select
All the properties were renamed.

### Filemanager
Improves the interface.

### VueDatatables
Dropdowns refactored.

### Vuecomponents
Introduces the `Dropdown` component for bulma.

### 2.0.35

Lots of visual improvements and layout fixes.

Adds profile menu link on touch devices.

### 2.0.34

Package updates

## 2.0.33

### Core
The custom code for all Enso Exceptions is now 555 instead of 455.

Removes unused `ProfilePageController` structure.

Renames `LogsSuccessfulLoginListener` to `LoginLoggerListener`

Fixes redirect to login page after logout

### DataImport
Refactors the config. Refactor error reporting and adds missing translations.

### FileManager
Updates the folder structure to follow Laravel format. Improves the interface of the `FileManager` class.

### Helpers
Updates the folder structure to follow Laravel format.

Moves `EnsoException` class to the Helpers package.

`EnsoException` is excepted from the Handler's report method and therefor is extended by all the project's custom exceptions.

### Select
Refactors the main class

### VueComponents
Fixes the file uploader when consecutive multiple uploads are needed

Fixes documents download

### General
Adds custom exceptions that extend `EnsoException` were the latter was previously used. Improves the error reporting  localisation.

Refactor and clean up code in migrations, Controllers / Services.


### Upgrade instructions:
 - remove manually the `administration.users.updateProfile` route from the permissions menu
 - rename the dataimport config file from `importing.php` to `imports.php`. Remove `validationLabels` entry from `imports.php`. Place configs at the parent level - follow the format of the config from the package.
 - update the namespace for the classes provided by the helpers package: `Obj`, `Enum`, `IsActive` trait and `EnsoException`

## 2.0.32

Package updates
...

## 2.0.30

refactors the addresses routes

To upgrade do the following steps:
* update the migration batch number for `2017_12_07_150655_create_structure_for_addresses` to the latest batch + 1
* run `php artisan migrate:rollback`
* run `php artisan migrate`
* ensure that all the roles have the permissions set correctly for addresses
* manually remove the addresses.list permission

## 2.0.29
Various small fixes and cleanup for addresses

Upgraded the contacts component to use the vue-form. New routes and permissions
were added and contacts structure migration has been changed (new edit and create permissions)

To upgrade, the following steps are necessary:
* edit the migrations table record 2017_01_01_148000_create_structure_for_contacts, and set a high batch, say 999
* execute once `php artisan migrate:rollback` (so only THAT migration will be rolled back)
* execute `php artisan migrate`, so the new permissions will be inserted
* ensure that all the roles have the permissions set correctly for contacts

## 2.0.28

Upgrades the ios-switch to a new vue-switch component that is hosted in the formbuilder package

## 2.0.27
Addresses module is now included by default and is available in the owner edit page

Packages update

## 2.0.26
Improved VueForm

Packages update

## 2.0.24

Fixes login error toastr

Packages update

...

## 2.0.20

### News

Finally decided to start keeping a changelog for the main project.

### Improvements

- pages, routes and store are not under `enso` subfolder anymore in order to maintain coherence when extending the project
- dynamic loading for store and routes via `storeImporter` and `routeImporter` helper functions
- lazy loading for routes
- removed the old prototypes and refactored the code accordingly
- visual refactor for `VueForm`, `VueSelect`, `Comments` and `Documents`. `Contacts` and `Addresses` will follow shortly
- improved the Formbuilder with full validation of the template
- new component: `Popup`
- major cleanup of all components, libs, imports
- jQuery is now used only in `Comments/Inputor.vue` until we find a js only lib to replace at.js
- under `assets/js`, for `pages`, `routes` and `store` the intermediate `enso` folder was removed, in order to maintain coherence when extending the project
- dynamic loading for store and routes via `storeImporter` and `routeImporter` helper functions
- lazy loading for routes
- removes the old `modules/enso/prototypes` and refactores the code accordingly
- visual refactor for `VueForm`, `VueSelect`, `Comments` and `Documents`. `Contacts` and `Addresses` will follow shortly
- improved the Formbuilder with full validation of the template
- new component: `Popup`
- major cleanup of all components, libs, imports
- jQuery is now used only in `Comments/Inputor.vue` until we find a js only lib to replace `at.js`

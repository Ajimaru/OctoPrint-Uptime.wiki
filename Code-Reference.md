# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`90b1055`](https://github.com/Ajimaru/OctoPrint-Uptime/commit/90b1055c480b704b89ecd12eebd4844ccffd767d)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_uptime`](#octoprint_uptime) · [`octoprint_uptime.plugin`](#octoprint_uptimeplugin)

**JavaScript:** [`octoprint_uptime/static/js/settings_help.js`](#octoprint_uptimestaticjssettings_helpjs) · [`octoprint_uptime/static/js/uptime.js`](#octoprint_uptimestaticjsuptimejs)

## Python

### `octoprint_uptime`

OctoPrint-Uptime plugin package.

Displays host system and OctoPrint process uptime in the navbar and exposes
a small JSON API returning both raw seconds and formatted variants.
This module avoids importing OctoPrint/Flask at import-time so it can be
packaged and unit-tested without the OctoPrint runtime present.

### `octoprint_uptime.plugin`

OctoPrint-Uptime plugin module.

Provides system and OctoPrint process uptime for OctoPrint instances,
including API, navbar, and settings integration.

OctoPrint and Flask are imported defensively so the module can be imported,
packaged, and unit-tested in environments where neither is installed.

#### class `OctoprintUptimePlugin`

Bases: `SimpleApiPluginBase`, `AssetPluginBase`, `SettingsPluginBase`, `TemplatePluginBase`

OctoPrint plugin implementation.

Uses lazy imports for OctoPrint/Flask integration points so the module
can be imported in environments where OctoPrint is not installed.

<details>
<summary>Methods (11)</summary>

**`__init__(*args: object, **kwargs: object) -> None`**

Initialize internal state for debug, display format, and tracking.

**Parameters**

- `*args`: Positional arguments passed to the parent class.
- `**kwargs`: Keyword arguments passed to the parent class.

**`get_update_information() -> dict[str, Any]`**

Return metadata for OctoPrint's software update mechanism.

**Returns:** Update information dictionary keyed by plugin identifier.

**`is_api_protected() -> bool`**

Indicate that the plugin's API endpoint requires authentication.

**Returns:** Always True; OctoPrint enforces authentication for the endpoint.

**`get_assets() -> dict[str, list[str]]`**

Return the plugin's static asset files.

**Returns:** Dictionary mapping asset types to file lists.

**`get_template_configs() -> list[dict[str, Any]]`**

Return template configurations for the navbar and settings panes.

**Returns:** A list of template configuration dictionaries.

**`get_template_vars() -> dict[str, Any]`**

Expose the plugin version to the settings header.

**Returns:** Template variables; OctoPrint prefixes them with ``plugin_&lt;id&gt;_``.

**`is_template_autoescaped() -> bool`**

Indicate that the plugin's templates are autoescaped.

**Returns:** Always True.

**`on_settings_initialized() -> None`**

Update internal state once OctoPrint has initialized settings.

Also calls a base implementation if OctoPrint provides one.

**`on_settings_save(data: dict[str, Any]) -> None`**

Sanitize, persist, and apply the plugin settings.

**Parameters**

- `data`: Settings data to save.

**`get_settings_defaults() -> dict[str, Any]`**

Return default settings for the plugin.

OctoPrint populates ``settings.plugins.&lt;identifier&gt;`` from this mapping
so the frontend can safely bind to
``settings.plugins.octoprint_uptime.*``.

**Returns:** Mapping of setting names to default values.

**`on_api_get(_request: Any=None) -> Any`**

Handle GET requests to the plugin's API endpoint.

**Parameters**

- `_request`: The incoming request (unused).

**Returns:** A Flask JSON response with all uptime variants when Flask is available, a reduced plain dict otherwise, or an error response when the permission check fails.

</details>

#### Functions

<details>
<summary>Functions (4)</summary>

**`format_uptime(seconds: float) -> str`**

Format a duration as days, hours, minutes, and seconds.

**Parameters**

- `seconds`: The total number of seconds to format.

**Returns:** The duration as e.g. ``'1d 2h 3m 4s'``. Leading zero units are omitted, so ``61`` becomes ``'1m 1s'``.

**`format_uptime_dhm(seconds: float) -> str`**

Format a duration as days, hours, and minutes.

**Parameters**

- `seconds`: The total number of seconds to format.

**Returns:** ``'Xd Yh Zm'`` when days are present, otherwise ``'Yh Zm'``.

**`format_uptime_dh(seconds: float) -> str`**

Format a duration as days and hours.

**Parameters**

- `seconds`: The total number of seconds to format.

**Returns:** ``'Xd Yh'`` when days are present, otherwise ``'Yh'``.

**`format_uptime_d(seconds: float) -> str`**

Format a duration as whole days.

**Parameters**

- `seconds`: The total number of seconds to format.

**Returns:** The number of whole days followed by ``'d'``, e.g. ``'2d'``.

</details>

## JavaScript

### `octoprint_uptime/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>

### `octoprint_uptime/static/js/uptime.js`

Frontend module for the navbar uptime widget.

<details>
<summary>Members (1)</summary>

**`localize(text)`**

Translate a string with OctoPrint's gettext when it is available.

**Parameters**

- `text` (string): Text to translate.

**Returns (string):** The translation, or the text itself.

</details>

#### `NavbarUptimeViewModel(parameters = [])`

NavbarUptimeViewModel

Displays the system uptime in the navbar and keeps it updated via polling.

**Parameters**

- `parameters` (Array): ViewModel parameters (expects `settingsViewModel`).

<details>
<summary>Members (26)</summary>

const **`settingsVM`**

Dynamic accessor: always re-resolves settingsVM.settings to avoid stale
captures when the ViewModel is constructed before settings are loaded.

**`getPluginSettings()`**

Return the plugin-specific settings object (`settings.plugins.octoprint_uptime`).
Re-resolves on every call so that the ViewModel never holds a stale
reference captured before `settingsViewModel.settings` was ready.

**Returns (Object|boolean):** The KO-mapped plugin settings node, or `false` when unavailable (e.g. during early startup before settings are loaded).

**`getCompactToggleInterval()`**

Return the configured compact toggle interval in seconds.
Reads `compact_toggle_interval_seconds` from plugin settings and validates
the result against the allowed range (5-60). Falls back to
`DEFAULT_COMPACT_TOGGLE_INTERVAL` when settings are unavailable or the
stored value is out of range.

**Returns (number):** interval in seconds (integer, 5-60)

**`isNavbarEnabled()`**

Determine whether the navbar widget should be visible.
Returns `true` when at least one of `show_system_uptime` or
`show_octoprint_uptime` is enabled in the plugin settings, or when
settings are not yet available (fail-safe: show by default).

**Returns (boolean):**

**`showSystemUptime()`**

Check whether the system uptime entry should be shown.

**Returns (boolean):** true when enabled, false otherwise

**`showOctoprintUptime()`**

Check whether OctoPrint uptime should be shown alongside system uptime.

**Returns (boolean):** true when enabled, false otherwise

**`isIconOnly()`**

Check whether icon-only mode is enabled.
In icon-only mode, the navbar shows just the uptime icon (no text) to
save space; the uptime values stay available in the tooltip.

**Returns (boolean):** true when icon-only mode is enabled, false otherwise

**`isCompactDisplay()`**

Check whether compact display mode is enabled.
In compact mode, system and OctoPrint uptime alternate in the navbar
instead of being shown side-by-side.

**Returns (boolean):** true when compact display is enabled, false otherwise

**`displayFormat()`**

Get the configured display format (fallback to "full").

**Returns (string):** one of "full", "dhm", "dh", or "d"

**`fetchUptime()`**

Placeholder for the uptime fetcher; replaced by the real implementation below
before the first poll runs.

**Returns (boolean):** always false

**`scheduleNext(intervalSeconds = DEFAULT_POLL)`**

Schedule the next polling cycle.

**Parameters**

- `intervalSeconds` (number): seconds until next poll (clamped by caller)

**Returns (void):**

**`scheduleNextFromData(data)`**

Schedule the next polling cycle using the poll interval from the last API
response. Falls back to the local setting or `DEFAULT_POLL` if the
response does not include `poll_interval_seconds`.

**Parameters**

- `data` (Object|null): The API response object, or null/undefined.

**Returns (void):**

**`renderCompactDisplay()`**

Render the current frame of the compact display.
Reads `compactDisplayUptimeType` ("system" or "octoprint") and updates
`uptimeDisplayText` with the corresponding uptime string.

**Returns (void):**

**`scheduleCompactToggle()`**

Schedule the compact display toggle timer.
Alternates `compactDisplayUptimeType` between "system" and "octoprint"
using the interval from `getCompactToggleInterval()` (reads the
`compact_toggle_interval_seconds` plugin setting on every cycle, 5-60 s).
No-ops if already scheduled.

**Returns (void):**

**`stopCompactToggleLoop()`**

Cancel any pending compact toggle timer.
Safe to call when no timer is active.

**Returns (void):**

**`updateNavbarTooltip(data, includeOctoprint, extraLines)`**

Update navbar anchor tooltip with localized start times.
Keeps tooltip behavior identical across compact and non-compact display.

**Parameters**

- `data` (Object): API payload that may include uptime second counters.
- `includeOctoprint` (boolean): Whether to include OctoPrint start time.
- `[extraLines]` (Array&lt;string&gt;): Optional lines prepended to the tooltip (used in icon-only mode to keep the uptime values visible).

**Returns (void):**

**`fetchUptime()`**

Fetch uptime from the plugin API and update the navbar display and tooltip.
Silently updates polling interval based on server or local settings.

**Returns (void):**  

```js
// Expected API response (partial):
// {
//   "seconds": 3600,
//   "uptime": "1h 0m 0s",
//   "uptime_dhm": "1h 0m",
//   "display_format": "dhm",
//   "poll_interval_seconds": 5,
//   "uptime_available": true
// }
```

**`renderSettingsNote(data)`**

Render the "uptime unavailable" note into the settings section.

Only renders when the API explicitly reports `uptime_available: false`;
the message comes from the API when provided, otherwise from the
`data-note` attribute of the container (localized server-side).

**Parameters**

- `data` (Object): Response payload of the plugin's simple API.

**Returns (boolean):** `true` once handled.

**`onStartupComplete()`**

OctoPrint lifecycle hook - called once after all ViewModels have been
bound and the settings are fully populated.

Polling is deliberately deferred to this hook instead of starting
immediately in the constructor, so that `getPluginSettings()` can
resolve the Knockout observables from `settingsViewModel.settings`
reliably on the very first call.

**Returns (void):**

**`onSettingsShown()`**

OctoPrint lifecycle hook - called every time the settings dialog is
shown. Fetches the plugin API once and renders the "uptime could not be
determined" note into the settings section when the server reports the
uptime as unavailable.

This lives in the ViewModel rather than in an inline &lt;script&gt; in the
settings template: OctoPrint injects the templates before the bundled JS
assets (jQuery included) are loaded, so an inline block would fail with
"$ is not defined" before it could run.

**Returns (void):**

**`validateIntegerRange(rawValue, min, max, message)`**

Check that a setting value is an integer within a range.

**Parameters**

- `rawValue` (any): Value from the settings form.
- `min` (number): Smallest allowed value.
- `max` (number): Largest allowed value.
- `message` (string): Localized error text.

**Returns (string|boolean):** The error text, or false when the value is valid.

**`validateCompactToggleInterval()`**

Validate the compact toggle interval (5-60 s).

**Returns (string|boolean):** The error text, or false when valid.

**`validateDebugThrottle()`**

Validate the debug throttle (1-120 s).

**Returns (string|boolean):** The error text, or false when valid.

**`validatePollInterval()`**

Validate the polling interval (1-120 s).

**Returns (string|boolean):** The error text, or false when valid.

**`showValidationErrors(errors)`**

Show validation errors as an OctoPrint notification, or an alert as fallback.

**Parameters**

- `errors` (string[]): Error texts.

**Returns (boolean):** Always true.

**`settingsVM.save()`**

Wrapped settings save that validates numeric plugin settings before
delegating to the original `settingsViewModel.save()`.

**Returns (any):** whatever the original `settingsViewModel.save()` returns  

```js
// If validation fails, the wrapper shows an OctoPrint notification and
// does not call the original save. Example error messages:
// "Polling interval must be an integer between 1 and 120 seconds."
```

</details>

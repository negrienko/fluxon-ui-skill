# Fluxon.Components.DatePicker

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.date_picker>`, `<.date_range_picker>`, `<.date_time_picker>`.

**Contents**

- API
- Examples: date-picker
- Examples: date-range-picker
- Examples: date-time-picker

## API

Source: https://docs.fluxonui.com/Fluxon.Components.DatePicker.html

Provides `<.date_picker>`, `<.date_time_picker>`, and `<.date_range_picker>` components for calendar-based date selection in a dropdown.

This module renders a compact input that opens a floating calendar dropdown on click. It supports single, multiple, and range selection with optional time picking, configurable granularity (day, month, year), multiple navigation styles, min/max constraints, flexible disabled-date patterns, a typeable text input mode, localized labels, and roving-focus keyboard navigation.

###### Calendar vs DatePicker

Both components share the same calendar grid but serve different layout needs:

| Feature | Calendar | DatePicker |
| --- | --- | --- |
| Display | Always inline | Dropdown on click |
| Toggle | None | Button or typeable input |
| Time picker | Not supported | Supported |
| Display format | Not applicable | Configurable |

Use [`Fluxon.Components.Calendar`](Fluxon.Components.Calendar.html) when the calendar should always be visible on the page. Use DatePicker when you need a compact input that opens a calendar dropdown.

#### Usage

Render a date picker for single date selection:

```heex
<.date_picker name="appointment" label="Appointment Date" placeholder="Select a date" />
```

For date-and-time or date range selection, use the dedicated components:

```heex
<.date_time_picker
  name="meeting"
  label="Meeting Time"
  hour_cycle="h12"
  placeholder="Select date and time"
/>

<.date_range_picker
  start_name="check_in"
  end_name="check_out"
  label="Stay Period"
  placeholder="Select date range"
/>
```

#### Selection Modes

##### Single Selection

The default mode selects one date at a time. Clicking a new date replaces the previous selection. Clicking the selected date deselects it (unless `allow_deselect` is `false`):

```heex
<.date_picker name="date" label="Pick a date" />
<.date_picker name="date" label="Required date" allow_deselect={false} />
```

##### Multiple Selection

Enable with the `multiple` attribute. Each click toggles the date on or off. The calendar stays open after each selection. The toggle displays "X dates selected":

```heex
<.date_picker name="holidays[]" label="Company Holidays" multiple />
```

###### Empty Values in Multiple Select

A hidden input with an empty value is included so the field is always present in form submissions. When no dates are selected, the form data contains `[""]`. Filter out empty strings when processing:

```elixir
selected = Enum.reject(params["holidays"] || [], &(&1 == ""))
```

##### Range Selection

Use `<.date_range_picker>` for start/end date pairs. The first click sets the start date, the second click sets the end date. Dates between the two are visually highlighted. Clicking a selected endpoint clears and restarts selection:

```heex
<.date_range_picker
  start_name="check_in"
  end_name="check_out"
  label="Booking Period"
/>
```

#### Typeable Input

Replace the toggle button with a typeable text input using the `typeable` attribute. Users type dates directly using the configured format with automatic separator insertion:

```heex
<.date_picker name="date" label="Date" typeable />
```

Control the input format with `input_format`. Any format containing `dd`, `mm`, and `yyyy` separated by a consistent single-character separator is supported:

```heex
<.date_picker name="date" typeable input_format="mm/dd/yyyy" />
<.date_picker name="date" typeable input_format="dd.mm.yyyy" />
<.date_picker name="date" typeable input_format="yyyy-mm-dd" />
```

When `input_format` is not specified, the format is determined by the `locale`:

```heex
<.date_picker name="date" typeable locale="de" />
<.date_picker name="date" typeable locale="sv" />
```

###### Typeable Mode Constraints

Typeable mode requires single date selection with day granularity. It is not supported with `multiple`, range, or `granularity="month"` / `"year"`. Using `typeable` with an unsupported mode emits a compile-time warning and the toggle falls back to the standard button.

#### Granularity

Control the precision level with the `granularity` attribute. The calendar grid adapts its layout accordingly:

```heex
<.date_picker name="date" granularity="day" />
<.date_picker name="month" granularity="month" />
<.date_picker name="year" granularity="year" />
```

| Granularity | Grid | Navigation Step | Value Format | Use Case |
| --- | --- | --- | --- | --- |
| `day` | 7-column, 6 weeks | Month | `2025-01-15` | Appointments, deadlines |
| `month` | 3-column, 12 months | Year | `2025-03` | Billing periods, expiry dates |
| `year` | 3-column, 12 years | Decade | `2025` | Fiscal years, birth years |

Selected dates are normalized to the start of the period: first of the month for `"month"`, January 1st for `"year"`. All selection modes (single, multiple, range) work with every granularity.

###### Time Picker and Granularity

The time picker is only available with `granularity="day"`. Month and year modes automatically disable the time picker regardless of other attributes.

#### Navigation

The `navigation` attribute controls the calendar header UI. Choose based on how much control users need over time traversal:

```heex
<.date_picker name="date" navigation="default" />
<.date_picker name="date" navigation="extended" />
<.date_picker name="date" navigation="select" />
```

| Style | Controls | Use Case |
| --- | --- | --- |
| `default` | Previous/next month buttons with month-year title | Most pickers where dates are near the current month |
| `extended` | Adds previous/next year buttons | Booking flows that span multiple years |
| `select` | Month and year dropdown selects with previous/next buttons | Birth-date pickers or historical date selection |

Navigation buttons are automatically disabled when they would move past `min` or `max` boundaries. In `select` mode, dropdown options are limited to the valid range.

Once the dropdown is open, the calendar grid is fully keyboard navigable. Arrow keys move the focused cell (left/right by one day, month, or year depending on granularity, up/down by a full row), `Home` and `End` jump to the first and last day of the week, and `Page Up` / `Page Down` step the visible month. `Enter` or `Space` selects the focused cell. Focus moves cell to cell without changing the selection until a cell is chosen, and any date disabled by `min`, `max`, or `disabled_dates` is skipped so keyboard motion always lands on a selectable date.

#### Multi-Month Layout

The `months` attribute declares the maximum number of month grids the dropdown may render side-by-side (1..4, default `1`). The actual count adapts to the viewport so the picker stays usable from phones to ultra-wide displays:

```heex
<!-- Hotel-reservation style: two months side-by-side on tablets and up -->
<.date_range_picker start_name="check_in" end_name="check_out" months={2} />

<!-- Longer planning windows: up to four months on wide displays -->
<.date_range_picker start_name="start" end_name="end" months={4} />
```

| Viewport | Visible grids |
| --- | --- |
| `< 640px` (mobile) | 1 |
| `< 1024px` | up to 2 |
| `< 1280px` | up to 3 |
| `>= 1280px` | up to 4 |

A single set of previous/next arrows shifts every visible grid by exactly one month. Range selection, keyboard navigation, presets, time picker, and confirm-mode all work across grids. Only takes effect when `granularity` is `"day"` and `navigation` is `"default"` or `"extended"`; other combinations emit a warning and collapse to a single grid.

#### Date Constraints

##### Min and Max

Restrict the selectable date range. Dates outside the range are disabled and cannot be selected via click or keyboard:

```heex
<.date_picker name="date" min={Date.utc_today()} />
<.date_picker name="date" min={~D[2025-01-01]} max={~D[2025-12-31]} />
```

##### Disabled Dates

The `disabled_dates` attribute accepts a list of patterns to disable specific dates. Multiple patterns can be combined (union logic, a date is disabled if it matches any pattern):

```heex
<.date_picker name="date" disabled_dates={[:weekends]} />
<.date_picker name="date" disabled_dates={[~D[2025-12-25], {:month_day, 1, 1}]} />
```

Available patterns:

| Pattern | Example | Description |
| --- | --- | --- |
| [`Date`](https://hexdocs.pm/elixir/Date.html) | `~D[2025-01-15]` | Specific date |
| [`Date.Range`](https://hexdocs.pm/elixir/Date.Range.html) | `Date.range(~D[2025-01-01], ~D[2025-01-10])` | Date range |
| `:weekends` | `:weekends` | Saturdays and Sundays |
| `:weekdays` | `:weekdays` | Monday through Friday |
| `{:day, d}` | `{:day, 15}` | Day of month (every month) |
| `{:weekday, n}` | `{:weekday, 3}` | Day of week (1=Mon, 7=Sun) |
| `{:week, n}` | `{:week, 33}` | ISO week number |
| `{:month_day, m, d}` | `{:month_day, 12, 25}` | Recurring annual date |
| `{:month, m}` | `{:month, 4}` | Entire month |
| `{:year, y}` | `{:year, 2025}` | Entire year |

Keyboard navigation automatically skips disabled dates.

###### Client-Side Only

Date constraints provide client-side validation only. Always implement corresponding server-side validation using Ecto changesets.

#### Date and Time Picker

The `<.date_time_picker>` combines calendar date selection with time input fields, supporting both 12-hour and 24-hour formats:

```heex
<.date_time_picker name="appointment" label="Time" hour_cycle="h12" />
<.date_time_picker name="meeting" label="Meeting" hour_cycle="h23" />
```

The time interface provides hour and minute inputs with direct keyboard entry, arrow-key increment and decrement, and AM/PM toggle via the `a` and `p` keys in 12-hour mode. Time inputs are disabled until a date is selected.

Set `show_seconds` to add a seconds input. The default display format then includes seconds as well:

```heex
<.date_time_picker name="started_at" label="Started at" show_seconds />
```

Date time pickers require [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html) or [`DateTime`](https://hexdocs.pm/elixir/DateTime.html) field types in your schema:

```elixir
schema "appointments" do
  field :scheduled_at, :naive_datetime
end
```

Time values follow the same wall-clock model as dates. See the Time Zones section for handling users outside UTC.

#### Time Zones

The picker is a wall-clock component. It emits and consumes the exact date and time the user sees, with no timezone attached, the same way the native `datetime-local` input behaves. Selected values are never converted across time zones, so what the user picks is what your `handle_event` receives. This keeps the component predictable and leaves timezone handling to your application at two boundaries: the value you send in, and the value you receive back.

The highlighted "today" needs no configuration: when `today` is omitted the client highlights the browser's local date, correct for the user's time zone for single-locale and multi-zone apps alike. Set `today` only when the server must control the value: deterministic rendering (tests, screenshots) or anchoring to a non-clock date such as a business "today".

##### Time-zone-aware constraints

`min`, `max`, and `disabled_dates` are wall-clock values, enforced exactly as you pass them. When a bound is relative to the current day (for example "today or later"), compute it in the user's time zone so it matches the day they see. The usual setup sends the browser time zone through connect params and resolves it on the server, where the same `timezone` also serves "Receiving the value" below:

```javascript
// app.js
let liveSocket = new LiveSocket("/live", Socket, {
  params: {
    _csrf_token: csrfToken,
    timezone: Intl.DateTimeFormat().resolvedOptions().timeZone
  }
})
```

```elixir
# In your LiveView mount/3
def mount(_params, _session, socket) do
  timezone = Phoenix.LiveView.get_connect_params(socket)["timezone"] || "Etc/UTC"
  today = DateTime.now!(timezone) |> DateTime.to_date()
  {:ok, assign(socket, timezone: timezone, today: today)}
end
```

```heex
<.date_picker name="date" min={@today} />
```

##### Receiving the value

A submitted value is a wall-clock [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html) with no zone, for example `~N[2025-03-10 14:30:00]`, meaning "2:30 PM in the user's head". To store it as an absolute instant, interpret it in the user's zone first, then shift to UTC. Labeling it UTC directly would shift the instant for anyone outside UTC:

```elixir
def handle_event("save", %{"appointment" => value}, socket) do
  naive = NaiveDateTime.from_iso8601!(value)

  utc =
    case DateTime.from_naive(naive, socket.assigns.timezone) do
      {:ok, dt} -> DateTime.shift_zone!(dt, "Etc/UTC")
      {:ambiguous, first, _second} -> DateTime.shift_zone!(first, "Etc/UTC")
      {:gap, _just_before, just_after} -> DateTime.shift_zone!(just_after, "Etc/UTC")
    end

  # persist utc...
end
```

The `:ambiguous` and `:gap` clauses handle daylight saving transitions, where a wall-clock time can occur twice or not at all. They require a configured time zone database such as `tz`.

#### Display Format

Customize how dates appear in the toggle using `display_format` with [strftime](https://hexdocs.pm/elixir/Calendar.html#strftime/3) patterns:

```heex
<.date_picker name="date" display_format="%Y-%m-%d" />
<.date_picker name="date" display_format="%B %-d, %Y" />
<.date_time_picker name="dt" display_format="%B %-d, %Y at %I:%M %p" />
```

The format automatically adjusts for month and year granularity unless explicitly overridden. Time format specifiers (`%H`, `%I`, `%M`, `%p`) should only be used with `date_time_picker`.

#### Closing Behavior

Control when the calendar dropdown closes with the `close` attribute:

| Mode | Behavior | Use Case |
| --- | --- | --- |
| `auto` | Closes immediately after selection (default) | Single-date pickers where one click is enough |
| `manual` | Stays open after selection | Multi-step selections such as time picking after the date |
| `confirm` | Shows Cancel/Apply buttons, requires explicit confirmation | Workflows where mistakes are costly and the user should commit before applying |

```heex
<.date_picker name="date" close="auto" />
<.date_picker name="date" close="manual" />
<.date_picker name="date" close="confirm" />
```

###### Auto Mode Fallback

The component automatically uses manual close behavior when features require multiple interactions (time picker, range selection, multiple selection).

The toggle opens and closes the dropdown on click, and `Enter` or `Space` does the same while it is focused. While open, focus is trapped inside the panel so `Tab` and `Shift+Tab` cycle through the header controls, day grid, and time fields and wrap at the edges rather than leaking into the surrounding form. Pressing `Escape`, clicking outside the panel, or completing a selection in `auto` mode closes the dropdown and returns focus to the toggle. In `confirm` mode, `Escape` and outside clicks discard the pending selection.

#### Presets

Display a sidebar of preset date shortcuts next to the calendar grid using the `presets` attribute. Each preset is a tuple with a label and one or two dates:

```heex
<.date_picker
  name="date"
  presets={[
    {"Today", Date.utc_today()},
    {"Tomorrow", Date.add(Date.utc_today(), 1)},
    {"A week from now", Date.add(Date.utc_today(), 7)},
    {"A month from now", Date.shift(Date.utc_today(), month: 1)}
  ]}
/>
```

For range pickers, pass three-element tuples with start and end dates:

```heex
<.date_range_picker
  start_name="start"
  end_name="end"
  presets={[
    {"This week", ~D[2026-02-23], ~D[2026-02-28]},
    {"Next week", ~D[2026-03-02], ~D[2026-03-08]}
  ]}
/>
```

Clicking a preset selects the date(s) and navigates the calendar. The active preset is highlighted when the current selection matches. In `confirm` mode, preset selections are pending until Apply is clicked.

#### Sizes

Scale the toggle for different contexts. The selected size also drives the inner padding and the size of inner-affix icons:

```heex
<.date_picker name="date" size="xs" />
<.date_picker name="date" size="sm" />
<.date_picker name="date" size="md" />
<.date_picker name="date" size="lg" />
<.date_picker name="date" size="xl" />
```

| Size | Height | Use Case |
| --- | --- | --- |
| `xs` | 28px | Compact UI, dashboard widgets |
| `sm` | 32px | Secondary inputs, sidebar forms |
| `md` | 36px | Default size, suitable for most forms |
| `lg` | 40px | Primary selections, larger touch targets |
| `xl` | 44px | Hero sections, prominent forms |

#### Clearable

Set `clearable` to render a reset button inside the field. The button appears only when a value is present and stays hidden while the field is empty or disabled. Clearing resets the underlying inputs and dispatches a `change` event so form bindings such as `phx-change` are notified:

```heex
<.date_picker name="date" label="Date" clearable placeholder="Select date" />
```

It works across every mode. In range mode both endpoints reset together, and in multiple mode every selected date is removed:

```heex
<.date_range_picker start_name="from" end_name="to" clearable />
<.date_picker name="dates[]" multiple clearable />
<.date_picker name="date" typeable clearable />
```

#### Affixes

##### Inner Affixes

Add content inside the toggle border. Icons are automatically sized to match:

```heex
<.date_picker name="date" label="Date" placeholder="Select date">
  <:inner_prefix>
    <.icon name="hero-calendar-days" class="icon" />
  </:inner_prefix>
</.date_picker>
```

##### Outer Affixes

Place content outside the toggle border for buttons, labels, or interactive elements:

```heex
<.date_picker name="date" label="Due Date" placeholder="Select date">
  <:outer_prefix class="px-3 text-foreground-soft">Due:</:outer_prefix>
  <:outer_suffix>
    <.button size="md">Apply</.button>
  </:outer_suffix>
</.date_picker>
```

###### Size Matching with Affixes

Match the `size` of buttons or components in affix slots with the date picker's `size`:

```heex
<.date_picker name="date" size="lg">
  <:outer_suffix>
    <.button size="lg">Action</.button>
  </:outer_suffix>
</.date_picker>
```

#### Form Integration

Use the `field` attribute to bind to a Phoenix form field for automatic value tracking, error handling, and form submission:

```heex
<.form :let={f} for={@changeset} phx-change="validate">
  <.date_picker field={f[:appointment_date]} label="Appointment Date" />
</.form>
```

Range selection with form fields:

```heex
<.form :let={f} for={@changeset}>
  <.date_range_picker
    start_field={f[:start_date]}
    end_field={f[:end_date]}
    label="Booking Period"
  />
</.form>
```

For standalone usage without a form, use `name` and `value` directly:

```heex
<.date_picker name="date" value={~D[2025-06-15]} />
<.date_range_picker start_name="from" end_name="to" start_value={@from} end_value={@to} />
```

###### Type Handling

The component accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html) structs, and ISO 8601 strings. Multiple selection accepts lists of these types. Form values are submitted as ISO 8601 strings.

#### Week Start

Customize which day appears in the first column:

```heex
<.date_picker name="date" week_start={1} />
```

| Value | Weekday | Common Usage |
| --- | --- | --- |
| 0 | Sunday | Default (US, Canada) |
| 1 | Monday | Europe, ISO 8601 |
| 5 | Friday | Islamic countries |
| 6 | Saturday | Nepal |

#### Locale

The `locale` attribute localizes weekday abbreviations, month names, navigation labels, time picker labels, and confirmation button text. The locale also determines defaults for `week_start`, `input_format`, `hour_cycle`, and `display_format` when those attributes are not explicitly set. Unsupported locales fall back to English:

```heex
<.date_picker name="fecha" label="Fecha" locale="es" />
<.date_time_picker name="rdv" label="Rendez-vous" locale="fr" />
<.date_picker name="datum" label="Datum" locale="de" navigation="select" />
```

Supported locales: `ar`, `bg`, `cs`, `da`, `de`, `el`, `en`, `es`, `fi`, `fr`, `hi`, `hr`, `hu`, `it`, `ja`, `ko`, `nb`, `nl`, `pl`, `pt`, `pt-BR`, `ro`, `ru`, `sk`, `sr`, `sv`, `th`, `tr`, `uk`, `vi`, `zh`.

###### Translating Labels and Placeholders

The `locale` attribute translates the component's own text (month names, weekday abbreviations, button labels). Attributes like `placeholder`, `label`, and `help_text` should be translated by your application (for example, via Gettext).

#### Examples

##### Business Day Appointment

```heex
<.date_picker
  name="appointment"
  label="Appointment Date"
  min={Date.utc_today()}
  max={Date.add(Date.utc_today(), 60)}
  disabled_dates={[:weekends]}
  navigation="select"
  placeholder="Choose your appointment date"
>
  <:inner_prefix>
    <.icon name="hero-calendar-days" class="icon" />
  </:inner_prefix>
</.date_picker>
```

##### Hotel Booking Range

```heex
<.date_range_picker
  start_name="check_in"
  end_name="check_out"
  label="Stay Period"
  min={Date.utc_today()}
  max={Date.add(Date.utc_today(), 365)}
  display_format="%a, %b %-d"
  placeholder="Select your stay dates"
/>
```

##### Meeting Scheduler with Time

```heex
<.date_time_picker
  name="meeting"
  label="Meeting"
  hour_cycle="h12"
  min={Date.utc_today()}
  display_format="%B %-d, %Y at %I:%M %p"
  placeholder="Choose meeting time"
/>
```

##### Birth Date with Select Navigation

```heex
<.date_picker
  name="birth_date"
  label="Date of Birth"
  min={~D[1900-01-01]}
  max={Date.utc_today()}
  navigation="select"
  display_format="%B %-d, %Y"
  placeholder="Select birth date"
/>
```

##### Month/Year Pickers

```heex
<.date_picker name="report_month" label="Report Period" granularity="month" />
<.date_picker name="grad_year" label="Graduation Year" granularity="year" />
```

##### Multiple Date Selection

```heex
<.date_picker
  name="holidays[]"
  label="Company Holidays"
  multiple
  close="manual"
  min={~D[2025-01-01]}
  max={~D[2025-12-31]}
  placeholder="Select holiday dates"
/>
```

#### Animation

The calendar fades in and out. Change the speed with a `duration-*` class, turn the animation off with `duration-0`, and change the effect with `data-closed:` classes, which set how it looks while closed:

```heex
<.date_picker name="date" class="duration-0" />
<.date_picker name="date" class="origin-top-left data-closed:scale-95" />
```

The last one also grows as it opens. See the [Animation guide](animation.html) for easing and more effects.

#### Constraining the Field Width

By default, the field fills the width of its container. To narrow only the field while keeping the label, description, and help text at their natural width, apply a width utility to any ancestor that targets `[data-part=field-root]`:

```heex
<div class="**:data-[part=field-root]:max-w-xs">
  <.date_picker label="Start date" name="start" />
</div>
```

This pattern works uniformly across all Fluxon input-shaped form components.


#### Component reference

##### `<.date_picker>`

Renders a date picker that opens a floating calendar dropdown from a toggle button (or a typeable text input when `typeable` is set).

Use this component when the field needs a compact, dropdown-driven date input. It supports single selection (default) and multiple selection (with `multiple={true}`), configurable granularity (day, month, year), min/max constraints, disabled-date patterns, presets, and configurable closing behavior. Bind to a Phoenix form field with `field`, or use `name` and `value` directly for standalone usage.

```heex
<.date_picker
  field={f[:appointment_date]}
  label="Appointment Date"
  min={Date.utc_today()}
  placeholder="Select a date"
/>
```

#### Attributes

- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - Binds the date picker to a Phoenix form field for automatic name, value, and error derivation. When provided, `name` and `value` are inferred from the form field. Validation errors display automatically when the field has been used.
- `name` (`:any`) - Sets the form input name for the date picker. Required when not using the `field` attribute. For multiple selections, append `[]` to the name (e.g., `"holidays[]"`); the suffix is added automatically when binding to a form field with `multiple={true}`.
- `value` (`:any`) - Sets the currently selected date value. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 strings. In multiple mode, accepts a list of date values. When using `field`, the value is derived automatically.
- `typeable` (`:boolean`) - Replaces the toggle button with a text input that accepts manually typed dates. Users type the full date using the configured `input_format` separator (for example, `01/15/2025`); separators are inserted automatically as the user types and invalid dates are silently ignored. A small calendar button on the right still opens the dropdown.
  Only supported in single-date mode with day granularity. Combining `typeable` with `multiple`, `range`, or non-day granularity emits a compile-time warning and falls back to the standard toggle button.
  Defaults to `false`.
- `input_format` (`:string`) - Sets the format for the typeable text input when `typeable={true}`. Accepts any format string containing `dd`, `mm`, and `yyyy` separated by a consistent single-character separator (for example, `/`, `.`, `-`).
  Examples: `"mm/dd/yyyy"`, `"dd/mm/yyyy"`, `"dd.mm.yyyy"`, `"yyyy-mm-dd"`, `"yyyy/mm/dd"`.
  When not specified, the format is determined by the `locale`. For example, `locale="de"` defaults to `"dd.mm.yyyy"` and `locale="sv"` defaults to `"yyyy-mm-dd"`. Invalid format strings emit a compile-time warning and fall back to the locale default.
  Defaults to `nil`.
- `close` (`:string`) - Controls when the calendar dropdown closes after a selection.
    - `"auto"` - Closes immediately after a single selection. Best for simple single-date pickers. Coerced to `"manual"` when `multiple` or `time_picker` is enabled.
    - `"manual"` - Stays open after each selection so the user can pick again or interact with the time picker.
    - `"confirm"` - Stays open and renders Cancel and Apply buttons. The selection only commits when the user clicks Apply. Best for high-stakes selections where mistakes are costly.
  Defaults to `"auto"`. Must be one of `"auto"`, `"manual"`, or `"confirm"`.
- `id` (`:any`) - Sets the unique identifier for the date picker. When not provided, defaults to the form field id (if using `field`) or the `name` attribute. The id is used to generate sub-element ids like `{id}-toggle`, `{id}-typeable-input`, and `{id}-calendar`.
  Defaults to `nil`.
- `autofocus` (`:boolean`) - Renders the toggle (or typeable input) with the `autofocus` attribute, focusing the field automatically when the page loads. Useful for single-field forms or modals that should be ready for input on open.
  Defaults to `false`.
- `clearable` (`:boolean`) - Renders a clear button inside the field that resets the selected value. The button appears only when a value is present and is hidden while the field is empty or disabled. Clearing resets every underlying input (both endpoints in range mode, every date in multiple mode) and dispatches a `change` event on the hidden inputs so form bindings such as `phx-change` are notified.
  Defaults to `false`.
- `min` ([`Date`](https://hexdocs.pm/elixir/Date.html)) - Specifies the earliest selectable date. Dates before this boundary are visually dimmed, cannot be selected via click or keyboard, and navigation buttons are disabled when they would move past this date. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 date strings.
  Defaults to `nil`.
- `max` ([`Date`](https://hexdocs.pm/elixir/Date.html)) - Specifies the latest selectable date. Dates after this boundary are visually dimmed, cannot be selected via click or keyboard, and navigation buttons are disabled when they would move past this date. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 date strings.
  Defaults to `nil`.
- `today` (`:any`) - Sets the date treated as "today", which controls the highlighted current day and the default visible month when no value is selected. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), or ISO 8601 strings, normalized to a [`Date`](https://hexdocs.pm/elixir/Date.html).
  When omitted, the client highlights the browser's local date, so the current day is correct for the user's time zone with no configuration. Set this to let the server control the value instead: for deterministic rendering (tests, screenshots) or anchoring to a non-clock date. See the "Time Zones" section for details.
  Defaults to `nil`.
- `week_start` (`:integer`) - Determines which day of the week appears in the first column of the day grid. When not provided, the value is derived from the component's locale.
    - `0` - Sunday (common in the US and Canada)
    - `1` - Monday (common in Europe and ISO 8601)
    - `2` - Tuesday
    - `3` - Wednesday
    - `4` - Thursday
    - `5` - Friday (common in some Middle Eastern locales)
    - `6` - Saturday
  Defaults to `nil`.
- `size` (`:string`) - Controls the height and inner padding of the toggle, along with the size of affix icons.
    - `"xs"` - 28px tall. Use for compact UIs and dashboard widgets.
    - `"sm"` - 32px tall. Use for secondary inputs and sidebar forms.
    - `"md"` - 36px tall. Default size, suitable for most forms.
    - `"lg"` - 40px tall. Use for primary selections and larger touch targets.
    - `"xl"` - 44px tall. Use for hero sections and prominent forms.
  Defaults to `"md"`. Must be one of `"xs"`, `"sm"`, `"md"`, `"lg"`, or `"xl"`.
- `class` (`:any`) - Additional CSS classes applied to the calendar dropdown panel (the floating wrapper that contains the calendar grid, presets, time picker, and confirmation buttons). Merged with the default styles.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `granularity` (`:string`) - Controls the selection precision and the layout of the calendar grid. Selected values are normalized to the start of the period.
    - `"day"` - 7-column grid showing individual days. Navigates by month. Best for appointment dates and deadlines.
    - `"month"` - 3-column grid showing 12 months. Navigates by year. Dates normalize to the first of the month. Best for billing periods and expiry dates.
    - `"year"` - 3-column grid showing 12 years. Navigates by decade. Dates normalize to January 1st. Best for fiscal years and birth years.
  Defaults to `"day"`. Must be one of `"day"`, `"month"`, or `"year"`.
- `hide_outside_days` (`:boolean`) - Controls whether the day grid fills the leading and trailing empty cells with days from the previous and next month. Only affects `day` granularity.
    - `false` (default): renders a padded six-week grid, with outside-month days dimmed. The grid keeps a constant height across months.
    - `true`: renders only the current month's days. Leading and trailing cells are left blank and full outside-month weeks are dropped, so the grid uses four to six rows depending on the month and its height changes as you navigate. With multiple `months`, side-by-side grids may differ in height.
  Defaults to `false`.
- `navigation` (`:string`) - Controls the navigation interface in the calendar header. Buttons and dropdown options are automatically constrained to the `min`/`max` range.
    - `"default"` - Previous/next month arrows with a month-year title. Best for most pickers.
    - `"extended"` - Adds previous/next year arrows for faster traversal across years. Best for booking flows that span multiple years.
    - `"select"` - Month and year dropdown selects beside the next/previous arrows. Best for birth-date pickers or historical date selection.
  Defaults to `"default"`. Must be one of `"default"`, `"extended"`, or `"select"`.
- `months` (`:integer`) - Maximum number of month grids to render side-by-side in the calendar dropdown (1..4). The actual number of visible grids adapts to the viewport width and is capped at the declared maximum:
  | Viewport | Visible grids |
  | --- | --- |
  | `< 640px` (mobile) | 1 |
  | `< 1024px` | up to 2 |
  | `< 1280px` | up to 3 |
  | `>= 1280px` | up to 4 |
  Each visible grid shares one set of previous/next arrows that shift every grid by one month. Useful for date range pickers where users benefit from seeing multiple months at once (hotel reservations, travel booking). Only takes effect when `granularity` is `"day"` and `navigation` is `"default"` or `"extended"`; otherwise falls back to a single grid.
  Defaults to `1`.
- `disabled` (`:boolean`) - Disables the entire date picker when set to `true`. The toggle becomes non-interactive, the dropdown will not open, and the field appears visually muted.
  Defaults to `false`.
- `label` (`:string`) - Sets the primary label text displayed above the date picker. Renders as a `<label>` element and is associated with the toggle (or typeable input) via the `for` attribute.
  Defaults to `nil`.
- `sublabel` (`:string`) - Specifies secondary text displayed inline beside the main label. Useful for adding optional context like "(optional)" or a brief clarification.
  Defaults to `nil`.
- `description` (`:string`) - Provides a longer description rendered below the label and above the date picker field. Useful for instructions or additional context about the expected selection.
  Defaults to `nil`.
- `help_text` (`:string`) - Displays helper text below the date picker field. Useful for formatting hints, selection guidance, or contextual information that the user should see while filling out the form.
  Defaults to `nil`.
- `placeholder` (`:string`) - Sets the text shown in the toggle when no date is selected. Also used as the placeholder for the typeable input when `typeable` is enabled.
  Defaults to `nil`.
- `errors` (`:list`) - Specifies error messages to display below the date picker field. When using the `field` attribute (or `start_field`/`end_field` for ranges), errors are automatically derived from form validation. Each error renders as a styled error message.
  Defaults to `[]`.
- `disabled_dates` (`:list`) - Specifies dates, date ranges, or recurring patterns to disable. Disabled dates are visually dimmed with a strikethrough, cannot be selected, and keyboard navigation skips over them. Patterns combine with union logic: a date is disabled if it matches any pattern. Accepts:
    - Specific dates: `~D[2025-01-15]`
    - Date ranges: `Date.range(~D[2025-01-01], ~D[2025-01-10])`
    - Day shortcuts: `:weekends`, `:weekdays`
    - Day of month: `{:day, 15}` (every month)
    - Weekday: `{:weekday, 3}` (1=Monday, 7=Sunday)
    - ISO week: `{:week, 33}`
    - Recurring annual dates: `{:month_day, 12, 25}`
    - Month pattern: `{:month, 4}` (entire month, every year)
    - Year pattern: `{:year, 2025}` (entire year)
  Defaults to `[]`.
- `allow_deselect` (`:boolean`) - Controls whether clicking an already-selected date deselects it. Defaults to `true`.
    - In single mode, clicking the selected date clears the value.
    - In multiple mode, at least one date must remain selected when `false`.
    - In range mode, clicking the start date of a complete range will not clear both values when `false`.
  Set to `false` when a selection is always required.
  Defaults to `true`.
- `locale` (`:string`) - Sets the locale for localizing weekday abbreviations, month names, navigation labels, time picker labels, and confirmation buttons. Defaults to `"en"`. The locale also drives defaults for `week_start`, `input_format`, `hour_cycle`, and `display_format` when those attributes are not explicitly set. Unsupported locales fall back to English.
  Supports a wide range of languages including `ar`, `de`, `es`, `fr`, `ja`, `ko`, `pt-BR`, `zh`, and others.
  Defaults to `"en"`.
- `presets` (`:list`) - Renders a sidebar of preset date shortcuts beside the calendar grid. Clicking a preset selects the date(s) and navigates the calendar to the matching view. The active preset is highlighted when it matches the current selection. In `confirm` mode, preset selections are pending until Apply is clicked.
  Each preset is a tuple with the label as the first element:
    - Single date: `{"Today", ~D[2026-02-28]}` or `{"Today", Date.utc_today()}`
    - Date range (for `date_range_picker`): `{"This week", ~D[2026-02-24], ~D[2026-02-28]}`
  Defaults to `[]`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the picker dropdown finishes opening (after the enter animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the picker dropdown finishes closing (after the leave animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `multiple` (`:boolean`) - Enables multiple-date selection when set to `true`. Each click toggles a date on or off, the calendar stays open after each selection, and the toggle text shows a "X dates selected" summary. The form submits an array of dates; one hidden input is rendered per selected date. Append `[]` to the `name` for proper array parameter parsing.
  Defaults to `false`.
- `display_format` (`:string`) - Sets the strftime format used to display the selected date(s) in the toggle. When not provided, the format is derived from the locale and adapts to the granularity (month-only or year-only formats are used for non-day granularities unless overridden).
  Common patterns:
    - `"%Y-%m-%d"` - ISO format (2024-01-01)
    - `"%b %-d, %Y"` - Short month (Jan 1, 2024)
    - `"%B %-d, %Y"` - Full month (January 1, 2024)
    - `"%d/%m/%Y"` - European format (01/01/2024)
    - `"%m/%d/%Y"` - US format (01/01/2024)
  Time directives (`%H`, `%I`, `%M`, `%p`) should only be used with `date_time_picker/1`. See [strftime/3](https://hexdocs.pm/elixir/Calendar.html#strftime/3) for the full list of directives.
  Defaults to `nil`.

#### Slots

- `inner_prefix` - Content placed *inside* the date picker field's border, before the date display. Ideal for icons or short textual prefixes. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner prefix container.
- `outer_prefix` - Content placed *outside* and before the date picker field. Useful for buttons, dropdowns, or other interactive elements associated with the date picker's start. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer prefix container.
- `inner_suffix` - Content placed *inside* the date picker field's border, after the date display. Suitable for icons, clear buttons, or loading indicators. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner suffix container.
- `outer_suffix` - Content placed *outside* and after the date picker field. Useful for action buttons or other controls related to the date picker's end. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer suffix container.

##### `<.date_range_picker>`

Renders a date range picker for selecting a start date and end date pair.

Use this component for booking flows, reservation periods, reporting windows, or any scenario where two related dates must be captured together. The first click sets the start date, the second click sets the end date, and dates between the two are visually highlighted. Bind a pair of form fields with `start_field` and `end_field`, or use `start_name`/`end_name` with `start_value`/`end_value` for standalone usage. Two hidden inputs are rendered for form submission, one per endpoint.

```heex
<.date_range_picker
  start_name="check_in"
  end_name="check_out"
  label="Stay Period"
  min={Date.utc_today()}
  placeholder="Select your dates"
/>
```

#### Attributes

- `start_field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - Binds the range start date to a Phoenix form field. When provided, `start_name` and `start_value` are inferred from the field. Validation errors from both start and end fields are collected and displayed together. Must be used with `end_field`.
- `end_field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - Binds the range end date to a Phoenix form field. When provided, `end_name` and `end_value` are inferred from the field. Must be used with `start_field`.
- `start_name` (`:any`) - Sets the form input name for the start date. Required when not using `start_field`. The hidden input for the start date uses this name for form submission.
- `end_name` (`:any`) - Sets the form input name for the end date. Required when not using `end_field`. The hidden input for the end date uses this name for form submission.
- `start_value` (`:any`) - Sets the initial start date for the range. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 strings. The start date is highlighted at the beginning of the visual range.
- `end_value` (`:any`) - Sets the initial end date for the range. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 strings. The end date is highlighted at the end of the visual range.
- `close` (`:string`) - Controls when the calendar dropdown closes after a selection.
    - `"manual"` (default) - Stays open after each selection so the user can refine the start, end, or jump to a different month. Best when a typeable input or presets sit alongside the calendar.
    - `"auto"` - Closes once both endpoints are picked. Best for compact flows where the next step depends on the completed range.
    - `"confirm"` - Stays open and renders Cancel and Apply buttons. The selection only commits when the user clicks Apply.
  Defaults to `"manual"`. Must be one of `"auto"`, `"manual"`, or `"confirm"`.
- `id` (`:any`) - Sets the unique identifier for the date picker. When not provided, defaults to the form field id (if using `field`) or the `name` attribute. The id is used to generate sub-element ids like `{id}-toggle`, `{id}-typeable-input`, and `{id}-calendar`.
  Defaults to `nil`.
- `autofocus` (`:boolean`) - Renders the toggle (or typeable input) with the `autofocus` attribute, focusing the field automatically when the page loads. Useful for single-field forms or modals that should be ready for input on open.
  Defaults to `false`.
- `clearable` (`:boolean`) - Renders a clear button inside the field that resets the selected value. The button appears only when a value is present and is hidden while the field is empty or disabled. Clearing resets every underlying input (both endpoints in range mode, every date in multiple mode) and dispatches a `change` event on the hidden inputs so form bindings such as `phx-change` are notified.
  Defaults to `false`.
- `min` ([`Date`](https://hexdocs.pm/elixir/Date.html)) - Specifies the earliest selectable date. Dates before this boundary are visually dimmed, cannot be selected via click or keyboard, and navigation buttons are disabled when they would move past this date. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 date strings.
  Defaults to `nil`.
- `max` ([`Date`](https://hexdocs.pm/elixir/Date.html)) - Specifies the latest selectable date. Dates after this boundary are visually dimmed, cannot be selected via click or keyboard, and navigation buttons are disabled when they would move past this date. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 date strings.
  Defaults to `nil`.
- `today` (`:any`) - Sets the date treated as "today", which controls the highlighted current day and the default visible month when no value is selected. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), or ISO 8601 strings, normalized to a [`Date`](https://hexdocs.pm/elixir/Date.html).
  When omitted, the client highlights the browser's local date, so the current day is correct for the user's time zone with no configuration. Set this to let the server control the value instead: for deterministic rendering (tests, screenshots) or anchoring to a non-clock date. See the "Time Zones" section for details.
  Defaults to `nil`.
- `week_start` (`:integer`) - Determines which day of the week appears in the first column of the day grid. When not provided, the value is derived from the component's locale.
    - `0` - Sunday (common in the US and Canada)
    - `1` - Monday (common in Europe and ISO 8601)
    - `2` - Tuesday
    - `3` - Wednesday
    - `4` - Thursday
    - `5` - Friday (common in some Middle Eastern locales)
    - `6` - Saturday
  Defaults to `nil`.
- `size` (`:string`) - Controls the height and inner padding of the toggle, along with the size of affix icons.
    - `"xs"` - 28px tall. Use for compact UIs and dashboard widgets.
    - `"sm"` - 32px tall. Use for secondary inputs and sidebar forms.
    - `"md"` - 36px tall. Default size, suitable for most forms.
    - `"lg"` - 40px tall. Use for primary selections and larger touch targets.
    - `"xl"` - 44px tall. Use for hero sections and prominent forms.
  Defaults to `"md"`. Must be one of `"xs"`, `"sm"`, `"md"`, `"lg"`, or `"xl"`.
- `class` (`:any`) - Additional CSS classes applied to the calendar dropdown panel (the floating wrapper that contains the calendar grid, presets, time picker, and confirmation buttons). Merged with the default styles.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `granularity` (`:string`) - Controls the selection precision and the layout of the calendar grid. Selected values are normalized to the start of the period.
    - `"day"` - 7-column grid showing individual days. Navigates by month. Best for appointment dates and deadlines.
    - `"month"` - 3-column grid showing 12 months. Navigates by year. Dates normalize to the first of the month. Best for billing periods and expiry dates.
    - `"year"` - 3-column grid showing 12 years. Navigates by decade. Dates normalize to January 1st. Best for fiscal years and birth years.
  Defaults to `"day"`. Must be one of `"day"`, `"month"`, or `"year"`.
- `hide_outside_days` (`:boolean`) - Controls whether the day grid fills the leading and trailing empty cells with days from the previous and next month. Only affects `day` granularity.
    - `false` (default): renders a padded six-week grid, with outside-month days dimmed. The grid keeps a constant height across months.
    - `true`: renders only the current month's days. Leading and trailing cells are left blank and full outside-month weeks are dropped, so the grid uses four to six rows depending on the month and its height changes as you navigate. With multiple `months`, side-by-side grids may differ in height.
  Defaults to `false`.
- `navigation` (`:string`) - Controls the navigation interface in the calendar header. Buttons and dropdown options are automatically constrained to the `min`/`max` range.
    - `"default"` - Previous/next month arrows with a month-year title. Best for most pickers.
    - `"extended"` - Adds previous/next year arrows for faster traversal across years. Best for booking flows that span multiple years.
    - `"select"` - Month and year dropdown selects beside the next/previous arrows. Best for birth-date pickers or historical date selection.
  Defaults to `"default"`. Must be one of `"default"`, `"extended"`, or `"select"`.
- `months` (`:integer`) - Maximum number of month grids to render side-by-side in the calendar dropdown (1..4). The actual number of visible grids adapts to the viewport width and is capped at the declared maximum:
  | Viewport | Visible grids |
  | --- | --- |
  | `< 640px` (mobile) | 1 |
  | `< 1024px` | up to 2 |
  | `< 1280px` | up to 3 |
  | `>= 1280px` | up to 4 |
  Each visible grid shares one set of previous/next arrows that shift every grid by one month. Useful for date range pickers where users benefit from seeing multiple months at once (hotel reservations, travel booking). Only takes effect when `granularity` is `"day"` and `navigation` is `"default"` or `"extended"`; otherwise falls back to a single grid.
  Defaults to `1`.
- `disabled` (`:boolean`) - Disables the entire date picker when set to `true`. The toggle becomes non-interactive, the dropdown will not open, and the field appears visually muted.
  Defaults to `false`.
- `label` (`:string`) - Sets the primary label text displayed above the date picker. Renders as a `<label>` element and is associated with the toggle (or typeable input) via the `for` attribute.
  Defaults to `nil`.
- `sublabel` (`:string`) - Specifies secondary text displayed inline beside the main label. Useful for adding optional context like "(optional)" or a brief clarification.
  Defaults to `nil`.
- `description` (`:string`) - Provides a longer description rendered below the label and above the date picker field. Useful for instructions or additional context about the expected selection.
  Defaults to `nil`.
- `help_text` (`:string`) - Displays helper text below the date picker field. Useful for formatting hints, selection guidance, or contextual information that the user should see while filling out the form.
  Defaults to `nil`.
- `placeholder` (`:string`) - Sets the text shown in the toggle when no date is selected. Also used as the placeholder for the typeable input when `typeable` is enabled.
  Defaults to `nil`.
- `errors` (`:list`) - Specifies error messages to display below the date picker field. When using the `field` attribute (or `start_field`/`end_field` for ranges), errors are automatically derived from form validation. Each error renders as a styled error message.
  Defaults to `[]`.
- `disabled_dates` (`:list`) - Specifies dates, date ranges, or recurring patterns to disable. Disabled dates are visually dimmed with a strikethrough, cannot be selected, and keyboard navigation skips over them. Patterns combine with union logic: a date is disabled if it matches any pattern. Accepts:
    - Specific dates: `~D[2025-01-15]`
    - Date ranges: `Date.range(~D[2025-01-01], ~D[2025-01-10])`
    - Day shortcuts: `:weekends`, `:weekdays`
    - Day of month: `{:day, 15}` (every month)
    - Weekday: `{:weekday, 3}` (1=Monday, 7=Sunday)
    - ISO week: `{:week, 33}`
    - Recurring annual dates: `{:month_day, 12, 25}`
    - Month pattern: `{:month, 4}` (entire month, every year)
    - Year pattern: `{:year, 2025}` (entire year)
  Defaults to `[]`.
- `allow_deselect` (`:boolean`) - Controls whether clicking an already-selected date deselects it. Defaults to `true`.
    - In single mode, clicking the selected date clears the value.
    - In multiple mode, at least one date must remain selected when `false`.
    - In range mode, clicking the start date of a complete range will not clear both values when `false`.
  Set to `false` when a selection is always required.
  Defaults to `true`.
- `locale` (`:string`) - Sets the locale for localizing weekday abbreviations, month names, navigation labels, time picker labels, and confirmation buttons. Defaults to `"en"`. The locale also drives defaults for `week_start`, `input_format`, `hour_cycle`, and `display_format` when those attributes are not explicitly set. Unsupported locales fall back to English.
  Supports a wide range of languages including `ar`, `de`, `es`, `fr`, `ja`, `ko`, `pt-BR`, `zh`, and others.
  Defaults to `"en"`.
- `presets` (`:list`) - Renders a sidebar of preset date shortcuts beside the calendar grid. Clicking a preset selects the date(s) and navigates the calendar to the matching view. The active preset is highlighted when it matches the current selection. In `confirm` mode, preset selections are pending until Apply is clicked.
  Each preset is a tuple with the label as the first element:
    - Single date: `{"Today", ~D[2026-02-28]}` or `{"Today", Date.utc_today()}`
    - Date range (for `date_range_picker`): `{"This week", ~D[2026-02-24], ~D[2026-02-28]}`
  Defaults to `[]`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the picker dropdown finishes opening (after the enter animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the picker dropdown finishes closing (after the leave animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `display_format` (`:string`) - Sets the strftime format used to display the selected date range in the toggle. Both endpoints are formatted with the same pattern and joined by a separator. When not provided, the format is derived from the locale.
  Common patterns:
    - `"%Y-%m-%d"` - ISO format (2024-01-01)
    - `"%b %-d, %Y"` - Short month (Jan 1, 2024)
    - `"%B %-d, %Y"` - Full month (January 1, 2024)
    - `"%d/%m/%Y"` - European format (01/01/2024)
    - `"%m/%d/%Y"` - US format (01/01/2024)
  See [strftime/3](https://hexdocs.pm/elixir/Calendar.html#strftime/3) for the full list of format directives.
  Defaults to `nil`.

#### Slots

- `inner_prefix` - Content placed *inside* the date picker field's border, before the date display. Ideal for icons or short textual prefixes. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner prefix container.
- `outer_prefix` - Content placed *outside* and before the date picker field. Useful for buttons, dropdowns, or other interactive elements associated with the date picker's start. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer prefix container.
- `inner_suffix` - Content placed *inside* the date picker field's border, after the date display. Suitable for icons, clear buttons, or loading indicators. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner suffix container.
- `outer_suffix` - Content placed *outside* and after the date picker field. Useful for action buttons or other controls related to the date picker's end. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer suffix container.

##### `<.date_time_picker>`

Renders a date and time picker that combines calendar selection with hour and minute inputs, plus optional seconds and AM/PM inputs.

Use this component when the field needs both a date and a time, such as appointments, meetings, or scheduled events. It is functionally equivalent to `date_picker/1` with `time_picker={true}`, with the `hour_cycle` and `display_format` defaults adjusted to include time. Requires a [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html) or [`DateTime`](https://hexdocs.pm/elixir/DateTime.html) field on the schema; the component treats all values as UTC.

```heex
<.date_time_picker
  name="meeting"
  label="Meeting"
  hour_cycle="h12"
  display_format="%B %-d, %Y at %I:%M %p"
  placeholder="Choose meeting time"
/>
```

#### Attributes

- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - Binds the date picker to a Phoenix form field for automatic name, value, and error derivation. When provided, `name` and `value` are inferred from the form field. Validation errors display automatically when the field has been used.
- `name` (`:any`) - Sets the form input name for the date picker. Required when not using the `field` attribute. For multiple selections, append `[]` to the name (e.g., `"holidays[]"`); the suffix is added automatically when binding to a form field with `multiple={true}`.
- `value` (`:any`) - Sets the currently selected date value. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 strings. In multiple mode, accepts a list of date values. When using `field`, the value is derived automatically.
- `typeable` (`:boolean`) - Replaces the toggle button with a text input that accepts manually typed dates. Users type the full date using the configured `input_format` separator (for example, `01/15/2025`); separators are inserted automatically as the user types and invalid dates are silently ignored. A small calendar button on the right still opens the dropdown.
  Only supported in single-date mode with day granularity. Combining `typeable` with `multiple`, `range`, or non-day granularity emits a compile-time warning and falls back to the standard toggle button.
  Defaults to `false`.
- `input_format` (`:string`) - Sets the format for the typeable text input when `typeable={true}`. Accepts any format string containing `dd`, `mm`, and `yyyy` separated by a consistent single-character separator (for example, `/`, `.`, `-`).
  Examples: `"mm/dd/yyyy"`, `"dd/mm/yyyy"`, `"dd.mm.yyyy"`, `"yyyy-mm-dd"`, `"yyyy/mm/dd"`.
  When not specified, the format is determined by the `locale`. For example, `locale="de"` defaults to `"dd.mm.yyyy"` and `locale="sv"` defaults to `"yyyy-mm-dd"`. Invalid format strings emit a compile-time warning and fall back to the locale default.
  Defaults to `nil`.
- `close` (`:string`) - Controls when the calendar dropdown closes after a selection.
    - `"auto"` - Closes immediately after a single selection. Best for simple single-date pickers. Coerced to `"manual"` when `multiple` or `time_picker` is enabled.
    - `"manual"` - Stays open after each selection so the user can pick again or interact with the time picker.
    - `"confirm"` - Stays open and renders Cancel and Apply buttons. The selection only commits when the user clicks Apply. Best for high-stakes selections where mistakes are costly.
  Defaults to `"auto"`. Must be one of `"auto"`, `"manual"`, or `"confirm"`.
- `id` (`:any`) - Sets the unique identifier for the date picker. When not provided, defaults to the form field id (if using `field`) or the `name` attribute. The id is used to generate sub-element ids like `{id}-toggle`, `{id}-typeable-input`, and `{id}-calendar`.
  Defaults to `nil`.
- `autofocus` (`:boolean`) - Renders the toggle (or typeable input) with the `autofocus` attribute, focusing the field automatically when the page loads. Useful for single-field forms or modals that should be ready for input on open.
  Defaults to `false`.
- `clearable` (`:boolean`) - Renders a clear button inside the field that resets the selected value. The button appears only when a value is present and is hidden while the field is empty or disabled. Clearing resets every underlying input (both endpoints in range mode, every date in multiple mode) and dispatches a `change` event on the hidden inputs so form bindings such as `phx-change` are notified.
  Defaults to `false`.
- `min` ([`Date`](https://hexdocs.pm/elixir/Date.html)) - Specifies the earliest selectable date. Dates before this boundary are visually dimmed, cannot be selected via click or keyboard, and navigation buttons are disabled when they would move past this date. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 date strings.
  Defaults to `nil`.
- `max` ([`Date`](https://hexdocs.pm/elixir/Date.html)) - Specifies the latest selectable date. Dates after this boundary are visually dimmed, cannot be selected via click or keyboard, and navigation buttons are disabled when they would move past this date. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), or ISO 8601 date strings.
  Defaults to `nil`.
- `today` (`:any`) - Sets the date treated as "today", which controls the highlighted current day and the default visible month when no value is selected. Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), or ISO 8601 strings, normalized to a [`Date`](https://hexdocs.pm/elixir/Date.html).
  When omitted, the client highlights the browser's local date, so the current day is correct for the user's time zone with no configuration. Set this to let the server control the value instead: for deterministic rendering (tests, screenshots) or anchoring to a non-clock date. See the "Time Zones" section for details.
  Defaults to `nil`.
- `week_start` (`:integer`) - Determines which day of the week appears in the first column of the day grid. When not provided, the value is derived from the component's locale.
    - `0` - Sunday (common in the US and Canada)
    - `1` - Monday (common in Europe and ISO 8601)
    - `2` - Tuesday
    - `3` - Wednesday
    - `4` - Thursday
    - `5` - Friday (common in some Middle Eastern locales)
    - `6` - Saturday
  Defaults to `nil`.
- `size` (`:string`) - Controls the height and inner padding of the toggle, along with the size of affix icons.
    - `"xs"` - 28px tall. Use for compact UIs and dashboard widgets.
    - `"sm"` - 32px tall. Use for secondary inputs and sidebar forms.
    - `"md"` - 36px tall. Default size, suitable for most forms.
    - `"lg"` - 40px tall. Use for primary selections and larger touch targets.
    - `"xl"` - 44px tall. Use for hero sections and prominent forms.
  Defaults to `"md"`. Must be one of `"xs"`, `"sm"`, `"md"`, `"lg"`, or `"xl"`.
- `class` (`:any`) - Additional CSS classes applied to the calendar dropdown panel (the floating wrapper that contains the calendar grid, presets, time picker, and confirmation buttons). Merged with the default styles.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `granularity` (`:string`) - Controls the selection precision and the layout of the calendar grid. Selected values are normalized to the start of the period.
    - `"day"` - 7-column grid showing individual days. Navigates by month. Best for appointment dates and deadlines.
    - `"month"` - 3-column grid showing 12 months. Navigates by year. Dates normalize to the first of the month. Best for billing periods and expiry dates.
    - `"year"` - 3-column grid showing 12 years. Navigates by decade. Dates normalize to January 1st. Best for fiscal years and birth years.
  Defaults to `"day"`. Must be one of `"day"`, `"month"`, or `"year"`.
- `hide_outside_days` (`:boolean`) - Controls whether the day grid fills the leading and trailing empty cells with days from the previous and next month. Only affects `day` granularity.
    - `false` (default): renders a padded six-week grid, with outside-month days dimmed. The grid keeps a constant height across months.
    - `true`: renders only the current month's days. Leading and trailing cells are left blank and full outside-month weeks are dropped, so the grid uses four to six rows depending on the month and its height changes as you navigate. With multiple `months`, side-by-side grids may differ in height.
  Defaults to `false`.
- `navigation` (`:string`) - Controls the navigation interface in the calendar header. Buttons and dropdown options are automatically constrained to the `min`/`max` range.
    - `"default"` - Previous/next month arrows with a month-year title. Best for most pickers.
    - `"extended"` - Adds previous/next year arrows for faster traversal across years. Best for booking flows that span multiple years.
    - `"select"` - Month and year dropdown selects beside the next/previous arrows. Best for birth-date pickers or historical date selection.
  Defaults to `"default"`. Must be one of `"default"`, `"extended"`, or `"select"`.
- `months` (`:integer`) - Maximum number of month grids to render side-by-side in the calendar dropdown (1..4). The actual number of visible grids adapts to the viewport width and is capped at the declared maximum:
  | Viewport | Visible grids |
  | --- | --- |
  | `< 640px` (mobile) | 1 |
  | `< 1024px` | up to 2 |
  | `< 1280px` | up to 3 |
  | `>= 1280px` | up to 4 |
  Each visible grid shares one set of previous/next arrows that shift every grid by one month. Useful for date range pickers where users benefit from seeing multiple months at once (hotel reservations, travel booking). Only takes effect when `granularity` is `"day"` and `navigation` is `"default"` or `"extended"`; otherwise falls back to a single grid.
  Defaults to `1`.
- `disabled` (`:boolean`) - Disables the entire date picker when set to `true`. The toggle becomes non-interactive, the dropdown will not open, and the field appears visually muted.
  Defaults to `false`.
- `label` (`:string`) - Sets the primary label text displayed above the date picker. Renders as a `<label>` element and is associated with the toggle (or typeable input) via the `for` attribute.
  Defaults to `nil`.
- `sublabel` (`:string`) - Specifies secondary text displayed inline beside the main label. Useful for adding optional context like "(optional)" or a brief clarification.
  Defaults to `nil`.
- `description` (`:string`) - Provides a longer description rendered below the label and above the date picker field. Useful for instructions or additional context about the expected selection.
  Defaults to `nil`.
- `help_text` (`:string`) - Displays helper text below the date picker field. Useful for formatting hints, selection guidance, or contextual information that the user should see while filling out the form.
  Defaults to `nil`.
- `placeholder` (`:string`) - Sets the text shown in the toggle when no date is selected. Also used as the placeholder for the typeable input when `typeable` is enabled.
  Defaults to `nil`.
- `errors` (`:list`) - Specifies error messages to display below the date picker field. When using the `field` attribute (or `start_field`/`end_field` for ranges), errors are automatically derived from form validation. Each error renders as a styled error message.
  Defaults to `[]`.
- `disabled_dates` (`:list`) - Specifies dates, date ranges, or recurring patterns to disable. Disabled dates are visually dimmed with a strikethrough, cannot be selected, and keyboard navigation skips over them. Patterns combine with union logic: a date is disabled if it matches any pattern. Accepts:
    - Specific dates: `~D[2025-01-15]`
    - Date ranges: `Date.range(~D[2025-01-01], ~D[2025-01-10])`
    - Day shortcuts: `:weekends`, `:weekdays`
    - Day of month: `{:day, 15}` (every month)
    - Weekday: `{:weekday, 3}` (1=Monday, 7=Sunday)
    - ISO week: `{:week, 33}`
    - Recurring annual dates: `{:month_day, 12, 25}`
    - Month pattern: `{:month, 4}` (entire month, every year)
    - Year pattern: `{:year, 2025}` (entire year)
  Defaults to `[]`.
- `allow_deselect` (`:boolean`) - Controls whether clicking an already-selected date deselects it. Defaults to `true`.
    - In single mode, clicking the selected date clears the value.
    - In multiple mode, at least one date must remain selected when `false`.
    - In range mode, clicking the start date of a complete range will not clear both values when `false`.
  Set to `false` when a selection is always required.
  Defaults to `true`.
- `locale` (`:string`) - Sets the locale for localizing weekday abbreviations, month names, navigation labels, time picker labels, and confirmation buttons. Defaults to `"en"`. The locale also drives defaults for `week_start`, `input_format`, `hour_cycle`, and `display_format` when those attributes are not explicitly set. Unsupported locales fall back to English.
  Supports a wide range of languages including `ar`, `de`, `es`, `fr`, `ja`, `ko`, `pt-BR`, `zh`, and others.
  Defaults to `"en"`.
- `presets` (`:list`) - Renders a sidebar of preset date shortcuts beside the calendar grid. Clicking a preset selects the date(s) and navigates the calendar to the matching view. The active preset is highlighted when it matches the current selection. In `confirm` mode, preset selections are pending until Apply is clicked.
  Each preset is a tuple with the label as the first element:
    - Single date: `{"Today", ~D[2026-02-28]}` or `{"Today", Date.utc_today()}`
    - Date range (for `date_range_picker`): `{"This week", ~D[2026-02-24], ~D[2026-02-28]}`
  Defaults to `[]`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the picker dropdown finishes opening (after the enter animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the picker dropdown finishes closing (after the leave animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `hour_cycle` (`:string`) - Selects the hour cycle for the time picker, following CLDR conventions.
    - `"h12"` - 12-hour format with an AM/PM selector. Best for English-speaking locales.
    - `"h23"` - 24-hour format. Best for most non-English locales and technical contexts.
  When not provided, the value is derived from the `locale`. For example, `locale="de"` defaults to `"h23"` while `locale="en"` defaults to `"h12"`.
  Defaults to `nil`.
- `show_seconds` (`:boolean`) - Adds a seconds input to the time picker. When `display_format` is not provided, the default format also shows seconds. When disabled, seconds in the value are kept as they are but cannot be edited.
  Defaults to `false`.
- `time_format` (`:string`) - Deprecated. Use `hour_cycle` instead. Accepts `"12"` or `"24"` for backwards compatibility; values are mapped to the equivalent `hour_cycle` value with a runtime warning.
  Defaults to `nil`.
- `display_format` (`:string`) - Sets the strftime format used to display the selected date and time in the toggle. When not provided, the format is derived from the locale and defaults to a date-and-time pattern such as `"%b %-d %I:%M %p"`.
  Common patterns:
    - `"%Y-%m-%d %H:%M:%S"` - ISO format with 24-hour time (2024-01-01 14:30:00)
    - `"%B %-d, %Y at %I:%M %p"` - Full month with 12-hour time (January 1, 2024 at 02:30 PM)
    - `"%d/%m/%Y %H:%M"` - European format with 24-hour time (01/01/2024 14:30)
    - `"%m/%d/%Y %I:%M %p"` - US format with 12-hour time (01/01/2024 02:30 PM)
    - `"%a, %b %-d at %I:%M %p"` - Short format (Mon, Jan 1 at 02:30 PM)
  See [strftime/3](https://hexdocs.pm/elixir/Calendar.html#strftime/3) for the full list of format directives.
  Defaults to `nil`.

#### Slots

- `inner_prefix` - Content placed *inside* the date picker field's border, before the date display. Ideal for icons or short textual prefixes. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner prefix container.
- `outer_prefix` - Content placed *outside* and before the date picker field. Useful for buttons, dropdowns, or other interactive elements associated with the date picker's start. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer prefix container.
- `inner_suffix` - Content placed *inside* the date picker field's border, after the date display. Suitable for icons, clear buttons, or loading indicators. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner suffix container.
- `outer_suffix` - Content placed *outside* and after the date picker field. Useful for action buttons or other controls related to the date picker's end. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer suffix container.

## Examples: date-picker

Source: https://fluxonui.com/components/date-picker

Dropdown calendar for date selection, with single or multiple modes and day, month, or year granularity.

#### Basic

```heex
<.date_picker name="date" />
```

#### Label and sublabel

```heex
<.date_picker name="event_date" label="Event date" sublabel="Required" />
```

#### Description and help text

Use `description` for the rule above the field and `help_text` for the hint below it.

```heex
<.date_picker
  name="appointment"
  label="Appointment date"
  description="We will confirm by email within one business day."
  help_text="Pick any weekday in the next month."
/>
```

#### Custom placeholder

```heex
<.date_picker name="due_date" placeholder="Choose a due date" />
```

#### Pre-selected value

Pass a `Date`, `NaiveDateTime`, `DateTime`, or ISO 8601 string.

```heex
<.date_picker name="kickoff" value={Date.utc_today()} />
```

#### Sizes

```heex
<.date_picker name="date" size="xs" />
<.date_picker name="date" size="sm" />
<.date_picker name="date" size="md" />
<.date_picker name="date" size="lg" />
<.date_picker name="date" size="xl" />
```

#### Disabled

```heex
<.date_picker name="locked" value={Date.utc_today()} disabled />
```

#### Required selection

`allow_deselect={false}` prevents clearing the value once a date is chosen.

```heex
<.date_picker
  name="contract_date"
  label="Contract date"
  value={Date.utc_today()}
  allow_deselect={false}
/>
```

#### Clearable

Set `clearable` to render a reset button inside the field. It only appears once a value is present, and clearing dispatches a `change` event so `phx-change` bindings are notified. Works in every mode. Multiple selection clears every date.

```heex
<.date_picker name="renewal" label="Renewal date" value={Date.utc_today()} clearable />
<.date_picker name="blackout[]" label="Blackout dates" multiple clearable />
<.date_picker name="ship_date" label="Ship date" typeable clearable />
```

#### Error state

```heex
<.date_picker
  name="deadline"
  label="Deadline"
  errors={["Please pick a date in the future"]}
/>
```

#### Leading icon

Use `:inner_prefix` to place an icon inside the toggle border.

```heex
<.date_picker name="leading_icon_date" placeholder="Select a date">
  <:inner_prefix>
    <.icon name="hero-calendar" class="icon" />
  </:inner_prefix>
</.date_picker>
```

#### Outer prefix label

`:outer_prefix` renders content in an attached cell, sharing the field's border.

```heex
<.date_picker name="due" placeholder="Select a date">
  <:outer_prefix class="px-3 text-foreground-soft">Due</:outer_prefix>
</.date_picker>
```

#### Outer suffix action

Pair the field with a button or other action through `:outer_suffix`.

```heex
<.date_picker name="filter_date" placeholder="Filter by date">
  <:outer_suffix>
    <.button variant="outline">Apply</.button>
  </:outer_suffix>
</.date_picker>
```

#### Min and max

Constrain the selectable range. Calendar navigation buttons disable past the boundaries.

```heex
<.date_picker
  name="window"
  min={Date.utc_today()}
  max={Date.add(Date.utc_today(), 30)}
/>
```

#### Weekdays only

Use the `:weekends` shortcut to disable Saturdays and Sundays.

```heex
<.date_picker name="business_day" disabled_dates={[:weekends]} />
```

#### Holiday calendar

Combine specific dates with recurring annual patterns. Disabled days are dimmed and struck through.

```heex
<.date_picker
  name="delivery_date"
  disabled_dates={[
    ~D[2026-12-24],
    ~D[2026-12-31],
    {:month_day, 12, 25},
    {:month_day, 1, 1}
  ]}
/>
```

#### Recurring weekday pattern

Disable a specific weekday with `{:weekday, n}`, where 1 is Monday and 7 is Sunday.

```heex
<.date_picker
  name="clinic_visit"
  disabled_dates={[{:weekday, 1}]}
/>
```

#### US display format

```heex
<.date_picker name="date" value={Date.utc_today()} display_format="%m/%d/%Y" />
```

#### European display format

```heex
<.date_picker name="date" value={Date.utc_today()} display_format="%d.%m.%Y" />
```

#### Long display format

```heex
<.date_picker name="date" value={Date.utc_today()} display_format="%A, %B %-d, %Y" />
```

#### Multiple selection

Set `multiple` to toggle dates on and off. The toggle reads "X dates selected" once two or more are picked.

```heex
<.date_picker
  name="holidays[]"
  label="Company holidays"
  multiple
  placeholder="Select holidays"
/>
```

#### Multiple within a range

Combine `multiple` with `min`/`max` for fixed-window selection like a fiscal year.

```heex
<.date_picker
  name="pto[]"
  multiple
  min={~D[2026-01-01]}
  max={~D[2026-12-31]}
/>
```

#### Typeable input

Replaces the toggle with a text input. Separators are inserted automatically while typing.

```heex
<.date_picker name="typed_date" label="Date" typeable />
```

#### Typeable with custom input format

Override the input mask with `input_format`. Any combination of `dd`, `mm`, and `yyyy` with a single-character separator is valid.

```heex
<.date_picker
  name="dob"
  typeable
  input_format="dd/mm/yyyy"
/>
```

#### Month granularity

Renders a 3-column month grid. Selected values normalize to the first of the month. The field shows `Oct 2026` by default; pass `display_format` to spell out the month or use your own wording.

```heex
<.date_picker name="report_month" granularity="month" />
<.date_picker name="billing_month" granularity="month" display_format="%B %Y" />
```

#### Year granularity

Year-only mode for fiscal years and birth years. Values normalize to January 1st.

```heex
<.date_picker name="grad_year" granularity="year" />
```

#### Extended navigation

Adds previous/next year arrows alongside the month arrows for faster traversal.

```heex
<.date_picker name="date" navigation="extended" />
```

#### Multi-month layout

`months` (1..4) renders calendar grids side-by-side. The visible count adapts to the viewport.

```heex
<.date_picker name="multi_month_date" label="Event date" months={2} />
```

#### Select navigation

Month and year dropdowns next to the arrows. The classic birth-date pattern.

```heex
<.date_picker
  name="birth_date"
  navigation="select"
  min={~D[1900-01-01]}
  max={Date.utc_today()}
/>
```

#### Week starts on Monday

Shifts the first column of the day grid. Defaults to Sunday; set to `1` for ISO 8601.

```heex
<.date_picker name="date" week_start={1} />
```

#### Confirm mode

Adds Cancel/Apply buttons that commit the selection only on Apply.

```heex
<.date_picker name="date" close="confirm" />
```

#### Stay open after selection

`close="manual"` keeps the dropdown open after a date is picked so adjacent controls stay reachable.

```heex
<.date_picker name="date" close="manual" />
```

#### Preset shortcuts

Render a sidebar of one-click jumps next to the calendar. The active preset highlights when it matches the selection.

```heex
<.date_picker
  name="reminder"
  presets={[
    {"Today", Date.utc_today()},
    {"Tomorrow", Date.add(Date.utc_today(), 1)},
    {"In a week", Date.add(Date.utc_today(), 7)},
    {"In a month", Date.shift(Date.utc_today(), month: 1)}
  ]}
/>
```

#### Spanish locale

`locale` translates weekday and month names. Translate your own labels separately, for example via Gettext.

```heex
<.date_picker
  name="fecha"
  label="Fecha"
  placeholder="Selecciona una fecha"
  locale="es"
/>
```

#### German locale

German defaults pull in `dd.mm.yyyy` formatting and a Monday week start automatically.

```heex
<.date_picker
  name="datum"
  label="Datum"
  locale="de"
  navigation="select"
/>
```

#### Japanese locale

```heex
<.date_picker
  name="date_ja"
  label="æ¥ä»"
  placeholder="æ¥ä»ãé¸æ"
  locale="ja"
/>
```

#### Form integration

```
Changes: %{}
```

```heex
<.form :let={f} for={@form} phx-change="validate">
  <.date_picker field={f[:date]} />
</.form>
```

```elixir
def handle_event("validate", %{"data" => _params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end
```

#### Linked range with a number input

Two date pickers and a `number_input` bound to the same form, kept in sync from the handler. Picking the departure auto-advances the return picker; changing any of the three recomputes the others. A backdrop overlay covers the form while the server is processing.

```heex
<div class="relative group space-y-4">
  <.form :let={f} for={@form} as={:trip} phx-change="update" class="grid grid-cols-3 gap-4">
    <.date_picker id="depart" field={f[:depart]} label="Depart" />
    <.date_picker id="return" field={f[:return]} label="Return" />
    <.number_input field={f[:nights]} label="Nights" min={1} max={365} />
  </.form>

  <div class="flex gap-2">
    <.button size="sm" variant="outline" phx-click="preset" phx-value-key="weekend">
      This weekend
    </.button>

    <.button
      size="sm"
      variant="ghost"
      phx-click={
        JS.push("reset")
        |> Fluxon.close_date_picker("depart")
        |> Fluxon.close_date_picker("return")
      }
    >
      Reset
    </.button>
  </div>

  <div
    aria-hidden="true"
    class={[
      "absolute inset-0 z-20 flex items-center justify-center rounded-base",
      "bg-overlay/60 backdrop-blur-xs",
      "opacity-0 pointer-events-none transition-opacity duration-150",
      "group-has-[.phx-click-loading]:opacity-100 group-has-[.phx-click-loading]:pointer-events-auto",
      "group-has-[.phx-change-loading]:opacity-100 group-has-[.phx-change-loading]:pointer-events-auto"
    ]}
  >
    <.loading variant="ring" class="size-6 text-foreground" label="Updating" />
  </div>
</div>
```

```elixir
def handle_event("update", %{"_target" => target, "trip" => params}, socket) do
  depart = parse_date(params["depart"])
  return = parse_date(params["return"])
  nights = parse_int(params["nights"])

  {depart, return, nights} = recompute(target, depart, return, nights)

  socket = assign_trip(socket, depart, return, nights)

  socket =
    if target == ["trip", "depart"] do
      socket
      |> Fluxon.close_date_picker("depart")
      |> Fluxon.open_date_picker("return")
    else
      socket
    end

  {:noreply, socket}
end

def handle_event("preset", %{"key" => "weekend"}, socket) do
  today = Date.utc_today()
  friday = next_weekday(today, 5)
  sunday = Date.add(friday, 2)

  {:noreply,
   socket
   |> assign_trip(friday, sunday, 2)
   |> Fluxon.open_date_picker("return")}
end

defp recompute(["trip", "depart"], depart, return, nights) do
  return = if Date.compare(return, depart) != :gt, do: Date.add(depart, max(nights, 1)), else: return
  {depart, return, Date.diff(return, depart)}
end

defp recompute(["trip", "return"], depart, return, _nights) do
  return = if Date.compare(return, depart) != :gt, do: Date.add(depart, 1), else: return
  {depart, return, Date.diff(return, depart)}
end

defp recompute(["trip", "nights"], depart, _return, nights) do
  nights = nights |> max(1) |> min(365)
  {depart, Date.add(depart, nights), nights}
end
```

## Examples: date-range-picker

Source: https://fluxonui.com/components/date-range-picker

Dropdown calendar for picking a start and end date, with presets and granularity options.

#### Basic

```heex
<.date_range_picker start_name="start" end_name="end" />
```

#### Label and sublabel

```heex
<.date_range_picker
  start_name="trip_start"
  end_name="trip_end"
  label="Trip dates"
  sublabel="Required"
/>
```

#### Description and help text

Use `description` for the rule above the field and `help_text` for the hint below it.

```heex
<.date_range_picker
  start_name="stay_start"
  end_name="stay_end"
  label="Stay dates"
  description="Check-in is after 3pm; check-out before 11am."
  help_text="Up to 30 nights per booking."
/>
```

#### Pre-selected range

Pass `start_value` and `end_value` as `Date`, `NaiveDateTime`, `DateTime`, or ISO 8601 strings.

```heex
<.date_range_picker
  start_name="report_start"
  end_name="report_end"
  start_value={Date.utc_today()}
  end_value={Date.add(Date.utc_today(), 6)}
/>
```

#### Sizes

```heex
<.date_range_picker start_name="start" end_name="end" size="xs" />
<.date_range_picker start_name="start" end_name="end" size="sm" />
<.date_range_picker start_name="start" end_name="end" size="md" />
<.date_range_picker start_name="start" end_name="end" size="lg" />
<.date_range_picker start_name="start" end_name="end" size="xl" />
```

#### Disabled

```heex
<.date_range_picker
  start_name="start"
  end_name="end"
  start_value={Date.utc_today()}
  end_value={Date.add(Date.utc_today(), 3)}
  disabled
/>
```

#### Required range

`allow_deselect={false}` keeps an existing range from being cleared by clicking its start.

```heex
<.date_range_picker
  start_name="contract_start"
  end_name="contract_end"
  label="Contract period"
  start_value={Date.utc_today()}
  end_value={Date.add(Date.utc_today(), 14)}
  allow_deselect={false}
/>
```

#### Clearable

Set `clearable` to render a reset button inside the field. Both endpoints reset together, and clearing dispatches a `change` event so `phx-change` bindings are notified.

```heex
<.date_range_picker
  start_name="trip_start"
  end_name="trip_end"
  label="Trip dates"
  start_value={Date.utc_today()}
  end_value={Date.add(Date.utc_today(), 7)}
  clearable
/>
```

#### Error state

```heex
<.date_range_picker
  start_name="window_start"
  end_name="window_end"
  label="Reporting window"
  errors={["End date must be after the start date"]}
/>
```

#### Leading icon

Use `:inner_prefix` to render an icon inside the field's border.

```heex
<.date_range_picker
  start_name="event_start"
  end_name="event_end"
  placeholder="Select range"
>
  <:inner_prefix>
    <.icon name="hero-calendar" class="icon" />
  </:inner_prefix>
</.date_range_picker>
```

#### Outer prefix label

`:outer_prefix` renders an attached cell that shares the field's border.

```heex
<.date_range_picker
  start_name="filter_start"
  end_name="filter_end"
  placeholder="Select range"
>
  <:outer_prefix class="px-3 text-foreground-soft">Period</:outer_prefix>
</.date_range_picker>
```

#### Min and max

Constrain the selectable window. Calendar navigation disables past the boundaries.

```heex
<.date_range_picker
  start_name="booking_start"
  end_name="booking_end"
  min={Date.utc_today()}
  max={Date.add(Date.utc_today(), 90)}
/>
```

#### Weekdays only

Use the `:weekends` shortcut to skip Saturdays and Sundays.

```heex
<.date_range_picker
  start_name="campaign_start"
  end_name="campaign_end"
  disabled_dates={[:weekends]}
/>
```

#### Holiday calendar

Combine specific dates with recurring annual patterns. Disabled days are dimmed and struck through.

```heex
<.date_range_picker
  start_name="ship_start"
  end_name="ship_end"
  disabled_dates={[
    ~D[2026-12-24],
    ~D[2026-12-31],
    {:month_day, 12, 25},
    {:month_day, 1, 1}
  ]}
/>
```

#### Display format

Both endpoints share the same strftime pattern in the toggle.

```heex
<.date_range_picker
  start_name="conf_start"
  end_name="conf_end"
  start_value={Date.utc_today()}
  end_value={Date.add(Date.utc_today(), 4)}
  display_format="%b %-d, %Y"
/>
```

#### Month granularity

Set `granularity="month"` for a 3-column month grid. Endpoints normalize to the first of the month.

```heex
<.date_range_picker
  start_name="quarter_start"
  end_name="quarter_end"
  granularity="month"
/>
```

#### Extended navigation

Adds previous/next year arrows alongside the month arrows for ranges that span years.

```heex
<.date_range_picker
  start_name="start"
  end_name="end"
  navigation="extended"
/>
```

#### Multi-month layout

`months` (1..4) renders calendar grids side-by-side. The visible count adapts to the viewport.

```heex
<.date_range_picker
  start_name="check_in"
  end_name="check_out"
  label="Stay dates"
  months={2}
/>
```

#### Select navigation

`navigation="select"` adds month and year dropdowns beside the arrows for jumping across years.

```heex
<.date_range_picker
  start_name="history_start"
  end_name="history_end"
  navigation="select"
  min={~D[2000-01-01]}
  max={Date.utc_today()}
/>
```

#### Week starts on Monday

Shifts the first column of the day grid. Defaults to Sunday; set to `1` for ISO 8601.

```heex
<.date_range_picker
  start_name="start"
  end_name="end"
  week_start={1}
/>
```

#### Confirm mode

`close="confirm"` shows Cancel and Apply buttons; the range commits only on Apply.

```heex
<.date_range_picker
  start_name="start"
  end_name="end"
  close="confirm"
/>
```

#### Range presets

Render a sidebar of one-click range shortcuts. Each preset is a three-tuple `{label, start, end}`.

```heex
<.date_range_picker
  start_name="analytics_start"
  end_name="analytics_end"
  presets={[
    {"Today", Date.utc_today(), Date.utc_today()},
    {"Yesterday", Date.add(Date.utc_today(), -1), Date.add(Date.utc_today(), -1)},
    {"Last 7 days", Date.add(Date.utc_today(), -6), Date.utc_today()},
    {"Last 30 days", Date.add(Date.utc_today(), -29), Date.utc_today()},
    {"This month", Date.beginning_of_month(Date.utc_today()), Date.utc_today()}
  ]}
/>
```

#### Spanish locale

`locale` translates weekday and month names. Translate your own labels separately, for example via Gettext.

```heex
<.date_range_picker
  start_name="es_start"
  end_name="es_end"
  label="Periodo"
  placeholder="Selecciona un periodo"
  locale="es"
/>
```

#### German locale

German pulls in `dd.mm.yyyy` formatting and a Monday week start automatically.

```heex
<.date_range_picker
  start_name="de_start"
  end_name="de_end"
  label="Zeitraum"
  locale="de"
  navigation="select"
/>
```

#### Form integration

```
Changes: %{}
```

```heex
<.form :let={f} for={@form} phx-change="validate">
  <.date_range_picker
    start_field={f[:departure_date]}
    end_field={f[:return_date]}
    min={Date.utc_today()}
    max={Date.add(Date.utc_today(), 365)}
    navigation="extended"
    placeholder="Flight date"
  />
</.form>
```

```elixir
def handle_event("validate", %{"data" => _params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end
```

## Examples: date-time-picker

Source: https://fluxonui.com/components/date-time-picker

Dropdown calendar with hour, minute, and second inputs, in 12 or 24-hour cycles.

#### Basic

```heex
<.date_time_picker name="scheduled_at" />
```

#### Label and help text

`description` renders above the field; `help_text` renders below it.

```heex
<.date_time_picker
  name="appointment_at"
  label="Appointment time"
  sublabel="Required"
  description="We will send a confirmation email immediately after booking."
  help_text="All times are in UTC."
/>
```

#### Pre-selected value

Pass a `NaiveDateTime` or `DateTime`. Strings in ISO 8601 are accepted too.

```heex
<.date_time_picker name="kickoff_at" value={DateTime.utc_now()} />
```

#### Sizes

```heex
<.date_time_picker name="scheduled_at" size="xs" />
<.date_time_picker name="scheduled_at" size="sm" />
<.date_time_picker name="scheduled_at" size="md" />
<.date_time_picker name="scheduled_at" size="lg" />
<.date_time_picker name="scheduled_at" size="xl" />
```

#### Disabled

```heex
<.date_time_picker name="locked" value={DateTime.utc_now()} disabled />
```

#### Required selection

Set `allow_deselect={false}` to keep the value sticky once a date and time are picked.

```heex
<.date_time_picker
  name="contract_at"
  label="Sign-off time"
  value={DateTime.utc_now()}
  allow_deselect={false}
/>
```

#### Clearable

Set `clearable` to render a reset button inside the field. It only appears once a value is present, and clearing resets both the date and the time, dispatching a `change` event so `phx-change` bindings are notified.

```heex
<.date_time_picker name="reminder_at" label="Remind me at" value={DateTime.utc_now()} clearable />
```

#### Error state

```heex
<.date_time_picker
  name="deadline_at"
  label="Deadline"
  errors={["Please pick a time in the future"]}
/>
```

#### Leading icon

Use `:inner_prefix` to place an icon inside the toggle border.

```heex
<.date_time_picker name="meeting_at" placeholder="Pick a meeting time">
  <:inner_prefix>
    <.icon name="hero-clock" class="icon" />
  </:inner_prefix>
</.date_time_picker>
```

#### 12-hour and 24-hour

`hour_cycle` controls the time interface. `h12` shows an AM/PM selector; `h23` uses a 24-hour clock.

```heex
<.date_time_picker name="meeting_at" hour_cycle="h12" />
<.date_time_picker name="meeting_at" hour_cycle="h23" />
```

#### Seconds input

Set `show_seconds` to add a seconds input to the time picker. Unless you pass a `display_format`, the field shows the seconds too.

```heex
<.date_time_picker name="started_at" label="Started at" show_seconds />
```

#### Custom display format

Pass a `strftime` pattern to control how the selected value renders in the toggle.

```heex
<.date_time_picker
  name="event_at"
  value={DateTime.utc_now()}
  display_format="%B %-d, %Y at %I:%M %p"
/>
```

#### Min and max

Constrain the selectable range. Calendar navigation buttons disable past the boundaries; the time inputs remain free.

```heex
<.date_time_picker
  name="window_at"
  min={Date.utc_today()}
  max={Date.add(Date.utc_today(), 14)}
/>
```

#### Weekdays only

Use the `:weekends` shortcut to disable Saturdays and Sundays. Other shortcuts and tuple patterns work the same as on `date_picker`.

```heex
<.date_time_picker
  name="business_meeting_at"
  disabled_dates={[:weekends]}
/>
```

#### Select navigation

Month and year dropdowns jump across long horizons in one click.

```heex
<.date_time_picker
  name="historical_at"
  navigation="select"
  min={~D[2000-01-01]}
  max={Date.utc_today()}
/>
```

#### Preset shortcuts

Render a sidebar of one-click jumps next to the calendar. The active preset highlights when it matches the current selection.

```heex
<.date_time_picker
  name="reminder_at"
  presets={[
    {"Today", Date.utc_today()},
    {"Tomorrow", Date.add(Date.utc_today(), 1)},
    {"In a week", Date.add(Date.utc_today(), 7)},
    {"In a month", Date.shift(Date.utc_today(), month: 1)}
  ]}
/>
```

#### Confirm mode

Set `close="confirm"` to show Cancel and Apply buttons. The value commits only on Apply, so date and time can be tweaked together before saving.

```heex
<.date_time_picker name="confirmed_at" close="confirm" />
```

#### German locale

`locale` drives weekday and month names plus defaults for week start and hour cycle. German pulls in `h23` and a Monday week start automatically.

```heex
<.date_time_picker
  name="termin_at"
  label="Termin"
  placeholder="Termin auswaehlen"
  locale="de"
/>
```

#### Form integration

```
Changes: %{}
```

```heex
<.form :let={f} for={@form} phx-change="validate">
  <.date_time_picker field={f[:datetime]} />
</.form>
```

```elixir
def handle_event("validate", %{"data" => _params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end
```

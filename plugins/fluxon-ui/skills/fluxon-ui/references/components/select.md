# Fluxon.Components.Select

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.select>`.

**Contents**

- API
- Examples: select

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Select.html

Provides `<.select>` component for single and multiple option selection with search, keyboard navigation, and form integration.

This module renders either a custom accessible select interface or a native HTML `<select>` element. The custom mode uses a hidden `<select>` element for form submissions while presenting a rich UI with floating listbox, typeahead, client/server search, clearable selections, grouped options, and full keyboard navigation. Multiple selection uses the HTML `select multiple` attribute, ensuring all form integrations (changesets, validations, etc.) work as expected.

###### Select vs Autocomplete

Both components enable choosing from a list, but serve different interaction patterns:

| Feature | Select | Autocomplete |
| --- | --- | --- |
| Primary Interaction | Click to browse | Type to search |
| Data Size | Small to medium lists | Any size dataset |
| Filtering | Client or server-side | Client or server-side |
| Multiple Selection | Supported | Not supported |
| Clearing Selection | Supported | Not supported |

#### Basic Usage

Render a select with a list of options:

```heex
<.select name="country" options={[{"United States", "US"}, {"Canada", "CA"}]} />
```

Options can be provided in multiple formats compatible with [`Phoenix.HTML.Form.options_for_select/2`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.Form.html#options_for_select/2):

- Strings: `["Option 1", "Option 2"]`
- Tuples: `[{"Label", "value"}, ...]`
- Keyword pairs: `[Admin: "admin", User: "user"]`
- Keyword lists: `[[key: "Admin", value: "admin"], ...]`
- Atoms or integers: `[:admin, :user]` or `[1, 2, 3]`
- Grouped options: `[{"Group", [{"Label", "value"}, ...]}, ...]`
- Nested groups: `[{"Region", [{"Country", [{"City", "id"}, ...]}, ...]}, ...]`

With labels, descriptions, and a placeholder:

```heex
<.select
  name="payment_method"
  label="Payment Method"
  sublabel="Required"
  description="Choose your preferred payment method"
  help_text="We securely process all payment information"
  placeholder="Select payment method"
  options={[
    {"Credit Card", "credit_card"},
    {"PayPal", "paypal"},
    {"Bank Transfer", "bank_transfer"}
  ]}
/>
```

#### Size Variants

Scale the select for different contexts:

```heex
<.select size="xs" name="size_xs" options={@options} />
<.select size="sm" name="size_sm" options={@options} />
<.select size="md" name="size_md" options={@options} />
<.select size="lg" name="size_lg" options={@options} />
<.select size="xl" name="size_xl" options={@options} />
```

| Size | Height | Text | Use Case |
| --- | --- | --- | --- |
| `xs` | 28px | xs | Compact UI elements |
| `sm` | 32px | sm | Secondary selections |
| `md` | 36px | sm | Default size |
| `lg` | 40px | base | Primary selections |
| `xl` | 44px | lg | Hero sections, prominent forms |

#### Options

##### Grouped Options

Group related options under labels. Groups support arbitrary nesting depth, with each level receiving a CSS `--depth` variable for visual indentation (the indentation stops growing past three levels):

```heex
<.select
  name="city"
  options={[
    {"North America", [
      {"United States", [{"New York", "ny"}, {"Los Angeles", "la"}]},
      {"Canada", [{"Toronto", "to"}, {"Vancouver", "va"}]}
    ]},
    {"Europe", [
      {"France", [{"Paris", "pa"}, {"Lyon", "ly"}]}
    ]}
  ]}
/>
```

##### Custom Option Rendering

Use the `:option` slot for rich content. Each option receives a `{label, value}` tuple:

```heex
<.select name="role" options={[{"Admin", "admin"}, {"Editor", "editor"}]}>
  <:option :let={{label, value}}>
    <div class={[
      "flex items-center justify-between rounded-lg py-2 px-3",
      "in-data-highlighted:bg-zinc-100",
      "in-data-selected:font-medium"
    ]}>
      <div>
        <div class="font-medium text-sm">{label}</div>
        <div class="text-zinc-500 text-xs">Role description here</div>
      </div>
    </div>
  </:option>
</.select>
```

Options expose two data attributes for styling:

- `[data-highlighted]`: set when the option is highlighted via keyboard or mouse hover
- `[data-selected]`: set when the option is currently selected

###### Toggle Label with Custom Options

The toggle button always displays the option's plain text label, regardless of how the option is rendered in the dropdown. Use the `:toggle_label` slot to customize how selected values appear in the toggle.

##### Native Select

Render a native HTML `<select>` element for simpler needs or mobile interfaces:

```heex
<.select name="country" native options={[{"United States", "US"}, {"Canada", "CA"}]} />
```

Native mode does not support search, multiple selection, custom rendering, or clearable.

#### Searchable

Enable client-side filtering with `searchable`:

```heex
<.select
  name="country"
  searchable
  search_input_placeholder="Search countries..."
  no_results_text="No countries found for %{query}."
  options={@countries}
/>
```

Client-side search features:

- Case-insensitive matching against option labels
- Search input auto-focuses when the dropdown opens
- Keyboard navigation works within filtered results
- Search state persists when closing and reopening

##### Server-Side Search

For large datasets, provide `on_search` with a LiveView event name:

```heex
<.select
  field={f[:user_id]}
  searchable
  search_threshold={2}
  debounce={500}
  on_search="search_users"
  search_input_placeholder="Search users..."
  no_results_text="No users found for '%{query}'"
  options={@filtered_users}
/>
```

The event receives `%{"query" => query, "id" => id}`, where `id` is the id of the select's hidden `<select>` (`"<select id>-select"`). It goes to whatever renders the select, so a select inside a LiveComponent searches through that component. A loading indicator is shown while waiting for the response. To show an error message instead of results, reply with `{:reply, %{error: reason}, socket}`.

###### Keep Selected Options in Search Results

When using server-side search, the toggle label is derived from the current `options` list. If a selected option is filtered out of the results, its label disappears from the toggle. Always include currently selected options in your search results to prevent this.

Search configuration attributes:

- `search_threshold`: minimum characters before filtering (default: `0`)
- `debounce`: milliseconds to wait after typing before searching (default: `300`)
- `on_search`: LiveView event name for server-side search

#### Multiple Selection

Enable with the `multiple` attribute. The dropdown stays open after each selection:

```heex
<.select
  name="countries"
  multiple
  placeholder="Select countries"
  options={[{"United States", "US"}, {"Canada", "CA"}, {"Mexico", "MX"}]}
/>
```

Limit the number of selections with `max`:

```heex
<.select name="tags" multiple max={3} options={@tags} />
```

###### Empty Values in Multiple Select

A hidden input with an empty value is included so the field is always present in form submissions. When no options are selected, the form data contains `[""]`. Filter out empty strings when processing:

```elixir
selected = Enum.reject(params["tags"] || [], &(&1 == ""))
```

#### Clearable

Add a clear button and allow deselecting the current value:

```heex
<.select name="country" clearable options={@countries} />
```

When `clearable` is enabled:

- A clear (X) button appears in the toggle when a value is selected
- Clicking a selected option in single mode deselects it
- Pressing `Backspace` on the toggle clears the selection
- In multiple mode, the clear button removes all selections

#### Affixes

##### Inner Affixes

Add content inside the toggle border. Icons are automatically sized to match the select's `size`:

```heex
<.select name="category" options={@categories} placeholder="Select category">
  <:inner_prefix>
    <.icon name="hero-folder" class="icon" />
  </:inner_prefix>
</.select>
```

###### Inner Suffix Replaces Chevron

Providing an `inner_suffix` slot replaces the default chevron icon.

##### Outer Affixes

Place content outside the toggle border for buttons, labels, or interactive elements:

```heex
<.select name="filtered" options={@options} placeholder="Select option">
  <:outer_prefix class="px-3 text-foreground-soft">Filter:</:outer_prefix>
  <:outer_suffix>
    <.button size="md">Apply</.button>
  </:outer_suffix>
</.select>
```

###### Size Matching with Affixes

Match the `size` of buttons or components in affix slots with the select's `size`:

```heex
<.select name="example" size="lg" options={@options}>
  <:outer_suffix>
    <.button size="lg">Action</.button>
  </:outer_suffix>
</.select>
```

#### Header and Footer

Add custom content at the top or bottom of the dropdown:

```heex
<.select field={f[:product]} options={@products}>
  <:header class="p-2 border-b">
    <div class="flex gap-2">
      <.button size="xs" class="rounded-full" phx-click="filter" phx-value-type="all">All</.button>
      <.button size="xs" class="rounded-full" phx-click="filter" phx-value-type="active">Active</.button>
    </div>
  </:header>
  <:footer class="p-2 border-t">
    <.button type="button" size="sm" class="w-full" as="link" navigate={~p"/products/new"}>
      <.icon name="u-plus" class="size-4" /> Create new
    </.button>
  </:footer>
</.select>
```

#### Custom Toggle

The `:toggle` slot replaces the **entire** trigger element. The default toggle ships with built-in styling, a chevron indicator, affix support, and a clear button. None of that is included when you use this slot. You are fully responsible for the toggle's appearance, layout, and any interactive affordances (placeholder text, selected value display, open/close indicator, etc.).

The slot receives a `{label, value}` tuple for each selected option. When nothing is selected it renders once with `{nil, nil}`, so that is where your placeholder goes. The `placeholder` attribute is not used by a custom toggle.

```heex
<.select name="user" options={@users}>
  <:toggle :let={{label, value}}>
    <div class="flex items-center gap-2 p-2 border rounded-lg cursor-pointer hover:border-primary">
      <img :if={value} src={user_avatar(value)} class="size-6 rounded-full" />
      <span class="text-sm">{label || "Select user..."}</span>
      <.icon name="hero-chevron-down" class="ml-auto size-4 text-muted" />
    </div>
  </:toggle>
</.select>
```

###### No Default Styling

The custom toggle is a blank canvas. You must provide all styling yourself: borders, padding, hover states, focus rings, placeholder text, icons, and layout. The component only handles open/close behavior and keyboard bindings.

#### Custom Toggle Label

The `:toggle_label` slot is a lighter customization point that changes **only** how the selected value is displayed inside the toggle, while preserving all default toggle chrome (border, padding, chevron, clear button, affixes). This is ideal when you want a custom value display (e.g., badges, avatars, colored dots) without rebuilding the entire toggle.

The slot receives a `{label, value}` tuple for each selected option. In multiple mode, the slot is rendered once per selected item:

```heex
<.select name="status" options={@statuses}>
  <:toggle_label :let={{label, value}}>
    <span class="flex items-center gap-1.5">
      <span class={"size-2 rounded-full " <> status_color(value)} />
      {label}
    </span>
  </:toggle_label>
</.select>
```

Works well with `multiple` for tag-style rendering:

```heex
<.select name="tags" multiple options={@tags} clearable>
  <:toggle_label :let={{label, _value}}>
    <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs bg-blue-100 text-blue-800">
      {label}
    </span>
  </:toggle_label>
</.select>
```

#### Form Integration

Use the `field` attribute to bind to a Phoenix form field for automatic value tracking, error handling, and form submission:

```heex
<.form :let={f} for={@form} phx-change="validate" phx-submit="save">
  <.select field={f[:country]} label="Country" options={@countries} />
  <.select field={f[:languages]} label="Languages" multiple clearable options={@languages} />
</.form>
```

For standalone usage without a form, use the `name` and `value` attributes directly:

```heex
<.select
  name="sort_by"
  value="newest"
  options={[{"Newest First", "newest"}, {"Oldest First", "oldest"}]}
/>
```

#### Selection and Focus

The toggle opens on `Enter`, `Space` or `Arrow Down`/`Arrow Up`. The arrow keys also highlight the first, last, or currently selected option. While open, `Arrow Down`/ `Arrow Up` move the highlight through the visible options without wrapping, `Home` and `End` jump to the first and last, and typing any character does a typeahead highlight by label prefix. `Space` (or `Enter`) selects the highlighted option; in multiple selection mode it toggles the option and leaves the dropdown open. `Escape` closes the dropdown and returns focus to the toggle, and `Backspace` clears the selection when `clearable` is enabled.

When `searchable` is enabled, the search input takes focus on open and drives the same highlight movement, selection, and dismissal keys against the filtered results.

#### LiveView Integration

The component syncs with LiveView DOM patches automatically. When the server updates the `options` list, the component preserves selection state, search state, open/closed state, and keyboard focus. This enables patterns like cascading selects where one select's value determines another's options.

#### Common Patterns

##### Cascading Selects

```heex
<.form :let={f} for={@location} phx-change="update">
  <.select field={f[:country]} options={@countries} label="Country" placeholder="Select a country..." clearable />
  <.select field={f[:state]} options={@states} label="State" placeholder="Select a state..." disabled={@states == []} clearable />
  <.select field={f[:city]} options={@cities} label="City" placeholder="Select a city..." disabled={@cities == []} />
</.form>
```

##### Searchable Multi-Select with Tags

```heex
<.select field={f[:tags]} multiple searchable clearable options={@tags} placeholder="Add tags...">
  <:toggle_label :let={{label, _value}}>
    <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs bg-blue-100 text-blue-800">
      {label}
    </span>
  </:toggle_label>
</.select>
```

##### Rich Option with Custom Rendering

```heex
<.select field={f[:user]} options={@users} searchable placeholder="Select user">
  <:option :let={{label, value}}>
    <div class="flex items-center gap-3 p-2">
      <img src={"https://i.pravatar.cc/150?u=#{value}"} class="size-8 rounded-full" />
      <div>
        <div class="font-medium">{label}</div>
        <div class="text-sm text-zinc-500">{user_email(value)}</div>
      </div>
    </div>
  </:option>
</.select>
```

##### Server-Side Search

```heex
<.select
  field={f[:product_id]}
  searchable
  search_threshold={3}
  debounce={400}
  on_search="search_products"
  search_input_placeholder="Type at least 3 characters..."
  no_results_text="No products found matching '%{query}'"
  options={@products}
/>
```

#### Animation

The list fades in and out. Change the speed with a `duration-*` class, turn the animation off with `duration-0`, and change the effect with `data-closed:` classes, which set how it looks while closed:

```heex
<.select name="team" options={@teams} class="duration-0" />
<.select name="team" options={@teams} class="origin-top data-closed:scale-95" />
```

The last one also grows as it opens. See the [Animation guide](animation.html) for easing and more effects.

#### Constraining the Field Width

By default, the field fills the width of its container. To narrow only the field while keeping the label, description, and help text at their natural width, apply a width utility to any ancestor that targets `[data-part=field-root]`:

```heex
<div class="**:data-[part=field-root]:max-w-xs">
  <.select label="Country" description="..." options={...} />
</div>
```

This pattern works uniformly across all Fluxon input-shaped form components.


#### Component reference

##### `<.select>`

Renders a select component.

By default, renders a custom accessible select with floating listbox, keyboard navigation, and form integration. Set `native` to render a standard HTML `<select>` element instead.

See the module documentation for usage examples, slot descriptions, and feature details.

#### Examples

Basic select with placeholder:

```heex
<.select
  name="country"
  placeholder="Select a country"
  options={[{"United States", "US"}, {"Canada", "CA"}, {"Mexico", "MX"}]}
/>
```

Form-bound searchable multi-select:

```heex
<.select
  field={f[:languages]}
  label="Languages"
  multiple
  searchable
  clearable
  options={@languages}
/>
```

#### Attributes

- `id` (`:any`) - The unique identifier for the select component. When not provided, a random ID will be generated. Defaults to `nil`.
- `name` (`:any`) - The form name for the select. Required when not using the `field` attribute. For multiple selections, this will be automatically suffixed with `[]`.
- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - The form field to bind to. When provided, the component automatically handles value tracking, errors, and form submission.
- `native` (`:boolean`) - When true, renders a native HTML select element instead of the custom select. This is useful for simple use cases or when native mobile behavior is preferred. Note that features like search and multiple selection are not available in native mode.
  Defaults to `false`.
- `class` (`:any`) - Additional CSS classes to apply to the select component. For the custom select, this affects the listbox container. For native selects, it applies to the select element.
  The listbox height is capped at `max-h-72` by default and shrinks further on short viewports. Pass another `max-h-*` to change the cap, or `max-h-none` to let the panel use all the space on whichever side it opens, bounded only by the viewport.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `label` (`:string`) - The primary label for the select. Rendered above the field and associated with the toggle through a `<label>` element so clicking it focuses the select.
  Defaults to `nil`.
- `sublabel` (`:string`) - Additional context displayed to the side of the main label. Useful for providing extra information without cluttering the main label.
  Defaults to `nil`.
- `help_text` (`:string`) - Help text to display below the select. This can provide additional context or instructions for using the select.
  Defaults to `nil`.
- `description` (`:string`) - A longer description to provide more context about the select. This appears below the label but above the select element.
  Defaults to `nil`.
- `placeholder` (`:string`) - Text to display when no option is selected. This text appears in the select toggle and helps guide users to make a selection. A custom `:toggle` slot renders its own empty state instead.
  Defaults to `nil`.
- `searchable` (`:boolean`) - When true, adds a search input to filter options. The search is case and diacritics insensitive. Only available for custom selects.
  Defaults to `false`.
- `disabled` (`:boolean`) - When true, disables the select component. Disabled selects cannot be interacted with and appear visually muted.
  Defaults to `false`.
- `size` (`:string`) - Controls the size of the select component:
    - `"xs"`: Extra small size, suitable for compact UIs
    - `"sm"`: Small size, suitable for compact UIs
    - `"md"`: Default size, suitable for most use cases
    - `"lg"`: Large size, suitable for prominent selections
    - `"xl"`: Extra large size, suitable for hero sections
  Defaults to `"md"`. Must be one of `"xs"`, `"sm"`, `"md"`, `"lg"`, or `"xl"`.
- `search_input_placeholder` (`:string`) - Placeholder text for the search input when `searchable={true}`. Defaults to `"Search..."`.
- `no_results_text` (`:string`) - Text to display when no options match the search query. Use `%{query}` as a placeholder for the actual search term.
  Defaults to `"No results found for %{query}."`.
- `search_no_results_text` (`:string`) - Deprecated alias for `no_results_text`. Setting this attribute logs a warning at render time. Switch to `no_results_text` instead.
  Defaults to `nil`.
- `search_threshold` (`:integer`) - The minimum number of characters required before filtering options or performing server searches. This helps prevent unnecessary operations for very short queries.
  Defaults to `0`.
- `debounce` (`:integer`) - The debounce time in milliseconds for server-side searches. This delays the `on_search` event to avoid excessive API calls while the user is typing.
  Defaults to `300`.
- `on_search` (`:string`) - Name of the LiveView event to be triggered when searching. If provided, filtering will be handled server-side. The event receives `%{"query" => query}` as parameters.
  Defaults to `nil`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the listbox finishes opening (after the enter animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the listbox finishes closing (after the leave animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `multiple` (`:boolean`) - When true, allows selecting multiple options. This changes the behavior to use checkboxes in the select and submits an array of values. Not available when `native={true}`.
  Defaults to `false`.
- `value` (`:any`) - The current selected value(s). For multiple selections, this should be a list. When using forms, this is automatically handled by the `field` attribute.
- `errors` (`:list`) - List of error messages to display below the select. These are automatically handled when using the `field` attribute with form validation.
  Defaults to `[]`.
- `options` (`:list`) (required) - A list of options for the select. Can be provided in multiple formats:
    - List of strings: `["Option 1", "Option 2"]`
    - List of tuples: `[{"Label 1", "value1"}, {"Label 2", "value2"}]`
    - List of keyword pairs: `[key: "value"]`
    - Keyword list with disabled: `[[key: "Label", value: "val", disabled: true]]`
    - Grouped options: `[{"Group 1", ["Option 1", "Option 2"]}, {"Group 2", [{"Label 1", "value1"}]}]`
    - Range: `1..12` or `1..12//-1`
  Disabled options are visually muted, cannot be selected, and are skipped during keyboard navigation.
- `max` (`:integer`) - Maximum number of options that can be selected when `multiple={true}`. When reached, other options become unselectable.
  Defaults to `nil`.
- `clearable` (`:boolean`) - When true, this option displays a clear button to remove the current selection(s). It also allows users to clear the selection by clicking on the selected option in non-multiple selects. Defaults to `false`.
- `include_hidden` (`:boolean`) - When true, includes a hidden input for the select. This ensures the field is always present in form submissions, even when no option is selected.
  Defaults to `true`.
- Global attributes are accepted. Additional attributes to pass to the select element. Supports all globals plus: `["form"]`.

#### Slots

- `option` - Optional slot for custom option rendering. When provided, each option can be fully customized with rich content.Accepts attributes:
    - `class` (`:any`)
- `toggle` - Optional slot for custom toggle rendering. This allows complete customization of the select's trigger button. When provided, this slot takes precedence over `:toggle_label` and default rendering.The slot renders once per option and only the selected ones are shown, so the toggle switches instantly in the browser and stays current when the options change. It also renders once with `{nil, nil}`, shown only while nothing is selected, for the empty state. Keep DOM ids and hooks out of it.Accepts attributes:
    - `class` (`:any`) - Additional CSS classes to apply to the toggle wrapper.
- `toggle_label` - Optional slot for customizing how selected options are displayed in the toggle's label area. Preserves all default toggle styling (affixes, clear button, chevron). Receives `{label, value}` tuple for each selected option.This provides an intermediate customization level between plain text (default) and full toggle customization (`:toggle` slot). Ignored when `native={true}`.The slot renders once per option and only the selected ones are shown, so the label switches instantly in the browser and stays current when the options change. Keep DOM ids and hooks out of it.Accepts attributes:
    - `class` (`:any`) - Additional CSS classes for the toggle label container.
- `header` - Optional slot for custom header rendering. When provided, this content is shown in the top of the listbox.Accepts attributes:
    - `class` (`:any`) - Additional CSS classes to apply to the header.
- `footer` - Optional slot for custom footer rendering. When provided, this content is shown in the bottom of the listbox.Accepts attributes:
    - `class` (`:any`) - Additional CSS classes to apply to the footer.
- `inner_prefix` - Content placed *inside* the select field's border, before the selected value display. Ideal for icons or short textual prefixes. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner prefix container.
- `outer_prefix` - Content placed *outside* and before the select field. Useful for buttons, dropdowns, or other interactive elements associated with the select's start. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer prefix container.
- `inner_suffix` - Content placed *inside* the select field's border, after the selected value display. Suitable for icons, clear buttons, or loading indicators. Takes precedence over the default chevron icon. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the inner suffix container.
- `outer_suffix` - Content placed *outside* and after the select field. Useful for action buttons or other controls related to the select's end. Can be used multiple times.Accepts attributes:
    - `class` (`:any`) - CSS classes for styling the outer suffix container.

## Examples: select

Source: https://fluxonui.com/components/select

Dropdown for choosing one or many values, with optional search, grouped options, multi-select with caps, and a native variant.

#### Basic

```heex
<div class="w-[300px]">
  <.select
    name="basic_country"
    placeholder="Select a country"
    options={[
      {"United States", "US"},
      {"Canada", "CA"},
      {"United Kingdom", "UK"},
      {"Germany", "DE"},
      {"France", "FR"},
      {"Japan", "JP"}
    ]}
  />
</div>
```

#### Label, description, and help text

Combine `label`, `sublabel`, `description`, and `help_text` to render the full form-field chrome around the toggle.

```heex
<.select
  name="country"
  label="Country of residence"
  sublabel="Required"
  description="Sets default tax and shipping rates."
  help_text="You can update this later from your profile."
  placeholder="Select a country..."
  options={@countries}
/>
```

#### Sizes

```heex
<.select size="xs" name="genre_xs" label="Genre (xs)" options={@genres} />
<.select size="sm" name="genre_sm" label="Genre (sm)" options={@genres} />
<.select size="md" name="genre_md" label="Genre (md)" options={@genres} />
<.select size="lg" name="genre_lg" label="Genre (lg)" options={@genres} />
<.select size="xl" name="genre_xl" label="Genre (xl)" options={@genres} />
```

#### Pre-selected value

Pass `value` to set the initial selection. The toggle renders the matching option's label on first paint.

```heex
<.select
  name="rating"
  label="Movie rating"
  value="pg13"
  options={[
    {"G - General Audiences", "g"},
    {"PG - Parental Guidance", "pg"},
    {"PG-13 - Parents Strongly Cautioned", "pg13"},
    {"R - Restricted", "r"},
    {"NC-17 - Adults Only", "nc17"}
  ]}
/>
```

#### Disabled options

Mark individual options with `disabled: true`. They are visually muted, ignored by clicks, and skipped during keyboard navigation and typeahead.

```heex
<div class="w-[300px]">
  <.select
    name="framework"
    label="Frontend framework"
    placeholder="Select a framework..."
    options={[
      [key: "React", value: "react"],
      [key: "Vue", value: "vue"],
      [key: "Angular", value: "angular", disabled: true],
      [key: "Svelte", value: "svelte"],
      [key: "Ember", value: "ember", disabled: true],
      [key: "Solid", value: "solid"]
    ]}
  />
</div>
```

#### Option formats

Options accept any shape `Phoenix.HTML.Form.options_for_select/2` understands: bare strings, `{label, value}` tuples, atom-keyed keyword pairs, ranges, and more.

```heex
<.select name="strings" label="Bare strings" options={["Love", "Revenge", "Justice"]} />

<.select
  name="keyword_pairs"
  label="Keyword pairs"
  options={[english: "en", spanish: "es", french: "fr"]}
/>

<.select name="numeric_range" label="Numeric range" options={1..12} />
```

#### Grouped and nested options

Wrap options in `{group_label, children}` tuples. Groups can nest to any depth, and each level receives a `--depth` CSS variable for indentation.

```heex
<.select
  name="city"
  label="Office location"
  placeholder="Select a city..."
  options={[
    {"Americas",
     [
       {"United States", [{"New York", "nyc"}, {"San Francisco", "sf"}]},
       {"Canada", [{"Toronto", "toronto"}, {"Vancouver", "vancouver"}]}
     ]},
    {"Europe",
     [
       {"France", [{"Paris", "paris"}, {"Lyon", "lyon"}]},
       {"Germany", [{"Berlin", "berlin"}, {"Munich", "munich"}]}
     ]}
  ]}
/>
```

#### Native mode

Pass `native` to render a plain HTML `select`. Drops search, multi-select, custom rendering, and affix slots, but keeps labels, sizing, and form-field binding.

```heex
<.select
  native
  name="country"
  label="Country"
  placeholder="Select a country..."
  options={[{"United States", "US"}, {"Canada", "CA"}]}
/>
```

#### Searchable

Pass `searchable` to add a sticky search input on top of the listbox. Filtering is case-insensitive, the query persists across close/reopen, and arrow keys forward to the listbox.

```heex
<.select
  name="country"
  label="Country"
  searchable
  search_input_placeholder="Search countries..."
  options={@countries}
/>
```

#### Search threshold

Set `search_threshold` to require a minimum query length before filtering kicks in. Below the threshold, the full list is shown and no `on_search` event is dispatched.

```heex
<.select
  name="actor"
  label="Actor"
  searchable
  search_threshold={2}
  search_input_placeholder="Type at least 2 characters..."
  options={@actors}
/>
```

#### Listbox height

The listbox is capped at `max-h-72` and shrinks to fit the space available, only opening on the other side once that space gets too small. Pass another `max-h-*` through `class` to change the cap, or `max-h-none` to use all the space on whichever side it opens.

```heex
<.select name="timezone" options={@timezones} />
<.select name="timezone" options={@timezones} class="max-h-96" />
<.select name="timezone" options={@timezones} class="max-h-none" />
```

#### Server-driven search

Pass `on_search` to delegate filtering to a LiveView handler. The component debounces input, shows a loading indicator, and patches the list in place while preserving open and highlight state.

```heex
<.select
  field={f[:movie]}
  label="Movies"
  options={Enum.map(@movies, &{&1.title, &1.id})}
  on_search="search_movies"
  searchable
  placeholder="Search movies..."
/>
```

```elixir
def handle_event("search_movies", %{"query" => _query}, socket) do
  # Run the search and reassign :movies
  {:noreply, socket}
end
```

#### Cascading selects

Drive each select's options from the previous one's value. A single `phx-change` fires for the whole form; the LiveView swaps the dependent options based on the new value and the listbox patches in place while preserving open state. Disable each dependent field until its parent has a value, and reset its selection if the parent changes to a value where the previous choice no longer applies.

```heex
<.form :let={f} for={@form} phx-change="change">
  <.select
    field={f[:country]}
    label="Country"
    options={@countries}
    placeholder="Select a country..."
    clearable
  />

  <.select
    field={f[:state]}
    label="State"
    options={@states}
    placeholder="Pick a country first"
    disabled={@states == []}
    clearable
  />

  <.select
    field={f[:city]}
    label="City"
    options={@cities}
    placeholder="Pick a state first"
    disabled={@cities == []}
    clearable
  />
</.form>
```

```elixir
def handle_event("change", _params, socket) do
  # Recompute :states and :cities from the new country/state, and
  # clear any selection no longer covered by the parent value
  {:noreply, socket}
end
```

#### Multiple selection

Pass `multiple` to accept several values. The dropdown stays open after each click for picking a few in a row, and form params arrive as a list.

```heex
<.select
  name="genres[]"
  label="Genres"
  multiple
  placeholder="Pick a few..."
  options={@genres}
/>
```

#### Capped multi-select

Combine `multiple` with `max` to cap how many values can be picked. Once the cap is reached, additional selections are ignored until something is deselected.

```heex
<.select
  name="favorites[]"
  label="Top 3 genres"
  multiple
  max={3}
  placeholder="Pick up to 3..."
  options={@genres}
/>
```

#### Clearable

Pass `clearable` to expose a clear button in the toggle. Clicking the active option also deselects it, and pressing Backspace while the toggle is focused clears the selection.

```heex
<.select
  name="country"
  label="Country"
  clearable
  value="US"
  options={@countries}
/>
```

#### Multi-select with chip toggle labels

Combine `multiple` with a `:toggle_label` slot to render each selection as a colored chip instead of a comma-separated list. The slot is invoked once per selected option and runs inside the default toggle chrome.

```heex
<.select
  name="tags[]"
  label="Issue tags"
  multiple
  searchable
  clearable
  value={["bug", "p1", "backend"]}
  placeholder="Add tags..."
  options={@tags}
>
  <:toggle_label :let={{label, value}}>
    <.badge variant="soft" color={tag_color(value)} size="xs">{label}</.badge>
  </:toggle_label>
</.select>
```

#### Inner affixes

`:inner_prefix` sits inside the toggle border, before the value area. `:inner_suffix` replaces the default chevron, so render your own indicator if it is still needed.

```heex
<.select name="service" placeholder="Pick a service..." options={@services}>
  <:inner_prefix>
    <.icon name="hero-magnifying-glass" class="icon" />
  </:inner_prefix>
</.select>

<.select name="service" placeholder="Pick a service..." options={@services}>
  <:inner_suffix>
    <.icon name="hero-tv" class="icon" />
  </:inner_suffix>
</.select>
```

#### Outer affixes (input group)

`:outer_prefix` and `:outer_suffix` sit beside the field, sharing a border to form a single input group. Match the affix child's `size` to the select's.

```heex
<.select name="filter" placeholder="All categories" options={@categories}>
  <:outer_prefix class="px-3 font-medium text-foreground bg-sunken/40">
    Filter
  </:outer_prefix>
</.select>

<.select name="lookup" placeholder="Choose option..." options={@items}>
  <:outer_suffix>
    <.button>
      <.icon name="hero-arrow-right" class="icon" /> Apply
    </.button>
  </:outer_suffix>
</.select>
```

#### Header and footer slots

`:header` and `:footer` stay pinned in the listbox while the options scroll. Drop filter chips above the list, or a 'create new' action below it.

```heex
<.select name="country" label="Country" options={@countries}>
  <:header class="p-2 flex gap-2 border-b border-base">
    <.button size="xs" class="rounded-full">Americas</.button>
    <.button size="xs" class="rounded-full">Europe</.button>
    <.button size="xs" class="rounded-full">Asia-Pacific</.button>
  </:header>
  <:footer class="p-2 border-t border-base">
    <.button type="button" size="sm" variant="ghost" class="w-full">
      <.icon name="hero-plus" class="icon" /> Request country
    </.button>
  </:footer>
</.select>
```

#### Footer action with LiveView event

`:footer` can host a LiveView-bound action like 'Create new'. The handler appends to the `options` assign and the listbox patches in place, so the dropdown stays open and context is preserved.

```heex
<.select field={f[:tag]} label="Tag" options={@tags} searchable>
  <:footer class="p-1 border-t border-base">
    <.button
      type="button"
      size="sm"
      variant="ghost"
      class="w-full"
      phx-click="add_tag"
    >
      <.icon name="hero-plus" class="icon" /> Create new tag
    </.button>
  </:footer>
</.select>
```

```elixir
def handle_event("add_tag", _params, socket) do
  # Create the new tag, then append it to :tags and pre-select it.
  # The component patches the listbox in place so the dropdown stays open.
  {:noreply, socket}
end
```

#### Create new via modal

Combine the `:footer` slot with JS helpers to drive a full create flow. The footer button chains `Fluxon.close_select/1` with `Fluxon.open_dialog/1` client-side, so the dropdown collapses as the modal animates in. On submit, the handler appends the new option, pre-selects it by setting the form value, and chains `Fluxon.close_dialog/2` with `Fluxon.open_select/2` on the socket. The listbox patches in place and reopens with the new tag already selected.

```heex
<.form :let={f} for={@form} phx-change="change">
  <.select
    id="tag-select"
    field={f[:tag]}
    label="Tag"
    options={@tags}
    placeholder="Pick a tag..."
    searchable
  >
    <:footer class="p-1 border-t border-base">
      <.button
        type="button"
        size="sm"
        variant="ghost"
        class="w-full"
        phx-click={Fluxon.close_select("tag-select") |> Fluxon.open_dialog("tag-modal")}
      >
        <.icon name="hero-plus" class="icon" /> Create new tag
      </.button>
    </:footer>
  </.select>
</.form>

<.modal
  id="tag-modal"
  class="w-[400px]"
  on_close={JS.focus(to: "#tag-select-toggle")}
>
  <h2 class="text-lg font-semibold">Create new tag</h2>

  <.form :let={f} for={@new_tag_form} as={:new_tag} phx-submit="create_tag" class="mt-4 space-y-4">
    <.input field={f[:name]} label="Tag name" placeholder="e.g. Performance" autofocus />

    <div class="flex justify-end gap-2">
      <.button type="button" variant="ghost" phx-click={Fluxon.close_dialog("tag-modal")}>
        Cancel
      </.button>
      <.button type="submit" variant="solid">Create tag</.button>
    </div>
  </.form>
</.modal>
```

```elixir
def handle_event("create_tag", %{"new_tag" => %{"name" => name}}, socket) do
  value = slugify(name)

  {:noreply,
   socket
   |> assign(
     tags: socket.assigns.tags ++ [{name, value}],
     # Pre-select the new tag by setting the form value.
     form: to_form(%{"tag" => value}),
     new_tag_form: to_form(%{"name" => ""})
   )
   # Dismiss the modal and re-open the select so the user
   # sees the newly created tag selected.
   |> Fluxon.close_dialog("tag-modal")
   |> Fluxon.open_select("tag-select")}
end
```

#### Custom option rendering

Pass an `:option` slot to fully control each row. The `{label, value}` tuple is yielded to the slot, and the wrapping element exposes `data-highlighted` and `data-selected` for styling.

```heex
<.select
  field={f[:role]}
  placeholder="Role"
  options={Enum.map(@roles, fn role -> {role.value, role.name} end)}
>
  <:option :let={{value, label}}>
    <div class="cursor-default px-3 py-2 rounded-lg in-data-highlighted:bg-blue-500 [[data-highlighted]_&]:flx-focus:bg-blue-500">
      <div class="font-medium text-sm/6 in-data-highlighted:text-white"><%= label %></div>
      <div class="text-zinc-500 text-xs in-data-highlighted:text-zinc-100">
        <%= Enum.find(@roles, fn r -> r.value == value end).description %>
      </div>
    </div>
  </:option>
</.select>

<.select
  field={f[:country]}
  options={Enum.map(@countries, fn country -> {country.iso, country.name} end)}
>
  <:option :let={{value, label}}>
    <div class="cursor-default flex items-center gap-2 in-data-highlighted:bg-zinc-100 px-2 py-1 rounded-sm flx-selected:bg-blue-500 [[data-highlighted]_&]:flx-selected:bg-blue-500">
      <span class="w-7 rounded-xs border border-zinc-200 text-center font-mono text-[10px]/4 text-zinc-500">
        <%= value %>
      </span>
      <span class="flx-selected:text-white"><%= label %></span>
    </div>
  </:option>
</.select>
```

#### User picker (option and toggle label together)

Pair `:option` and `:toggle_label` to render rich rows in the dropdown and a compact chip in the toggle. The `:option` slot drives the listbox; `:toggle_label` drives the selected-value display while keeping the default chrome (border, focus ring, chevron, clear button).

```heex
<.select
  field={f[:assignee]}
  label="Assignee"
  options={Enum.map(@users, &{&1.name, &1.value})}
  placeholder="Assign teammate..."
  searchable
  clearable
>
  <:toggle_label :let={{label, value}}>
    <% user = Enum.find(@users, &(&1.value == value)) %>
    <span class="flex items-center gap-2 min-w-0">
      <span class={["size-5 shrink-0 rounded-full text-[10px] text-white flex items-center justify-center", user.color]}>
        {user.initials}
      </span>
      <span class="truncate">{label}</span>
    </span>
  </:toggle_label>

  <:option :let={{label, value}}>
    <% user = Enum.find(@users, &(&1.value == value)) %>
    <div class="flex items-center gap-3 px-2 py-2 rounded-base in-data-highlighted:highlight in-data-selected:font-medium">
      <span class={["size-9 shrink-0 rounded-full text-xs font-semibold text-white flex items-center justify-center", user.color]}>
        {user.initials}
      </span>
      <div class="min-w-0 flex-1">
        <div class="text-sm truncate">{label}</div>
        <div class="text-xs text-foreground-softer truncate font-normal">{user.role}</div>
      </div>
      <.icon name="hero-check" class="hidden in-data-selected:block size-4" />
    </div>
  </:option>
</.select>
```

#### Custom toggle label

Use `:toggle_label` to customize how the selected value is rendered while keeping the default chrome (border, focus ring, chevron, clear button, affixes).

```heex
<.select name="status" label="Issue status" value="in_review" options={@statuses}>
  <:toggle_label :let={{label, value}}>
    <span class="flex items-center gap-2">
      <span class={[
        "size-2 rounded-full",
        value == "open" && "bg-blue-500",
        value == "in_review" && "bg-amber-500",
        value == "approved" && "bg-emerald-500",
        value == "closed" && "bg-zinc-400"
      ]} />
      {label}
    </span>
  </:toggle_label>
</.select>
```

#### Custom toggle (full replacement)

Use `:toggle` to replace the entire trigger element. The component still wires up open/close, keyboard, and ARIA, but the visual design (border, padding, hover, focus, indicator) is yours. The slot renders once per selected option, and once with `{nil, nil}` while nothing is selected, so that is where your placeholder goes. The `placeholder` attribute is not used here.

```heex
<.select name="assignee" options={@users}>
  <:toggle :let={{label, _value}}>
    <div class="flex items-center gap-2 px-3 py-2 border border-base rounded-base bg-input cursor-default hover:border-foreground-softer">
      <.icon name="hero-user-circle" class="size-5 text-foreground-softer" />
      <span data-empty={!label} class="text-sm flex-1 truncate data-empty:text-foreground-softest">
        {label || "Unassigned"}
      </span>
      <.icon name="hero-chevron-up-down" class="size-4 text-foreground-softest" />
    </div>
  </:toggle>
</.select>
```

#### Form integration

Bind to a Phoenix form field with `field={f[:...]}`. Name, value, id, and validation errors are derived from the form, and a hidden native select keeps standard form submissions and validations working.

```heex
<.form :let={f} for={@form} phx-change="validate" phx-submit="save">
  <.select
    field={f[:genre]}
    label="Movie Genre"
    options={@genres}
    placeholder="Select genre..."
    clearable
    searchable
  />

  <.select
    field={f[:rating]}
    label="Movie Rating"
    options={@ratings}
    placeholder="Choose rating..."
    clearable
  />

  <.button type="submit">Save Movie</.button>
</.form>
```

```elixir
def handle_event("validate", %{"movie_form" => _params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end

def handle_event("save", %{"movie_form" => _params}, socket) do
  # Persist the movie
  {:noreply, socket}
end
```

#### Validation errors

Pass `errors` as a list of strings to render messages and apply invalid styling. Bound forms populate this automatically once the input has been touched.

```heex
<.select
  name="rating"
  label="Movie rating"
  errors={["This field is required"]}
  options={@ratings}
/>

<.select
  name="advisory"
  label="Content advisory"
  errors={["This field is required", "Pick at least one advisory"]}
  options={@advisories}
/>
```

#### Disabled

```heex
<.select
  name="country"
  label="Country"
  disabled
  value="US"
  options={[{"United States", "US"}, {"Canada", "CA"}]}
/>
```

# Fluxon.Components.Input

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.input>`, `<.input_group>`.

**Contents**

- API
- Examples: input

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Input.html

Provides `<.input>` and `<.input_group>` components for text-based form fields.

The `<.input>` component renders a labeled `<input>` element together with optional description, helper text, and error messages. It composes with prefix and suffix slots, both inside and outside the field, so icons, static text, dropdowns, and action buttons can be attached without breaking border alignment. The component binds directly to [`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html) structs for changeset-driven forms or accepts a plain `name`/`value` for standalone use.

The `<.input_group>` component visually joins multiple inputs or related controls (selects, buttons) into a single connected control with shared borders and rounding.

###### Input vs Textarea vs Autocomplete vs Select

Fluxon offers several form controls for text-shaped values. Pick the one that matches the kind of value the user enters:

| Component | Value Kind | Use Case |
| --- | --- | --- |
| `<.input>` | A single line of free-form text or number | Names, emails, passwords, search, dates |
| `<.textarea>` | Multi-line free-form text | Comments, descriptions, message bodies |
| `<.autocomplete>` | One value chosen from a typed search | Picking from a long list while filtering |
| `<.select>` | One value chosen from a fixed list | Status, category, country picker |

#### Usage

Render an input by providing a `name`. A `label` is recommended so the field has a visible association for the user:

```heex
<.input name="username" label="Username" placeholder="Enter username..." />
```

Most fields combine a label with a placeholder, helper text, and a specific input `type`:

```heex
<.input
  name="email"
  type="email"
  label="Email"
  description="We'll send a confirmation link here."
  help_text="We never share your email."
  placeholder="you@example.com"
/>
```

#### Sizes

The `size` attribute scales the field height, horizontal padding, and font size. The default is `"md"`:

```heex
<.input name="input_xs" size="xs" placeholder="Extra Small" />
<.input name="input_sm" size="sm" placeholder="Small" />
<.input name="input_md" size="md" placeholder="Medium (Default)" />
<.input name="input_lg" size="lg" placeholder="Large" />
<.input name="input_xl" size="xl" placeholder="Extra Large" />
```

| Size | Height | Text | Use Case |
| --- | --- | --- | --- |
| `xs` | 28px | xs | Dense layouts: filter bars, inline editors, table cells |
| `sm` | 32px | sm | Toolbars, secondary forms, compact admin UIs |
| `md` | 36px | sm | Default for most forms |
| `lg` | 40px | base | Prominent fields: hero search, sign-up forms |
| `xl` | 44px | lg | High-emphasis single-field surfaces (landing pages) |

#### Input Types

The `type` attribute maps directly to the underlying `<input>`'s HTML type. Pick the type that matches the value being collected so the browser provides the right on-screen keyboard, validation hints, and native picker UI:

```heex
<.input type="email" name="email" label="Email" />
<.input type="password" name="password" label="Password" />
<.input type="search" name="site_search" placeholder="Search site..." />
<.input type="number" name="count" label="Quantity" min="1" max="10" />
<.input type="date" name="appointment" label="Appointment Date" />
<.input type="time" name="start_at" label="Start Time" />
```

Setting `type="hidden"` renders only a bare `<input type="hidden">` with no surrounding label, affixes, or error UI. This is useful for carrying values that must round-trip with a form but should not be visible to the user.

###### Reach for Number Input for Rich Numeric Entry

`type="number"` renders a plain numeric field with the browser's native spinner. For counters, quantities, prices, or percentages that benefit from stepper buttons, press-and-hold repeat, clamping to `min`/`max`, and locale-aware display formatting, use [`Fluxon.Components.NumberInput`](Fluxon.Components.NumberInput.html) instead. It shares this component's label, affix, and form-binding surface.

#### Labels, Description, and Helper Text

The label area can carry up to three distinct strings:

- `label`: the primary label rendered above the field.
- `sublabel`: short inline text rendered next to the label, typically a state hint such as `"(required)"` or `"(optional)"`.
- `description`: longer guidance rendered between the label and the field.

Helper text rendered below the field uses the `help_text` attribute:

```heex
<.input
  name="api_key"
  label="API Key"
  sublabel="(required)"
  description="Used to authenticate requests against your account."
  help_text="Stored encrypted at rest. Rotate keys from your account settings."
/>
```

#### Form Integration

The component supports two binding modes: a [`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html) struct via `field` (changeset-driven forms) or a plain `name` (standalone inputs).

##### Bind to a form field

When `field` is set, the component derives `id`, `name`, `value`, and `errors` from the form field struct. Errors are translated and rendered automatically when the field has been touched ([`Phoenix.Component.used_input?/1`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.Component.html#used_input?/1)):

```heex
<.form :let={f} for={@form}>
  <.input field={f[:email]} type="email" label="Email" />
  <.input field={f[:password]} type="password" label="Password" />
</.form>
```

This mode handles nested input names (`user[email]`) and validation errors with no extra wiring.

##### Standalone input

When you don't have a changeset, pass `name`, optionally `value`, and any error list directly:

```heex
<.input name="q" placeholder="Search..." value={@query} />
<.input name="email" type="email" value={@email} errors={@errors} />
```

###### Picking the Binding Mode

Use `field` for changeset-backed forms (CRUD, validation, nested data). Use `name` for one-off inputs without a changeset (top-bar search boxes, ad-hoc filters, controls whose value is held in socket assigns).

#### Input States

##### Disabled

Disabled inputs cannot be focused or edited and are styled with reduced contrast. Disabling a parent `<fieldset>` cascades to descendant inputs through HTML's native `:disabled` semantics:

```heex
<.input name="locked" value="Cannot change" disabled />

<fieldset disabled>
  <.input name="email" value="user@example.com" />
  <.input name="phone" value="+1 555 123 4567" />
</fieldset>
```

##### Readonly

A readonly input still receives focus and can be selected/copied, but its value cannot be edited. Pass `readonly` through the global `rest` attribute:

```heex
<.input name="reference" value="REF-2025-0042" readonly />
```

##### Errors

When the `errors` list is non-empty (or the bound form field has errors), the field renders with the danger color and each message is shown below the input:

```heex
<.input
  name="email"
  value="invalid@"
  errors={["Must be a valid email address."]}
/>
```

When using `field`, errors are pulled from `field.errors` and translated through the configured Gettext backend.

#### Clearable

Set `clearable` to render a clear button inside the field whenever it has a value. Clicking it empties the input, fires the surrounding form's `phx-change`, and returns focus to the field. The button is not rendered while `disabled`, stays hidden while `readonly`, and is ignored for the native date, time, and color picker types.

```heex
<.input name="q" type="search" placeholder="Search products..." clearable />
<.input field={f[:title]} label="Title" clearable />
```

#### Inner Affixes

The `:inner_prefix` and `:inner_suffix` slots inject content *inside* the field border, sharing the input's focus ring. Use them for inline icons, currency symbols, password reveal toggles, and inline indicators:

```heex
<!-- Email field with leading icon -->
<.input name="email" placeholder="user@example.com">
  <:inner_prefix>
    <.icon name="hero-at-symbol" class="icon" />
  </:inner_prefix>
</.input>

<!-- Password with reveal toggle -->
<.input name="password" type="password" value="secretpassword">
  <:inner_suffix>
    <.button variant="tertiary" size="icon-sm" title="Show password">
      <.icon name="hero-eye" class="icon" />
    </.button>
  </:inner_suffix>
</.input>

<!-- Static text prefix -->
<.input name="subdomain" placeholder="yourdomain">
  <:inner_prefix class="pointer-events-none text-tertiary">https://www.</:inner_prefix>
</.input>

<!-- Inline loading indicator while a search runs -->
<.input name="q" placeholder="Searching..." disabled>
  <:inner_suffix>
    <.loading variant="ring-bg" />
  </:inner_suffix>
</.input>
```

Both inner slots accept multiple entries and an optional `class` for per-slot overrides.

#### Outer Affixes

The `:outer_prefix` and `:outer_suffix` slots attach content *outside* the field's border. The component automatically rounds the leading/trailing corners of the affix and overlaps borders for a single seamless control. Use them for action buttons, select dropdowns, or static unit labels that are conceptually paired with the input but distinct from its value:

```heex
<!-- Invite form with a trailing send button -->
<.input name="invite_email" placeholder="user@example.com">
  <:inner_prefix>
    <.icon name="hero-at-symbol" class="icon" />
  </:inner_prefix>
  <:outer_suffix>
    <.button variant="solid" color="primary">
      <.icon name="hero-paper-airplane" class="icon" /> Invite
    </.button>
  </:outer_suffix>
</.input>

<!-- Currency picker on the leading edge, action on the trailing edge -->
<.input name="amount" placeholder="100.00">
  <:inner_prefix>$</:inner_prefix>
  <:outer_prefix>
    <select class="h-full w-full rounded-l-lg border-none focus:ring-0 px-2">
      <option value="USD">USD</option>
      <option value="CAD">CAD</option>
    </select>
  </:outer_prefix>
  <:outer_suffix>
    <.button variant="soft" color="primary">Check Balance</.button>
  </:outer_suffix>
</.input>

<!-- Domain field framed by static text -->
<.input name="site" placeholder="mysite">
  <:outer_prefix class="px-2 text-tertiary">https://</:outer_prefix>
  <:outer_suffix class="px-2 text-tertiary">.example.com</:outer_suffix>
</.input>

<!-- Numeric input with a unit -->
<.input name="weight" type="number" placeholder="50">
  <:outer_suffix class="px-2 text-tertiary">kg</:outer_suffix>
</.input>
```

###### Match Button Size to Input Size

When placing a `<.button>` inside `:outer_prefix` or `:outer_suffix`, set the button's `size` to the same value as the input. Mismatched sizes leave the button shorter or taller than the field and visibly break the joint border.

#### Input Groups

`<.input_group>` joins multiple inputs (and adjacent controls like buttons or selects) into one connected control. The group strips internal rounding and collapses adjacent borders so the children read as a single unit:

```heex
<!-- First and last name -->
<.input_group label="Full Name">
  <.input name="first_name" placeholder="First Name" />
  <.input name="last_name" placeholder="Last Name" />
</.input_group>

<!-- Two inputs separated by a static label -->
<.input_group label="Price Range">
  <.input name="min_price" placeholder="Min price">
    <:inner_prefix>$</:inner_prefix>
  </.input>
  <div class="shrink-0 bg-emphasis border-y border-base shadow-xs self-stretch flex items-center justify-center px-2 text-foreground-softest">
    to
  </div>
  <.input name="max_price" placeholder="Max price">
    <:inner_prefix>$</:inner_prefix>
  </.input>
</.input_group>

<!-- Card number, expiry, and CVC sharing one connected control -->
<.input_group>
  <.input name="card_number" placeholder="Card Number">
    <:inner_prefix><.icon name="hero-credit-card" class="icon" /></:inner_prefix>
  </.input>
  <div class="w-24 shrink-0">
    <.input name="expiry" placeholder="MM / YY" />
  </div>
  <div class="w-20 shrink-0">
    <.input name="cvc" placeholder="CVC" />
  </div>
</.input_group>
```

To give a child a fixed width, wrap it in a `div` that carries the width and `shrink-0`, as the expiry and CVC fields do above. See `input_group/1` for why a width in the child's own `class` leaves a gap.

###### Use One Size Per Group

All children of `<.input_group>` should share the same `size` value. Mixing sizes leaves children at different heights and breaks the connected border.

#### Constraining Field Width

By default the field fills the width of its container. To narrow only the field while keeping the label, description, and helper text at their natural width, apply a width utility to any ancestor that targets `[data-part=field-root]`:

```heex
<div class="**:data-[part=field-root]:max-w-xs">
  <.input label="Postal code" description="Used for billing" name="zip" />
</div>
```

This pattern works uniformly across all Fluxon input-shaped form components.

#### Examples

##### Login form with changeset binding

```heex
<.form :let={f} for={@form} phx-submit="sign_in" phx-change="validate">
  <.input field={f[:email]} type="email" label="Email" autocomplete="email" required />
  <.input field={f[:password]} type="password" label="Password" autocomplete="current-password" required>
    <:inner_suffix>
      <.button type="button" variant="tertiary" size="icon-sm" phx-click={JS.dispatch("toggle-password")}>
        <.icon name="hero-eye" class="icon" />
      </.button>
    </:inner_suffix>
  </.input>

  <.button type="submit" color="primary">Sign in</.button>
</.form>
```

##### Top-bar search with submit button

```heex
<.input name="q" type="search" placeholder="Search articles..." value={@query} phx-debounce="200">
  <:inner_prefix>
    <.icon name="hero-magnifying-glass" class="icon" />
  </:inner_prefix>
  <:outer_suffix>
    <.button color="primary" phx-click="search">Search</.button>
  </:outer_suffix>
</.input>
```

##### Invite teammates by email

```heex
<.input
  field={@form[:email]}
  type="email"
  label="Invite teammates"
  placeholder="teammate@company.com"
  description="They'll receive a sign-up link valid for 7 days."
>
  <:inner_prefix>
    <.icon name="hero-at-symbol" class="icon" />
  </:inner_prefix>
  <:outer_suffix>
    <.button color="primary" phx-disable-with="Sending...">
      Send invite
    </.button>
  </:outer_suffix>
</.input>
```

##### Money amount with a currency picker

```heex
<.input field={@form[:amount]} type="number" label="Amount" min="0" step="0.01">
  <:outer_prefix>
    <select name="currency" class="h-full w-full rounded-l-base border-none focus:ring-0 px-2">
      <option value="USD">USD</option>
      <option value="EUR">EUR</option>
      <option value="GBP">GBP</option>
    </select>
  </:outer_prefix>
</.input>
```

##### Address group: postal code + city

```heex
<.input_group label="Address" help_text="We use this to estimate shipping.">
  <div class="w-32 shrink-0">
    <.input field={@form[:postal_code]} placeholder="Postal code" />
  </div>
  <.input field={@form[:city]} placeholder="City" />
</.input_group>
```

##### Date and time range

```heex
<.input_group label="When">
  <div class="w-44 shrink-0">
    <.input field={@form[:starts_on]} type="date" />
  </div>
  <div class="w-32 shrink-0">
    <.input field={@form[:starts_at]} type="time" />
  </div>
</.input_group>
```


#### Component reference

##### `<.input>`

Renders a labeled text input with support for sizes, input types, affix slots, and form integration.

Use this for any single-line text-shaped value: names, emails, passwords, search, numbers, and native date/time pickers. The component renders the `<input>` element plus its surrounding label, description, helper text, error messages, and the inner/outer prefix/suffix slots.

Pass a [`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html) via `field` to bind the input to a changeset-backed form, or pass `name`, `value`, and optionally `errors` directly for standalone use.

#### Attributes

- `id` (`:any`) - Sets the input's `id`. When omitted, the component falls back to the value of `name` (or to `field.id` when `field` is set) so the rendered `<label>` can target the input via `for`.
  Defaults to `nil`.
- `label` (`:string`) - Primary label text rendered above the field. Associated with the input through the `for` attribute, using the input's `id`. When omitted, no `<label>` is rendered.
  Defaults to `nil`.
- `sublabel` (`:string`) - Short inline hint rendered alongside the main `label`. Use for state cues such as `"(required)"`, `"(optional)"`, or units that belong with the label rather than the field.
  Defaults to `nil`.
- `description` (`:string`) - Longer guidance text rendered between the label and the field. Use for sentences that explain the field's purpose or set expectations about the value.
  Defaults to `nil`.
- `help_text` (`:string`) - Helper text rendered below the field. Use for tips, formatting hints, or follow-up instructions that are easier to read after the user has seen the input.
  Defaults to `nil`.
- `class` (`:any`) - Extra CSS classes applied to the inner `<label data-part="field">` element that wraps the input and any inner affixes. Use this to adjust the field's width, padding, or background without affecting the surrounding label and helper text. Inside `<.input_group>`, set a fixed width on a wrapping `div` instead (see `input_group/1`).
  Defaults to `nil`.
- `size` (`:string`) - Controls the field height, horizontal padding, and font size.
    - `xs`: 28px tall. Best for dense layouts like filter bars and table-cell editors.
    - `sm`: 32px tall. Useful for toolbars and compact admin forms.
    - `md`: 36px tall. Default size for most forms.
    - `lg`: 40px tall. Good for prominent fields such as hero search bars or sign-up forms.
    - `xl`: 44px tall. For high-emphasis single-field surfaces such as landing-page email capture.
  Defaults to `"md"`.
  Defaults to `"md"`. Must be one of `"xs"`, `"sm"`, `"md"`, `"lg"`, or `"xl"`.
- `disabled` (`:boolean`) - When `true`, the field cannot be focused or edited and renders with reduced contrast. Disabling a parent `<fieldset>` cascades through HTML's native `:disabled` semantics without setting this attribute on each input.
  Defaults to `false`.
- `clearable` (`:boolean`) - Renders a clear button inside the field once the input has a value. Clicking it empties the field, fires the form's `phx-change`, and returns focus to the input. Applies to text-like types (`text`, `search`, `email`, `tel`, `url`, `password`, `number`) and is ignored for the native date, time, and color pickers. Not rendered when `disabled`; hidden while `readonly`.
  Defaults to `false`.
- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - A [`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html) struct, typically obtained from a form binding such as `f[:email]`. When provided, the input derives its `id`, `name`, `value`, and `errors` from the struct, and runs error messages through the project's translation helper. Errors are only shown after the field has been touched, as reported by [`Phoenix.Component.used_input?/1`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.Component.html#used_input?/1).
- `value` (`:any`) - The current value of the input. Required when not using `field`. When `field` is set, this attribute is ignored in favor of `field.value`.
- `name` (`:any`) - The submitted name for the input. Required when not using `field`. When `field` is set, this attribute is ignored in favor of `field.name`.
- `errors` (`:list`) - A list of error message strings rendered below the field. When `field` is set, errors are pulled from `field.errors` and translated automatically; use this attribute to surface errors on standalone inputs that are not bound to a form field.
  Defaults to `[]`.
- `type` (`:string`) - The HTML `type` attribute on the underlying `<input>`. Choose the type that matches the value being collected so the browser provides the right keyboard, validation hints, and native picker.
    - `text` (default): general-purpose text entry.
    - `email`: email addresses; engages email-aware mobile keyboards and built-in validation.
    - `password`: masked entry for credentials.
    - `search`: search inputs; some browsers add a clear button.
    - `tel`: phone numbers; mobile keyboards switch to a numeric layout.
    - `url`: URL entry with built-in validation hints.
    - `number`: numeric values; pair with `min`, `max`, and `step` from the global rest attributes. For stepper buttons and locale-aware formatting, reach for [`Fluxon.Components.NumberInput`](Fluxon.Components.NumberInput.html).
    - `date`, `time`, `datetime-local`, `month`, `week`: native date/time pickers.
    - `color`: native color picker.
    - `hidden`: renders only `<input type="hidden">` with no surrounding label, affixes, or errors. Use for values that must round-trip with the form but should not be visible to the user.
  Defaults to `"text"`. Must be one of `"color"`, `"date"`, `"datetime-local"`, `"email"`, `"month"`, `"number"`, `"password"`, `"search"`, `"tel"`, `"text"`, `"time"`, `"url"`, `"week"`, or `"hidden"`.
- Global attributes are accepted. Any additional HTML attributes supported by `<input>`, forwarded as-is to the rendered element. Common values include `placeholder`, `autocomplete`, `required`, `readonly`, `min`/`max`/`step` for numeric and date types, and Phoenix bindings such as `phx-change`, `phx-debounce`, and `phx-blur`. Supports all globals plus: `["accept", "autocomplete", "capture", "cols", "form", "list", "max", "maxlength", "min", "minlength", "pattern", "placeholder", "readonly", "required", "rows", "size", "step"]`.

#### Slots

- `inner_prefix` - Content rendered *inside* the field border, before the input. Use for inline icons or short static text such as a currency symbol or URL prefix. Multiple slot entries stack in declaration order.Accepts attributes:
    - `class` (`:any`) - Extra CSS classes for the inner prefix wrapper.
- `outer_prefix` - Content rendered *outside* the field, attached to its leading edge. Use for buttons, dropdowns, or static text labels conceptually paired with the input. The component rounds the leading corners and overlaps borders so the affix joins the field as a single control. Multiple slot entries stack in declaration order.Accepts attributes:
    - `class` (`:any`) - Extra CSS classes for the outer prefix wrapper.
- `inner_suffix` - Content rendered *inside* the field border, after the input and after the built-in clear button when `clearable` is set. Use for inline icons, password reveal toggles, or inline loading indicators. Multiple slot entries stack in declaration order.Accepts attributes:
    - `class` (`:any`) - Extra CSS classes for the inner suffix wrapper.
- `outer_suffix` - Content rendered *outside* the field, attached to its trailing edge. Use for action buttons or trailing dropdowns. The component rounds the trailing corners and overlaps borders so the affix joins the field as a single control. Multiple slot entries stack in declaration order.Accepts attributes:
    - `class` (`:any`) - Extra CSS classes for the outer suffix wrapper.

##### `<.input_group>`

Renders a row of inputs (and adjacent controls) joined into a single connected control.

Use this when several values are conceptually one input (first/last name, postal code/city, card number/expiry/CVC, date/time range). The group strips internal rounding from its children and overlaps adjacent borders so the row reads as one control. A shared label, description, and helper text apply to the whole group.

Direct children are typically `<.input>`, `<.select>`, `<.button>`, or any element with a `data-part` attribute that the group recognizes for border alignment.

###### Use One Size Per Group

All inputs and buttons inside the group should share the same `size`. Mixing sizes leaves children at different heights and breaks the connected border.

#### Fixed-Width Children

Inputs, selects, and date pickers split the row evenly. To pin one to a fixed width, wrap it in a `div` with the width and `shrink-0`; the other children share the space that's left:

```heex
<.input_group label="Card details">
  <.input name="card_number" placeholder="Card number" />
  <div class="w-24 shrink-0">
    <.input name="expiry" placeholder="MM / YY" />
  </div>
</.input_group>
```

Putting the width in the child's own `class` (`<.input class="w-24" />`) doesn't work here. That `class` sizes the bordered field inside the child, not the child's slot in the row, so the slot keeps its even share and the leftover shows up as a gap before the next child.

#### Examples

```heex
<.input_group label="Login Credentials">
  <.input name="email" placeholder="Email" size="lg" />
  <.input name="password" type="password" placeholder="Password" size="lg" />
</.input_group>
```

#### Attributes

- `class` (`:any`) - Extra CSS classes applied to the inner `<div data-part="input-group">` that wraps the grouped controls. Use for layout adjustments specific to the row of inputs without affecting the surrounding label and helper text.
  Defaults to `nil`.
- `label` (`:string`) - Primary label rendered above the entire group. The label is not associated with any specific child input via `for`; pair individual inputs with their own labels when each field needs an independent association.
  Defaults to `nil`.
- `sublabel` (`:string`) - Short inline hint rendered alongside the group's main `label`, such as `"(required)"`. Defaults to `nil`.
- `description` (`:string`) - Longer guidance text rendered between the group label and the grouped inputs. Use for sentences that explain how the children combine into a single value.
  Defaults to `nil`.
- `help_text` (`:string`) - Helper text rendered below the grouped inputs. Use for tips or formatting hints that apply to the group as a whole.
  Defaults to `nil`.

#### Slots

- `inner_block` (required) - The grouped controls. Typically one or more `<.input>`, `<.select>`, or `<.button>` components, plus optional static elements (such as a separator `<div>`) for visual structure. Border rounding and joining is handled automatically based on the position of each child.

## Examples: input

Source: https://fluxonui.com/components/input

Single-line text field with sizes, native input types, affix slots, and grouped controls.

#### Basic

```heex
<.input name="email" label="Email" placeholder="you@example.com" />
```

#### Sizes

Set `size` to one of `xs`, `sm`, `md`, `lg`, or `xl` to match the surrounding density.

```heex
<.input size="xs" name="size_xs" placeholder="Extra small" />
<.input size="sm" name="size_sm" placeholder="Small" />
<.input size="md" name="size_md" placeholder="Medium (default)" />
<.input size="lg" name="size_lg" placeholder="Large" />
<.input size="xl" name="size_xl" placeholder="Extra large" />
```

#### Label, description, and help text

Combine `label`, `sublabel`, `description`, and `help_text` to build the label area without extra wrappers.

```heex
<.input
  name="api_key"
  label="API key"
  sublabel="(required)"
  description="Used to authenticate requests against your account."
  help_text="Stored encrypted at rest. Rotate keys from your account settings."
  placeholder="sk_live_..."
/>
```

#### Input types

`type` maps to the underlying `<input>` type, so the browser provides the matching keyboard, validation, and native picker.

```heex
<.input type="email" name="email_type" label="Email" placeholder="you@example.com" />
<.input type="password" name="password_type" label="Password" value="hunter2" />
<.input type="number" name="quantity_type" label="Quantity" min="1" max="10" value="3" />
<.input type="date" name="appointment_type" label="Appointment" />
<.input type="time" name="start_at_type" label="Start time" />
```

#### Clearable

Set `clearable` to render a clear button inside the field. It only appears once a value is present, and clearing dispatches a `change` event so `phx-change` bindings are notified. Ignored for the native date, time, and color pickers.

```heex
<.input type="search" name="q" placeholder="Search products..." clearable>
  <:inner_prefix>
    <.icon name="hero-magnifying-glass" class="icon" />
  </:inner_prefix>
</.input>
<.input field={f[:title]} label="Title" clearable />
```

#### Inner prefix

`:inner_prefix` renders inside the field border, before the input. Fits inline icons and short static text.

```heex
<.input name="card_number" placeholder="0000 0000 0000 0000">
  <:inner_prefix>
    <.icon name="hero-credit-card" class="icon" />
  </:inner_prefix>
</.input>

<.input name="subdomain" placeholder="yourcompany">
  <:inner_prefix class="pointer-events-none text-foreground-softer">https://www.</:inner_prefix>
</.input>
```

#### Inner suffix

`:inner_suffix` renders inside the field border, after the input. Drop in password reveal toggles, inline loading, or error indicators.

```heex
<.input name="password_suffix" type="password" value="supersecret">
  <:inner_suffix>
    <.button variant="ghost" size="icon-sm" type="button" title="Show password">
      <.icon name="hero-eye" class="icon" />
    </.button>
  </:inner_suffix>
</.input>

<.input name="search_suffix" placeholder="Searching...">
  <:inner_suffix>
    <.loading variant="ring-bg" />
  </:inner_suffix>
</.input>

<.input name="email_suffix" value="invalid@" errors={["Must be a valid email address."]}>
  <:inner_suffix>
    <.icon name="hero-exclamation-circle" class="size-5 text-danger" />
  </:inner_suffix>
</.input>
```

#### Outer prefix

`:outer_prefix` attaches to the field's leading edge, outside the border. Borders and corners join automatically.

```heex
<.input name="amount" type="number" placeholder="0.00">
  <:inner_prefix class="text-foreground-softer">$</:inner_prefix>
  <:outer_prefix>
    <select class="h-full rounded-l-base border-none bg-emphasis px-3 text-sm focus:ring-0">
      <option value="USD">USD</option>
      <option value="EUR">EUR</option>
      <option value="GBP">GBP</option>
    </select>
  </:outer_prefix>
</.input>

<.input name="domain" placeholder="mysite">
  <:outer_prefix class="bg-emphasis px-3 text-foreground-softer">https://</:outer_prefix>
</.input>
```

#### Outer suffix

`:outer_suffix` attaches to the field's trailing edge. Match the button's `size` to the input's so the joint stays flush.

```heex
<.input name="refund_amount" type="number" placeholder="0.00">
  <:inner_prefix class="text-foreground-softer">$</:inner_prefix>
  <:outer_suffix>
    <.button>Refund</.button>
  </:outer_suffix>
</.input>

<.input name="weight" type="number" placeholder="50">
  <:outer_suffix class="bg-emphasis px-3 text-foreground-softer">kg</:outer_suffix>
</.input>
```

#### Search with submit

Common header pattern: a leading magnifier icon and a trailing submit button joined to the field.

```heex
<.input
  type="search"
  name="q"
  placeholder="Search articles..."
  phx-debounce="200"
>
  <:inner_prefix>
    <.icon name="hero-magnifying-glass" class="icon" />
  </:inner_prefix>
  <:outer_suffix>
    <.button color="primary" phx-click="search">Search</.button>
  </:outer_suffix>
</.input>
```

#### Invite by email

Combine an `:inner_prefix` icon with an `:outer_suffix` action button. The trailing button absorbs the field's right border for one connected control.

```heex
<.input
  type="email"
  name="invite_email"
  placeholder="teammate@company.com"
>
  <:inner_prefix>
    <.icon name="hero-at-symbol" class="icon" />
  </:inner_prefix>
  <:outer_suffix>
    <.button color="primary">
      <.icon name="hero-paper-airplane" class="icon" /> Invite
    </.button>
  </:outer_suffix>
</.input>
```

#### Money amount

Two affixes share one field: an `:outer_prefix` currency picker on the leading edge and an `:inner_prefix` dollar sign inside the field.

```heex
<.input
  type="number"
  name="money_amount"
  label="Amount"
  help_text="Charged in the selected currency."
  min="0"
  step="0.01"
  placeholder="0.00"
>
  <:inner_prefix class="text-foreground-softer">$</:inner_prefix>
  <:outer_prefix>
    <select class="h-full rounded-l-base border-none bg-emphasis px-3 text-sm focus:ring-0">
      <option value="USD">USD</option>
      <option value="EUR">EUR</option>
      <option value="GBP">GBP</option>
    </select>
  </:outer_prefix>
</.input>
```

#### Disabled

Set `disabled` to block focus and edits. Disabling a parent `<fieldset>` cascades through native HTML semantics.

```heex
<.input name="locked" label="Account ID" value="acct_2BvKj1..." disabled />
```

#### Readonly

Set `readonly` to keep focus and copy/select behavior, but block edits to the value.

```heex
<.input name="reference" label="Reference" value="REF-2025-0042" readonly />
```

#### Validation errors

Bind `field` to a `Phoenix.HTML.FormField` and the input renders translated changeset errors automatically once the field has been touched.

```heex
<.form :let={f} for={@form} phx-change="validate" phx-submit="save">
  <.input field={f[:first_name]} label="First name" />
  <.input field={f[:last_name]} label="Last name" />
  <.input field={f[:email]} type="email" label="Email" />
  <.input
    field={f[:phone]}
    label="Phone"
    help_text="Format: (555) 555-5555"
  />
</.form>
```

```elixir
def handle_event("validate", %{"user" => _params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end

def handle_event("save", %{"user" => _params}, socket) do
  # Persist the user
  {:noreply, socket}
end
```

#### Group: full name

Wrap inputs in `<.input_group>` to join them into one connected control with a shared label and a single border.

```heex
<.input_group label="Full name">
  <.input name="first_name" placeholder="First name" />
  <.input name="last_name" placeholder="Last name" />
</.input_group>
```

#### Group: card details

Three inputs read as one control. Use the same `size` on every child so heights stay flush.

```heex
<.input_group label="Card details">
  <.input name="group_card_number" placeholder="Card number">
    <:inner_prefix>
      <.icon name="hero-credit-card" class="icon" />
    </:inner_prefix>
  </.input>
  <div class="w-24 shrink-0">
    <.input name="group_card_expiry" placeholder="MM / YY" />
  </div>
  <div class="w-20 shrink-0">
    <.input name="group_card_cvc" placeholder="CVC" />
  </div>
</.input_group>
```

#### Group: date and time range

Native `date` and `time` pickers slot directly into `<.input_group>`. The leading and trailing corners round automatically.

```heex
<.input_group label="When" help_text="Both date and time use the visitor's local timezone.">
  <div class="w-44 shrink-0">
    <.input type="date" name="starts_on" />
  </div>
  <div class="w-32 shrink-0">
    <.input type="time" name="starts_at" />
  </div>
</.input_group>
```

# Fluxon.Components.Button

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.button>`, `<.button_group>`.

**Contents**

- API
- Examples: button
- Examples: button-group

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Button.html

Provides `<.button>` and `<.button_group>` components for interactive actions and navigation.

The button component renders either a `<button>` or an `<a>` element depending on the attributes passed to it, so the same component covers form submissions, click handlers, and navigation links. It exposes visual variants, semantic colors, and size options (including dedicated icon-only sizes) that automatically scale any nested `<.icon>`.

The companion `<.button_group>` joins adjacent buttons into a single connected unit, removing inner border radii and overlapping borders so the buttons read as one control.

#### Usage

Render a button with the default styling:

```heex
<.button>Default Button</.button>
```

Combine `variant` and `color` to communicate priority and intent:

```heex
<.button variant="solid" color="primary">Save</.button>
<.button variant="soft" color="info">Learn more</.button>
<.button variant="ghost">Cancel</.button>
```

Wire LiveView events directly through the rest attribute:

```heex
<.button variant="solid" color="primary" phx-click="save">
  Save Changes
</.button>
```

#### Visual Variants

Each variant tunes background, border, and shadow treatment for a specific level of emphasis. The available variants are:

```heex
<.button variant="solid" color="primary">Solid</.button>
<.button variant="soft" color="primary">Soft</.button>
<.button variant="surface" color="primary">Surface</.button>
<.button variant="outline">Outline (Default)</.button>
<.button variant="dashed">Dashed</.button>
<.button variant="ghost">Ghost</.button>
```

- `solid`: filled background with the strongest visual weight. Use for the single primary action on a screen (save, submit, continue).
- `soft`: tinted background without a visible border. Use for secondary actions that should feel related to the primary action.
- `surface`: same tinted background as `soft` plus a colored border. Use for contained secondary actions that need a clearer boundary.
- `outline`: bordered with a transparent background. Default. Use for neutral actions and most general-purpose buttons.
- `dashed`: dashed border with transparent background. Use for placeholder, draft, or "add" actions that hint at incompleteness.
- `ghost`: no border or background until hover. Use for toolbar buttons, icon-only affordances, and minimal utility actions.

Only `solid` fills itself with the chosen color. The rest tint their text and border and leave the background alone, and on the default `color="primary"` they render as neutral chrome rather than brand-colored.

#### Semantic Colors

Colors carry meaning across both light and dark modes. Each color defines styles for every variant. The available colors are:

```heex
<.button color="primary" variant="solid">Primary</.button>
<.button color="info" variant="soft">Info</.button>
<.button color="success" variant="surface">Success</.button>
<.button color="warning" variant="outline">Warning</.button>
<.button color="danger" variant="ghost">Danger</.button>
```

- `primary`: the default. On `solid` it paints the brand color for the most important action in the current context (save, submit, continue). On every lower-emphasis variant it reads as neutral chrome, so an unadorned `<.button>` never picks up a brand tint. Pass a color utility, such as `class="text-primary"`, to opt into one.
- `info`: informational actions (view details, learn more, open docs).
- `success`: positive actions and confirmations (approve, confirm, mark complete).
- `warning`: actions that need extra attention (proceed despite a warning, retry).
- `danger`: destructive or irreversible actions (delete, remove, revoke).

#### Sizes

Sizes scale height, padding, font size, and the size of any nested icon. Use them to match the surrounding density of the screen:

```heex
<.button size="xs">Extra Small</.button>
<.button size="sm">Small</.button>
<.button size="md">Medium (Default)</.button>
<.button size="lg">Large</.button>
<.button size="xl">Extra Large</.button>
```

| Size | Height | Text | Icon Size | Use Case |
| --- | --- | --- | --- | --- |
| `xs` | 28px | xs | 14px | Compact UI, dense tables, inline controls |
| `sm` | 32px | sm | 16px | Secondary actions, toolbar buttons |
| `md` | 36px | sm | 16px | Default. Most form and page actions |
| `lg` | 40px | sm | 18px | Primary actions on form-heavy pages |
| `xl` | 44px | base | 20px | Hero sections, prominent calls to action |

##### Icon-Only Sizes

Square sizes are tuned for buttons whose only content is an icon. They keep the icon visually centered without extra padding tweaks:

```heex
<.button size="icon-sm" aria-label="Edit">
  <.icon name="hero-pencil" class="icon" />
</.button>

<.button size="icon" variant="solid" color="primary" aria-label="Search">
  <.icon name="hero-magnifying-glass" class="icon" />
</.button>

<.button size="icon-lg" variant="ghost" aria-label="Close">
  <.icon name="hero-x-mark" class="icon" />
</.button>
```

| Size | Dimensions | Icon Size | Use Case |
| --- | --- | --- | --- |
| `icon-xs` | 28 x 28px | 14px | Very compact icon actions |
| `icon-sm` | 32 x 32px | 16px | Small icon actions |
| `icon-md` | 36 x 36px | 18px | Standard icon actions |
| `icon` | 36 x 36px | 18px | Alias for `icon-md` |
| `icon-lg` | 40 x 40px | 20px | Large icon actions |
| `icon-xl` | 44 x 44px | 22px | Extra large icon actions |

#### Icons

Any icon placed inside the button slot is automatically sized and spaced based on the button's `size` attribute. Always add the `icon` class to `<.icon>` so the size and spacing rules can target it:

```heex
<.button size="lg" variant="solid" color="success">
  <.icon name="hero-check-circle" class="icon" /> Order Confirmed
</.button>

<.button size="sm" variant="ghost" color="danger">
  <.icon name="hero-trash" class="icon" /> Remove Item
</.button>

<.button size="icon" phx-click="toggle-sidebar" aria-label="Toggle sidebar">
  <.icon name="hero-bars-3" class="icon" />
</.button>
```

###### Icon class required

The `icon` class on `<.icon>` is required for automatic sizing, alignment, and the subtle color de-emphasis applied to icons inside buttons.

```heex
<.button>
  <.icon name="hero-check" class="icon" /> Confirm
</.button>
```

#### Rendering as a Link

By default the component renders a `<button>` element. Pass any of `href`, `navigate`, or `patch` and it renders a Phoenix `<.link>` (`<a>` element) instead, while keeping the same styling:

```heex
<.button navigate={~p"/dashboard"} variant="solid" color="primary">
  Go to Dashboard
</.button>

<.button href="https://example.com" target="_blank" rel="noopener" variant="soft">
  External Link
</.button>

<.button patch={~p"/users?sort=name"} variant="ghost">
  Sort by Name
</.button>
```

When rendered as a link, the component forwards standard anchor attributes (`target`, `download`, `rel`, `hreflang`, `referrerpolicy`) and Phoenix navigation attributes (`navigate`, `patch`, `href`, `replace`, `method`, `csrf_token`). When rendered as a button, it forwards standard button attributes (`type`, `autofocus`, `form`, `formaction`, `formmethod`, `formenctype`, `formnovalidate`, `formtarget`, `name`, `value`).

#### Cursor

A button shows the browser's arrow cursor, and a button rendered as a link shows the hand. The hand tells people the button takes them somewhere, so they can open it in a new tab. The rest of the library follows the same rule: close buttons, tabs, accordions, and menu toggles show the arrow, and links show the hand.

To show the hand on every button instead, add this rule to your `app.css`:

```css
@layer base {
  button:not(:disabled),
  [role="button"]:not(:disabled) {
    cursor: pointer;
  }
}
```

It covers every button in your app, including the ones inside other Fluxon components. The `select` and `tags_input` fields, checkbox and radio items in a dropdown, and dropdowns with a custom `:toggle` keep the arrow.

For a single button, or a custom `:toggle`, a class is enough:

```heex
<.button class="cursor-pointer">Save</.button>
```

#### Disabled State

Disabled buttons render with reduced opacity, no shadow, and no pointer events. For the `<button>` element the native `disabled` attribute is used; for links rendered as `<a>` the component sets `data-disabled` instead, since anchors do not have a native `disabled` attribute:

```heex
<.button disabled>Cannot Click</.button>
<.button disabled variant="solid" color="primary">Submitting...</.button>
<.button disabled navigate={~p"/dashboard"}>Coming Soon</.button>
```

#### Button Groups

Wrap related buttons in `<.button_group>` to render them as a single connected segmented control. The group removes inner border radii on adjacent buttons, overlaps their borders so they share an edge, and lifts the focused button above its siblings:

```heex
<.button_group>
  <.button>Year</.button>
  <.button>Month</.button>
  <.button>Week</.button>
</.button_group>
```

Mix text and icon-only buttons in a single group, for example a copy action with an alternate icon-only entry point:

```heex
<.button_group>
  <.button variant="solid" color="info">Copy</.button>
  <.button variant="solid" color="info" size="icon-md" aria-label="Copy with options">
    <.icon name="hero-clipboard-document" class="icon" />
  </.button>
</.button_group>
```

#### Examples

##### Primary form action

```heex
<.button variant="solid" color="primary" size="lg" phx-click="submit-form">
  <.icon name="hero-paper-airplane" class="icon" />
  Submit Application
</.button>
```

##### Destructive action with confirmation

```heex
<.button
  variant="solid"
  color="danger"
  phx-click="delete_item"
  phx-value-id={@item.id}
  data-confirm="Are you sure? This cannot be undone."
>
  <.icon name="hero-trash" class="icon" /> Delete Item
</.button>
```

##### Navigation link styled as a button

```heex
<.button navigate={~p"/settings"} variant="ghost" size="sm">
  <.icon name="hero-cog-6-tooth" class="icon" /> Account Settings
</.button>
```

##### Icon-only toolbar action

```heex
<.button
  size="icon"
  variant="ghost"
  phx-click="show-details"
  phx-value-id={@user.id}
  aria-label="View user details"
>
  <.icon name="hero-eye" class="icon" />
</.button>
```

##### Submit and cancel pair in a button group

```heex
<.button_group>
  <.button phx-click="cancel">Cancel</.button>
  <.button variant="solid" color="primary" type="submit">Save</.button>
</.button_group>
```


#### Component reference

##### `<.button>`

Renders a button or link styled with the chosen variant, color, and size.

Use this for click handlers, form submissions, and navigation. The component renders a `<button>` by default and switches to a Phoenix `<.link>` (`<a>` element) when any of `href`, `navigate`, or `patch` is provided, so the same call site can drive an action or a route change. Variant, color, and size classes are merged with anything passed to `class`, with later classes taking precedence.

#### Examples

```heex
<.button phx-click="save">Save Changes</.button>

<.button variant="solid" color="primary" size="lg">
  <.icon name="hero-plus" class="icon" /> Create New
</.button>

<.button variant="ghost" color="danger" phx-click="delete">
  <.icon name="hero-trash" class="icon" /> Delete
</.button>

<.button navigate={~p"/dashboard"} variant="soft" color="info">
  Go to Dashboard
</.button>

<.button size="icon" variant="ghost" aria-label="Search">
  <.icon name="hero-magnifying-glass" class="icon" />
</.button>
```

#### Attributes

- `color` (`:string`) - The semantic color of the button. Each color defines styles for every variant and is tuned for both light and dark modes through the design system tokens.
    - `primary`: the default. Brand-colored on `solid`, neutral chrome on every other variant, so a plain `<.button>` stays neutral whatever `--primary` is set to.
    - `info`: informational actions (view details, learn more).
    - `success`: positive actions and confirmations (approve, mark complete).
    - `warning`: actions that need extra attention (proceed despite a warning).
    - `danger`: destructive or irreversible actions (delete, remove).
  Defaults to `"primary"`. Must be one of `"primary"`, `"danger"`, `"warning"`, `"success"`, or `"info"`.
- `size` (`:string`) - Controls height, padding, font size, and the size of any nested `<.icon>`. Sizes prefixed with `icon-` render a square button tuned for icon-only content; `icon` is an alias for `icon-md`. Defaults to `"md"`.
  Defaults to `"md"`. Must be one of `"xs"`, `"sm"`, `"md"`, `"lg"`, `"xl"`, `"icon-xs"`, `"icon-sm"`, `"icon-md"`, `"icon"`, `"icon-lg"`, or `"icon-xl"`.
- `variant` (`:string`) - The visual style of the button.
    - `solid`: filled background, strongest visual weight. Use for the single primary action on a screen.
    - `soft`: tinted background without a visible border. Use for secondary actions adjacent to a primary one.
    - `surface`: tinted background with a colored border. Use for contained secondary actions that need a clearer boundary.
    - `outline`: bordered with transparent background. Default. Use for general-purpose actions.
    - `dashed`: dashed border with transparent background. Use for placeholder, draft, or "add" actions.
    - `ghost`: no border or background until hover. Use for toolbar buttons and minimal utility actions.
  Only `solid` fills itself with `color`. On the default `color="primary"` every other variant renders as neutral chrome.
  Defaults to `"outline"`. Must be one of `"solid"`, `"soft"`, `"surface"`, `"outline"`, `"dashed"`, or `"ghost"`.
- `disabled` (`:boolean`) - When true, the button becomes non-interactive and renders with reduced opacity and no shadow. Buttons rendered as `<button>` use the native `disabled` attribute; buttons rendered as `<a>` (when `href`, `navigate`, or `patch` is set) use `data-disabled` instead, since anchors have no native `disabled` attribute.
  Defaults to `false`.
- `class` (`:any`) - Additional CSS classes appended to the button. Merged with the component's base, variant, color, and size classes, so utilities here override defaults where they conflict.
  Defaults to `nil`.
- Global attributes are accepted. Additional HTML attributes forwarded to the underlying `<button>` or `<a>` element. The component picks the element based on whether `href`, `navigate`, or `patch` is present in `rest`, and accepts attributes valid for either: standard button attributes (`type`, `autofocus`, `form`, `formaction`, `formmethod`, `formenctype`, `formnovalidate`, `formtarget`, `name`, `value`), anchor attributes (`target`, `download`, `rel`, `hreflang`, `referrerpolicy`), and Phoenix navigation attributes (`navigate`, `patch`, `href`, `replace`, `method`, `csrf_token`). Supports all globals plus: `["target", "download", "rel", "hreflang", "type", "referrerpolicy", "navigate", "patch", "href", "replace", "method", "csrf_token", "autofocus", "disabled", "form", "formaction", "formenctype", "formmethod", "formnovalidate", "formtarget", "name", "type", "value"]`.

#### Slots

- `inner_block` (required) - Content displayed inside the button. Accepts text, `<.icon>` elements, or both. Icons inside the slot are automatically sized and spaced based on `size` as long as they carry the `icon` class.

##### `<.button_group>`

Renders a container that visually joins multiple buttons into a connected segmented unit.

Use this to group related actions, such as a "Year/Month/Week" range selector or a paired action with an icon-only secondary entry point. The group strips inner border radii on adjacent buttons, overlaps their borders so they share an edge, and lifts the focused button above its siblings so its focus ring is not clipped. Renders a `<div>` container that wraps the grouped buttons.

#### Examples

```heex
<.button_group>
  <.button>Year</.button>
  <.button>Month</.button>
  <.button>Week</.button>
</.button_group>
```

Pair a labeled action with an icon-only companion:

```heex
<.button_group>
  <.button variant="solid" color="info">Copy</.button>
  <.button variant="solid" color="info" size="icon-md" aria-label="Copy with options">
    <.icon name="hero-clipboard-document" class="icon" />
  </.button>
</.button_group>
```

#### Attributes

- `class` (`:any`) - Additional CSS classes appended to the group container. Merged with the layout classes that produce the segmented appearance.
  Defaults to `nil`.
- Global attributes are accepted. Additional HTML attributes forwarded to the group container `<div>`.

#### Slots

- `inner_block` (required) - The buttons to render as a connected group. Expects one or more `<.button>` children.

## Examples: button

Source: https://fluxonui.com/components/button

Action trigger with multiple variants, sizes, icons, and a loading state.

#### Basic

```heex
<.button>Save changes</.button>
```

#### Variants

```heex
<.button variant="solid">Solid</.button>
<.button variant="surface">Surface</.button>
<.button variant="soft">Soft</.button>
<.button variant="outline">Outline</.button>
<.button variant="dashed">Dashed</.button>
<.button variant="ghost">Ghost</.button>
```

#### Colors

```heex
<.button variant="solid" color="primary">Solid</.button>
<.button variant="surface" color="primary">Surface</.button>
<.button variant="soft" color="primary">Soft</.button>
<.button variant="outline" color="primary">Outline</.button>
<.button variant="dashed" color="primary">Dashed</.button>
<.button variant="ghost" color="primary">Ghost</.button>

<.button variant="solid" color="info">Solid</.button>
<.button variant="solid" color="success">Solid</.button>
<.button variant="solid" color="warning">Solid</.button>
<.button variant="solid" color="danger">Solid</.button>
```

#### Sizes

```heex
<div class="flex items-center gap-3 flex-wrap">
  <.button size="xs">Extra Small</.button>
  <.button size="sm">Small</.button>
  <.button size="md">Medium</.button>
  <.button size="lg">Large</.button>
  <.button size="xl">Extra Large</.button>
</div>
```

#### With icons

```heex
<.button variant="solid" color="primary">
  <.icon name="hero-arrow-down-tray" class="icon" /> Download
</.button>

<.button variant="solid" color="danger">
  <.icon name="hero-trash" class="icon" /> Delete
</.button>

<.button variant="outline">
  Settings <.icon name="hero-cog-6-tooth" class="icon" />
</.button>

<.button variant="dashed">
  <.icon name="hero-funnel" class="icon" /> Filters
</.button>
```

#### Icon-only

Pair square sizes with `aria-label` so screen readers can announce the button. The `icon` class auto-sizes the glyph.

```heex
<.button size="icon" variant="ghost" aria-label="Search">
  <.icon name="hero-magnifying-glass" class="icon" />
</.button>
<.button size="icon" variant="ghost" aria-label="Filter">
  <.icon name="hero-funnel" class="icon" />
</.button>
<.button size="icon" variant="ghost" aria-label="Settings">
  <.icon name="hero-cog-6-tooth" class="icon" />
</.button>
<.button size="icon" variant="solid" color="primary" aria-label="Download">
  <.icon name="hero-arrow-down-tray" class="icon" />
</.button>
```

#### Icon sizes

Square sizes (`icon-xs` through `icon-xl`) are tuned for icon-only buttons; nested icons scale automatically.

```heex
<.button size="icon-xs" aria-label="Search">
  <.icon name="hero-magnifying-glass" class="icon" />
</.button>
<.button size="icon-sm" aria-label="Settings">
  <.icon name="hero-cog-6-tooth" class="icon" />
</.button>
<.button size="icon" aria-label="Home">
  <.icon name="hero-home" class="icon" />
</.button>
<.button size="icon-lg" aria-label="Account">
  <.icon name="hero-user" class="icon" />
</.button>
<.button size="icon-xl" aria-label="Notifications">
  <.icon name="hero-bell" class="icon" />
</.button>
```

#### Disabled

```heex
<div class="flex items-center gap-3 flex-wrap">
  <.button disabled variant="solid">Solid</.button>
  <.button disabled variant="surface">Surface</.button>
  <.button disabled variant="soft">Soft</.button>
  <.button disabled variant="outline">Outline</.button>
  <.button disabled variant="dashed">Dashed</.button>
  <.button disabled variant="ghost">Ghost</.button>
</div>
```

#### Loading

```heex
<div class="flex items-center gap-3">
  <.button variant="solid">
    <.loading class="icon text-white" />
  </.button>

  <.button>
    <.loading class="icon" /> Loading...
  </.button>

  <.button>
    <.loading variant="dots-bounce" class="icon" /> Processing
  </.button>

  <.button
    variant="solid"
    color="info"
    class="overflow-hidden relative"
    phx-click={JS.toggle_attribute({"data-loading", "true"})}
  >
    <span class="w-full block transition-transform duration-300 in-data-loading:translate-y-[calc(100%+1rem)]">
      Click me
    </span>

    <.loading class="text-foreground-info absolute left-1/2 top-1/2 -translate-y-1/2 -translate-x-1/2 opacity-0 transition-opacity duration-300 in-data-loading:opacity-100" />
  </.button>
</div>
```

#### As a link

Pass `href`, `navigate`, or `patch` and the component renders an anchor element with the same styling.

```heex
<div class="flex gap-3">
  <.button navigate="/" variant="solid" color="primary">
    Navigate
  </.button>

  <.button patch="/components/button?sort=name" variant="outline">
    Patch
  </.button>

  <.button href="https://fluxonui.com" variant="soft">
    Href
  </.button>
</div>
```

#### Destructive with confirmation

Pair `data-confirm` with destructive actions; the browser confirms before `phx-click` fires.

```heex
<.button
  variant="solid"
  color="danger"
  phx-click="delete_item"
  phx-value-id="42"
  data-confirm="Delete this item? This cannot be undone."
>
  <.icon name="hero-trash" class="icon" /> Delete item
</.button>
```

#### Customization

```heex
<.button class="rounded-full" variant="solid" color="primary">
  Pill Button
</.button>

<.button class="bg-pink-500 hover:bg-pink-600" variant="solid" color="success">
  Custom Color
</.button>

<.button class="w-full" variant="outline">
  Full Width Button
</.button>
```

## Examples: button-group

Source: https://fluxonui.com/components/button-group

Segmented control that joins related buttons into a single connected bar.

#### Basic

```heex
<.button_group>
  <.button>Year</.button>
  <.button>Month</.button>
  <.button>Week</.button>
</.button_group>
```

#### Variants

```heex
<.button_group>
  <.button variant="solid">First</.button>
  <.button variant="solid">Second</.button>
  <.button variant="solid">Third</.button>
</.button_group>

<.button_group>
  <.button variant="soft">First</.button>
  <.button variant="soft">Second</.button>
  <.button variant="soft">Third</.button>
</.button_group>

<.button_group>
  <.button variant="surface">First</.button>
  <.button variant="surface">Second</.button>
  <.button variant="surface">Third</.button>
</.button_group>

<.button_group>
  <.button variant="outline">First</.button>
  <.button variant="outline">Second</.button>
  <.button variant="outline">Third</.button>
</.button_group>

<.button_group>
  <.button variant="dashed">First</.button>
  <.button variant="dashed">Second</.button>
  <.button variant="dashed">Third</.button>
</.button_group>

<.button_group>
  <.button variant="ghost">First</.button>
  <.button variant="ghost">Second</.button>
  <.button variant="ghost">Third</.button>
</.button_group>
```

#### Sizes

```heex
<.button_group>
  <.button size="xs">Extra Small</.button>
  <.button size="xs">xs</.button>
</.button_group>

<.button_group>
  <.button size="sm">Small</.button>
  <.button size="sm">sm</.button>
</.button_group>

<.button_group>
  <.button size="md">Medium</.button>
  <.button size="md">md</.button>
</.button_group>

<.button_group>
  <.button size="lg">Large</.button>
  <.button size="lg">lg</.button>
</.button_group>

<.button_group>
  <.button size="xl">Extra Large</.button>
  <.button size="xl">xl</.button>
</.button_group>
```

#### Colors

```heex
<.button_group>
  <.button variant="solid" color="primary">Save Draft</.button>
  <.button variant="solid" color="primary">Publish</.button>
  <.button variant="solid" color="primary">Schedule</.button>
</.button_group>

<.button_group>
  <.button variant="solid" color="info">Download</.button>
  <.button variant="solid" color="info">Export</.button>
  <.button variant="solid" color="info">Share</.button>
</.button_group>

<.button_group>
  <.button variant="solid" color="success">Approve</.button>
  <.button variant="solid" color="success">Accept</.button>
  <.button variant="solid" color="success">Complete</.button>
</.button_group>

<.button_group>
  <.button variant="solid" color="warning">Review</.button>
  <.button variant="solid" color="warning">Hold</.button>
  <.button variant="solid" color="warning">Postpone</.button>
</.button_group>

<.button_group>
  <.button variant="solid" color="danger">Delete</.button>
  <.button variant="solid" color="danger">Remove</.button>
  <.button variant="solid" color="danger">Archive</.button>
</.button_group>
```

#### With icons

```heex
<.button_group>
  <.button>
    <.icon name="hero-document-duplicate" class="icon" /> Copy
  </.button>
  <.button>
    <.icon name="hero-pencil-square" class="icon" /> Edit
  </.button>
  <.button>
    <.icon name="hero-trash" class="icon" /> Delete
  </.button>
</.button_group>
```

#### Icon only

```heex
<.button_group>
  <.button size="icon" aria-label="Copy">
    <.icon name="hero-document-duplicate" class="icon" />
  </.button>
  <.button size="icon" aria-label="Paste">
    <.icon name="hero-clipboard" class="icon" />
  </.button>
  <.button size="icon" aria-label="Cut">
    <.icon name="hero-scissors" class="icon" />
  </.button>
  <.button size="icon" aria-label="Edit">
    <.icon name="hero-pencil-square" class="icon" />
  </.button>
  <.button size="icon" aria-label="Delete">
    <.icon name="hero-trash" class="icon" />
  </.button>
</.button_group>
```

#### Labeled action with icon companion

Pair a labeled primary with an icon-only entry point for an alternate flow, like 'copy now' vs 'copy with options'.

```heex
<.button_group>
  <.button variant="solid" color="info">
    <.icon name="hero-document-duplicate" class="icon" /> Copy
  </.button>
  <.button variant="solid" color="info" size="icon" aria-label="Copy with options">
    <.icon name="hero-cog-6-tooth" class="icon" />
  </.button>
</.button_group>
```

#### Segmented control

Mark the current selection with `data-active` and target it with `data-active:` utilities for a view-switcher pattern.

```heex
<.button_group>
  <.button data-active class="data-active:highlight-strong data-active:font-medium">
    <.icon name="hero-squares-2x2" class="icon" /> Grid
  </.button>
  <.button>
    <.icon name="hero-list-bullet" class="icon" /> List
  </.button>
  <.button>
    <.icon name="hero-view-columns" class="icon" /> Kanban
  </.button>
</.button_group>
```

#### Pagination

```heex
<.button_group>
  <.button size="sm" aria-label="Previous page">
    <.icon name="hero-chevron-left" class="icon" />
  </.button>
  <.button size="sm">1</.button>
  <.button size="sm" data-active class="data-active:highlight-strong data-active:font-medium">
    2
  </.button>
  <.button size="sm">3</.button>
  <.button size="sm">4</.button>
  <.button size="sm">5</.button>
  <.button size="sm" aria-label="Next page">
    <.icon name="hero-chevron-right" class="icon" />
  </.button>
</.button_group>
```

#### Split button

Combine a primary action with a `dropdown` trigger that exposes related variations of the same action.

```heex
<.button_group>
  <.button variant="solid" color="primary">
    <.icon name="hero-arrow-down-tray" class="icon" /> Export
  </.button>
  <.dropdown placement="bottom-end">
    <:toggle class="size-9 justify-center rounded-base rounded-l-none bg-primary text-foreground-primary border border-[color-mix(in_oklab,var(--primary),black_12%)] shadow-base hover:bg-primary/90 [&>.icon]:size-4.5">
      <.icon name="hero-chevron-down" class="icon" />
      <span class="sr-only">More export options</span>
    </:toggle>
    <.dropdown_button>
      <.icon name="hero-document-text" class="icon" /> Export as PDF
    </.dropdown_button>
    <.dropdown_button>
      <.icon name="hero-document-text" class="icon" /> Export as CSV
    </.dropdown_button>
    <.dropdown_separator />
    <.dropdown_button>
      <.icon name="hero-share" class="icon" /> Share link
    </.dropdown_button>
  </.dropdown>
</.button_group>
```

#### Disabled in group

```heex
<.button_group>
  <.button>Save</.button>
  <.button disabled>Edit</.button>
  <.button>Delete</.button>
</.button_group>
```

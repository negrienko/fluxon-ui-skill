# Fluxon.Components.Tooltip

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.tooltip>`.

**Contents**

- API
- Examples: tooltip

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Tooltip.html

A small floating label that appears next to a trigger element on hover or keyboard focus.

Tooltip is the right choice for short, non-interactive hints: explaining what an icon button does, expanding a truncated label, or providing a one-line note on a form field. Tooltips position themselves automatically relative to the trigger, flip and shift to stay inside the viewport, and hide when the cursor leaves or the trigger loses focus.

###### Choosing between `tooltip` and `popover`

Reach for `tooltip` for short, non-interactive labels and hints. The content closes as soon as the user moves away and is not focusable on its own. Reach for [`Fluxon.Components.Popover`](Fluxon.Components.Popover.html) when the floating content needs to be focused, scrolled, contain links, or stay open while the user interacts with it.

#### Usage

The simplest tooltip wraps a trigger element and supplies a one-line label via `value`:

```heex
<.tooltip value="Opens in a new window">
  <.button>Open</.button>
</.tooltip>
```

For richer content, omit `value` and use the `:content` slot:

```heex
<.tooltip>
  <.button>View details</.button>
  <:content>
    <div class="space-y-2">
      <img src={~p"/images/preview.png"} class="rounded-lg w-full" />
      <p class="text-sm">Preview of the document layout and structure.</p>
    </div>
  </:content>
</.tooltip>
```

When both `value` and `:content` are provided, `value` wins.

#### Placement

The `placement` attribute hints at the preferred side. The tooltip flips to the opposite side if there is not enough space in the preferred direction, and shifts along the trigger to stay inside the viewport.

| Placement | When to use |
| --- | --- |
| `top` | Default. Best for triggers in the middle or upper half of the viewport. |
| `bottom` | Triggers near the top of the viewport, or where a downward tail reads more naturally (toolbars, top nav). |
| `left` | Triggers on the right edge of a row, or where the tooltip should not cover content above or below. |
| `right` | Triggers on the left edge of a row, or in a sidebar where the tooltip should expand into the main content area. |

```heex
<div class="flex gap-4">
  <.tooltip value="Opens in a new window" placement="top">
    <.button>Top</.button>
  </.tooltip>

  <.tooltip value="Saves to your profile" placement="right">
    <.button>Right</.button>
  </.tooltip>

  <.tooltip value="Requires permission" placement="bottom">
    <.button>Bottom</.button>
  </.tooltip>
</div>
```

#### Trigger Patterns

By default the trigger is the first child of `<.tooltip>` and the tooltip wrapper renders as `display: contents`, so the trigger keeps its place in the layout:

```heex
<.tooltip value="Share this page">
  <.button variant="ghost"><.icon name="hero-share" /></.button>
</.tooltip>
```

When the trigger cannot be a direct child (third-party components, complex layouts, multiple triggers sharing one tooltip), pass a CSS selector via `target`. The tooltip listens for hover and focus on the targeted element and positions itself relative to it instead:

```heex
<button id="external-btn" type="button">External Trigger</button>

<.tooltip value="Targets an external element" target="#external-btn">
  <span></span>
</.tooltip>
```

###### `target` selector resolves once

The `target` selector is resolved on mount; if the matching element is added to the DOM later, the tooltip will not pick it up. Render both the tooltip and its target in the same LiveView render so they mount together.

###### Pass an `id` inside markup that re-renders

When `id` is omitted it is generated fresh on every render. LiveView keys DOM patches on the element id, so a tooltip without an explicit `id` that sits in markup the server re-renders is discarded and rebuilt on every patch — it can vanish from under the cursor mid-hover, and whether it opens at all depends on the timing of the patch.

A static page, or markup LiveView never re-renders, is unaffected. Everywhere else, give the tooltip a stable `id`:

```heex
<.tooltip id={"row-#{row.id}-status"} value={row.status_note}>
  <.badge>{row.status}</.badge>
</.tooltip>
```

#### Hover Delay

Tooltips wait `delay` milliseconds (default `200`) before appearing, so a fast cursor sweep across a row of icons does not flash a tooltip on every one. Once a tooltip has been visible, subsequent tooltips on the page open instantly until 500ms passes with no tooltip visible: this "warmup" makes scanning a toolbar feel responsive after the first interaction without losing the protection against accidental hovers.

Set `delay={0}` to opt out of the delay entirely:

```heex
<.tooltip value="Archived items are hidden from the main view" delay={0}>
  <.icon name="hero-archive" />
</.tooltip>
```

When the cursor moves from the trigger onto the tooltip itself the tooltip stays open, so rich content that contains links or images can be read without it disappearing mid-hover.

#### Showing and Dismissing

A tooltip opens when the trigger is hovered or receives keyboard focus, so keyboard users see the same hints as pointer users. Focus that comes from a mouse click does not open the tooltip; only keyboard focus (for example tabbing to the trigger) does. That keeps a click on a button from leaving a tooltip pinned open after the cursor moves away.

A visible tooltip hides when the cursor leaves, when the trigger loses focus, when `Escape` is pressed (focus stays on the trigger), and when the browser window loses focus (for example after clicking a trigger that opens a link in a new tab). Showing on focus never moves or traps focus.

#### Customization

Pass a `class` to override the default background, text color, or width. Use `arrow={false}` to hide the pointing arrow when the tooltip should read as a flat label:

```heex
<.tooltip
  value="Draft saved"
  class="bg-success text-on-success"
  arrow={false}
>
  <.badge>Draft</.badge>
</.tooltip>
```

#### Animation

The tooltip fades in and out. Change the speed with a `duration-*` class, turn the animation off with `duration-0`, and change the effect with `data-closed:` classes, which set how it looks while closed:

```heex
<.tooltip value="Copy link" class="duration-0">...</.tooltip>
<.tooltip value="Copy link" class="data-closed:scale-90">...</.tooltip>
```

The last one also grows as it opens. See the [Animation guide](animation.html) for easing and more effects.

#### Examples

Icon buttons with tooltip labels:

```heex
<div class="flex gap-2">
  <.tooltip value="Share">
    <.button variant="ghost"><.icon name="hero-share" /></.button>
  </.tooltip>
  <.tooltip value="Add to favorites">
    <.button variant="ghost"><.icon name="hero-star" /></.button>
  </.tooltip>
  <.tooltip value="More actions">
    <.button variant="ghost"><.icon name="hero-ellipsis-horizontal" /></.button>
  </.tooltip>
</div>
```

Inline help on a form field via the input's `:inner_suffix` slot:

```heex
<.input type="text" name="api_key" label="API Key">
  <:inner_suffix>
    <.tooltip value="Your API key can be found in the developer settings">
      <.icon name="hero-question-mark-circle" class="text-foreground-softer" />
    </.tooltip>
  </:inner_suffix>
</.input>
```

Hover preview for a user link:

```heex
<.tooltip class="max-w-xs">
  <.link navigate={~p"/users/#{user.id}"}>
    {user.name}
  </.link>
  <:content>
    <div class="space-y-1">
      <p class="font-medium">{user.name}</p>
      <p class="text-sm text-foreground-softer">{user.title}</p>
      <p class="text-sm text-foreground-softer">{user.department}</p>
    </div>
  </:content>
</.tooltip>
```

Truncated cell label that expands on hover, using a single shared tooltip targeted at the cell:

```heex
<td id={"cell-#{row.id}"} class="truncate max-w-[12ch]">
  {row.long_label}
</td>

<.tooltip value={row.long_label} target={"#cell-#{row.id}"}>
  <span></span>
</.tooltip>
```

Status badge with an explanatory tooltip and no arrow for a flat look:

```heex
<.tooltip
  value="This account has not been verified yet"
  placement="right"
  arrow={false}
>
  <.badge color="warning">Unverified</.badge>
</.tooltip>
```


#### Component reference

##### `<.tooltip>`

Renders a tooltip that appears next to its trigger on hover or keyboard focus.

Wraps the trigger element passed via the inner block (or a separately rendered element referenced by `target`) and shows the floating tooltip after a short delay. Tooltip content comes from either the `value` attribute (one-line text) or the `:content` slot (rich content); when both are provided, `value` wins.

#### Attributes

- `id` (`:string`) - Identifier for the tooltip wrapper. Auto-generated when omitted — but the generated value is new on every render, so a tooltip inside markup LiveView re-renders is rebuilt on every patch. Pass a stable `id` anywhere the surrounding markup is dynamic.
- `value` (`:string`) - Plain text content displayed inside the tooltip. The shortest path for one-line labels. For markup, links, images, or any HTML structure, use the `:content` slot instead. When both are provided, `value` is rendered and `:content` is ignored.
  Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged onto the floating tooltip element. Stacked on top of the base background, padding, and shadow styles, so utilities passed here win. Use this to cap the width with `max-w-*`, swap the background color, or change the text color.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `arrow` (`:boolean`) - Renders a small triangular arrow on the tooltip pointing at the trigger. Set to `false` for a flat label without the pointing tail; useful when the tooltip is offset away from the trigger or styled as a chip rather than a callout.
  Defaults to `true`.
- `placement` (`:string`) - Preferred side of the trigger to place the tooltip on. The tooltip flips to the opposite side when the preferred side does not fit, and shifts along the trigger to stay inside the viewport.
    - `top`: Above the trigger. Default; works for most contexts.
    - `bottom`: Below the trigger. Use when the trigger sits near the top of the viewport (toolbars, top nav) where a tail pointing up reads more naturally.
    - `left`: To the left of the trigger. Use for triggers on the right edge of a row, or where a vertical tooltip should not cover content above or below.
    - `right`: To the right of the trigger. Use for triggers in a sidebar or on the left edge of a row, so the tooltip expands into the main content area.
  Defaults to `"top"`. Must be one of `"bottom"`, `"left"`, `"top"`, or `"right"`.
- `delay` (`:integer`) - Delay in milliseconds before the tooltip appears on hover. Prevents brief cursor sweeps over a row of triggers from flashing tooltips on each one. After the first tooltip on the page becomes visible, subsequent tooltips open instantly until 500ms passes with no visible tooltip (a "warmup" effect that makes scanning a toolbar feel responsive). Set to `0` to opt out of the delay entirely.
  Defaults to `200`.
- `target` (`:string`) - CSS selector pointing at an external trigger element. When set, the tooltip listens for hover and focus on that element instead of the inner block, positions itself relative to it, and renders the inner block as a placeholder. Use when the trigger cannot be a direct child of the tooltip wrapper (third-party components, complex layouts) or when several markup positions need to share one tooltip definition. The selector is resolved once on mount, so the target must already be in the DOM when the tooltip mounts.
  Defaults to `nil`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the tooltip finishes opening (after the enter animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the tooltip finishes closing (after the leave animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.

#### Slots

- `inner_block` (required) - The trigger element. The first child of the slot is treated as the trigger; hovering or focusing it shows the tooltip, which positions itself relative to that element. When `target` is set, the inner block is still required by the component signature; pass an empty `<span></span>` since the external element referenced by `target` becomes the effective trigger.
- `content` - Rich tooltip content. Used only when `value` is not set. Accepts arbitrary HEEx, including images, links, and layout. Wrap with a width-constraining class on the `<.tooltip>` itself (`class="max-w-xs"`) when the content is long.

## Examples: tooltip

Source: https://fluxonui.com/components/tooltip

Hover- and focus-triggered hint with placement, delay, and rich-content options.

#### Basic

```heex
<.tooltip value="Share">
  <.button variant="ghost" size="icon-md">
    <.icon name="hero-share" class="icon" />
  </.button>
</.tooltip>

<.tooltip value="Favorite">
  <.button variant="ghost" size="icon-md">
    <.icon name="hero-star" class="icon" />
  </.button>
</.tooltip>

<.tooltip value="Download">
  <.button variant="ghost" size="icon-md">
    <.icon name="hero-arrow-down-tray" class="icon" />
  </.button>
</.tooltip>
```

#### Placement

Set the preferred side with `placement`. The tooltip flips and shifts when there is not enough room.

```heex
<.tooltip value="Top" placement="top">
  <.button variant="ghost">Top</.button>
</.tooltip>

<.tooltip value="Right" placement="right">
  <.button variant="ghost">Right</.button>
</.tooltip>

<.tooltip value="Bottom" placement="bottom">
  <.button variant="ghost">Bottom</.button>
</.tooltip>

<.tooltip value="Left" placement="left">
  <.button variant="ghost">Left</.button>
</.tooltip>
```

#### Hover delay

Set the hover delay in ms with `delay`; `delay={0}` shows instantly. Once one tooltip opens, neighbors skip the delay for a short warmup window.

```heex
<.tooltip value="Instant" delay={0}>
  <.button variant="ghost">Instant</.button>
</.tooltip>

<.tooltip value="Quick" delay={150}>
  <.button variant="ghost">Quick (150ms)</.button>
</.tooltip>

<.tooltip value="Patient" delay={600}>
  <.button variant="ghost">Patient (600ms)</.button>
</.tooltip>
```

#### Relative timestamp

Show a relative time inline and reveal the full date on hover.

```heex
<div class="text-sm">
  Edited
  <.tooltip value="May 2, 2026 at 14:32 UTC">
    <time class="underline decoration-dotted underline-offset-4 cursor-default">
      5 minutes ago
    </time>
  </.tooltip>
  by Maya.
</div>
```

#### Status indicator

Wrap a colored dot in a tooltip so hovering explains what the color means.

```heex
<.tooltip value="Online">
  <span class="size-2.5 rounded-full bg-green-500 inline-block"></span>
</.tooltip>

<.tooltip value="Away for 12 minutes">
  <span class="size-2.5 rounded-full bg-amber-500 inline-block"></span>
</.tooltip>

<.tooltip value="Do not disturb">
  <span class="size-2.5 rounded-full bg-red-500 inline-block"></span>
</.tooltip>

<.tooltip value="Offline">
  <span class="size-2.5 rounded-full bg-zinc-400 inline-block"></span>
</.tooltip>
```

#### Custom colors

Classes passed via `class` stack on the defaults, so background, text color, padding, and shape can all be overridden.

```heex
<.tooltip value="Share" class="bg-blue-600 text-white">
  <.button variant="ghost" size="icon-md">
    <.icon name="hero-share" class="icon" />
  </.button>
</.tooltip>

<.tooltip value="Favorite" class="rounded-full px-4 bg-purple-600 text-white">
  <.button variant="ghost" size="icon-md">
    <.icon name="hero-star" class="icon" />
  </.button>
</.tooltip>

<.tooltip value="Download" class="bg-green-600 text-white font-medium text-xs">
  <.button variant="ghost" size="icon-md">
    <.icon name="hero-arrow-down-tray" class="icon" />
  </.button>
</.tooltip>
```

#### Rich content

Skip `value` and use the `:content` slot for multi-line copy, headings, or any HEEx markup. Cap the width with `class="max-w-*"`.

```heex
<.tooltip class="max-w-[280px] p-3">
  <:content>
    <h4 class="font-semibold mb-1">Setup integration</h4>
    <p class="text-sm text-zinc-200">
      Connect your account to a third-party service to sync data automatically.
    </p>
  </:content>

  <.button variant="ghost">Hover for details</.button>
</.tooltip>
```

#### Image preview

The `:content` slot accepts images. The cursor can move onto the tooltip without dismissing it, so previews stay readable.

```heex
<.tooltip class="p-1.5 max-w-[260px]">
  <:content>
    <img src={~p"/images/tooltip-image-1.png"} class="rounded-md w-full" />
    <div class="p-1 pt-2">
      <h4 class="font-medium mb-1 mt-2">Wireframe UI</h4>
      <p class="text-sm text-zinc-300">
        A visual guide for app layouts, showcasing key elements before the final design.
      </p>
    </div>
  </:content>

  <.button variant="ghost">Preview</.button>
</.tooltip>
```

#### User profile

Hover an avatar or mention to surface a profile card with status and details.

```heex
<.tooltip class="p-0 max-w-[260px] overflow-hidden">
  <:content>
    <div class="p-3.5 flex items-center gap-3">
      <div class="relative shrink-0">
        <img src={~p"/images/human-avatar-01.png"} class="size-11 rounded-full" />
        <span class="absolute bottom-0 right-0 size-2.5 rounded-full bg-emerald-500 ring-2 ring-tooltip"></span>
      </div>
      <div class="min-w-0">
        <p class="font-medium leading-tight truncate">Maya Hernandez</p>
        <p class="text-xs text-zinc-300 leading-tight mt-1 truncate">Senior Designer</p>
      </div>
    </div>
    <div class="border-t border-white/10 px-3.5 py-2 text-xs text-zinc-300 flex items-center justify-between">
      <span>Active now</span>
      <span>Berlin Â· 3:42 PM</span>
    </div>
  </:content>

  <button type="button" class="rounded-full">
    <img src={~p"/images/human-avatar-01.png"} class="size-9 rounded-full" />
  </button>
</.tooltip>
```

#### Keyboard shortcut

Pair an action label with its shortcut by composing the `:content` slot with a styled `kbd`.

```heex
<.tooltip>
  <:content>
    <div class="flex items-center gap-2">
      <span>Bold</span>
      <kbd class="px-1.5 py-0.5 rounded text-xs bg-white/15 font-mono">âB</kbd>
    </div>
  </:content>

  <.button variant="ghost" size="icon-md">
    <.icon name="hero-bold" class="icon" />
  </.button>
</.tooltip>

<.tooltip>
  <:content>
    <div class="flex items-center gap-2">
      <span>Italic</span>
      <kbd class="px-1.5 py-0.5 rounded text-xs bg-white/15 font-mono">âI</kbd>
    </div>
  </:content>

  <.button variant="ghost" size="icon-md">
    <.icon name="hero-italic" class="icon" />
  </.button>
</.tooltip>

<.tooltip>
  <:content>
    <div class="flex items-center gap-2">
      <span>Underline</span>
      <kbd class="px-1.5 py-0.5 rounded text-xs bg-white/15 font-mono">âU</kbd>
    </div>
  </:content>

  <.button variant="ghost" size="icon-md">
    <.icon name="hero-underline" class="icon" />
  </.button>
</.tooltip>
```

#### External trigger

Point `target` at a CSS selector when the trigger can't be a direct child. The tooltip listens for hover and focus on the matched element.

```heex
<button id="external-trigger" type="button" class="underline">
  Hover this external element
</button>

<.tooltip value="Targeting an element by selector" target="#external-trigger">
  <span></span>
</.tooltip>
```

#### Form field help

Place a tooltip inside an input's `:inner_suffix` slot to attach contextual help without crowding the label.

```heex
<.input type="text" name="api_key" label="API Key" value="">
  <:inner_suffix>
    <.tooltip
      value="Your API key can be found in the developer settings"
      placement="top"
    >
      <.icon name="hero-question-mark-circle" class="icon text-foreground-softer" />
    </.tooltip>
  </:inner_suffix>
</.input>
```

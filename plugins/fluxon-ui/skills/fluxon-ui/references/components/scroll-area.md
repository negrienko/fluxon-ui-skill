# Fluxon.Components.ScrollArea

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.scroll_area>`.

**Contents**

- API
- Examples: scroll-area

## API

Source: https://docs.fluxonui.com/Fluxon.Components.ScrollArea.html

A wrapper that augments native scrolling with a custom, themeable scrollbar so containers look consistent across browsers and operating systems while keeping native scroll behavior intact.

Native scrollbars vary widely: macOS overlays them, Windows reserves space, Linux ships several styles, and mobile browsers hide them altogether. `scroll_area/1` gives the same look everywhere by hiding the native scrollbar (only on fine-pointer devices) and rendering a thin overlay scrollbar driven by the same scroll position. Wheel, trackpad, keyboard, and touch input all continue to work the same as in any plain `overflow: auto` container, including momentum and rubber-banding on touch devices.

On coarse-pointer devices (phones and tablets) the custom scrollbar is suppressed and the OS scrollbar is shown instead. Touch users do not interact with scrollbar tracks, and the native overlay scrollbars used by iOS and Android already match what users expect.

###### When to reach for `scroll_area`

Use `scroll_area/1` for any container with `overflow: auto` where the default browser scrollbar would visually clash with the design: sidebars built with [`Fluxon.Components.Navlist`](Fluxon.Components.Navlist.html), [`Fluxon.Components.Dropdown`](Fluxon.Components.Dropdown.html) menus, [`Fluxon.Components.Modal`](Fluxon.Components.Modal.html) bodies, long [`Fluxon.Components.Popover`](Fluxon.Components.Popover.html) panels, or [`Fluxon.Components.Table`](Fluxon.Components.Table.html) containers. For very large lists where you also need windowing or infinite scroll, pair it with a virtualization layer at the application level.

#### Usage

Constrain the height (or width, for horizontal scrolling) and pass any content as the inner block. The component decides per axis whether the content overflows and shows the matching scrollbar:

```heex
<.scroll_area class="h-72 w-72 rounded-base border border-base">
  <div class="p-4 space-y-2">
    <p :for={item <- @items}>{item.title}</p>
  </div>
</.scroll_area>
```

Horizontal scrolling works the same way once the inner content is wider than the viewport. The internal content wrapper uses `display: table; min-width: 100%` so descendants take their intrinsic width and trigger horizontal overflow when needed:

```heex
<.scroll_area class="w-96 rounded-base border border-base">
  <div class="flex gap-3 p-3">
    <div :for={card <- @cards} class="w-48 shrink-0 rounded-base border border-base p-3">
      {card.title}
    </div>
  </div>
</.scroll_area>
```

That wrapper also lets any one child widen all the content: a long URL or a wide table pushes everything sideways instead of wrapping. For content that should wrap to the viewport's width, like chat messages or truncated list rows, make the wrapper a block with `content_class`:

```heex
<.scroll_area id="messages" class="h-96" content_class="block">
  <p :for={message <- @messages} class="wrap-break-word">{message.text}</p>
</.scroll_area>
```

#### Interaction

Every native scroll gesture keeps working: wheel, trackpad, and touch scroll the viewport directly, and the overlay thumb follows along. On top of that, the custom scrollbar supports the same pointer gestures as a native one:

- Dragging a thumb scrolls the viewport proportionally, tracking the cursor from where the drag started so the content does not jump if it also moves for another reason mid-drag.
- Clicking an empty part of a track jumps the viewport so the clicked position is centered.
- Rolling the wheel while the pointer sits over a track forwards the scroll to the viewport, so the bar never blocks scrolling.

Only user-driven scrolling reveals the bars. Programmatic scrolling from application code (`scrollIntoView`, setting `scrollTop`, an anchor jump) is detected and excluded, so calling `scrollTo` from a LiveView hook or `JS.dispatch` does not flash the scrollbar.

When the viewport content overflows, the viewport becomes a keyboard tab stop that responds to the arrow keys, `PageUp`/`PageDown`, `Home`, and `End`. This is on by default and controlled per instance with `keyboard_scrolling`. See its attribute documentation for when to turn it off.

#### Visibility Modes

The `type` attribute controls when the custom scrollbar is visible. Pick the mode that matches the surface: persistent surfaces benefit from `auto` so users always see scrollability, while ephemeral surfaces like dropdowns work better with `hover` or `scroll` to stay visually quiet.

| Value | Behavior |
| --- | --- |
| `hover` | Default. Scrollbars fade in while the pointer is over the area or while scrolling, and fade out after `scroll_hide_delay`. Best for most content. |
| `scroll` | Scrollbars appear only during scrolling and stay for `scroll_hide_delay` after the last scroll event. Use when even a hovered scrollbar would feel noisy. |
| `always` | Scrollbars are always visible regardless of overflow. Use sparingly; `auto` is usually a better default for "persistent" feel. |
| `auto` | Scrollbars are visible whenever the corresponding axis overflows, and hidden when it does not. Closest to native browser behavior with custom styling. |

```heex
<.scroll_area class="h-72 w-72" type="auto">
  <div class="p-4">{@long_text}</div>
</.scroll_area>
```

Tune how long scrollbars linger after a scroll burst with `scroll_hide_delay` (only meaningful for `hover` and `scroll`). The default of 600ms balances "still there if I want to grab it" with "out of the way once I am reading".

```heex
<.scroll_area class="h-72" type="scroll" scroll_hide_delay={300}>
  <ul class="p-2">
    <li :for={item <- @items}>{item.title}</li>
  </ul>
</.scroll_area>
```

#### Styling

The component exposes `data-*` state on the root and on each scrollbar so you can theme every state with Tailwind variants instead of conditional classes:

| Attribute | On | Meaning |
| --- | --- | --- |
| `data-overflow-x` / `-y` | root | Set when the matching axis has scrollable overflow. |
| `data-overflow-x-start` / `-end`, `data-overflow-y-start` / `-end` | root | Set when the user has scrolled away from the matching edge. Useful for fade masks at the edge that should appear only once content is hidden behind it. |
| `data-hovering` | root, scrollbar | Pointer is currently over the scroll area. |
| `data-scrolling` | root | A user-driven scroll is in progress (cleared after `scroll_hide_delay`). Programmatic scrolls are excluded so app-level `scrollTo` does not flash the bars. |
| `data-orientation` | scrollbar | `vertical` or `horizontal`. |
| `data-state` | scrollbar | `visible` or `hidden`, driven by the active `type`. |

The component also writes a few CSS custom properties so you can build mask gradients and scrollbar-aware layouts without re-implementing the math:

| Variable | On | Meaning |
| --- | --- | --- |
| `--scroll-area-thumb-height` / `--scroll-area-thumb-width` | scrollbar | Pixel size of the corresponding thumb after the latest measurement. |
| `--scroll-area-overflow-y-start` / `-end`, `--scroll-area-overflow-x-start` / `-end` | viewport | Pixels scrolled away from the matching edge. Pair with `mask-image` for progressive edge fades. |

The overflow variables change on every scroll frame, so they stop at the viewport: content inside the scroll area does not see them, which keeps scrolling smooth however much it holds. To read one from the content, let it through with `content_class`, such as `content_class="[--scroll-area-overflow-y-start:inherit]"`. Every element inside is then restyled while scrolling, so do this only when the content is small.

The internal scrollbar tracks and thumbs are styled with the same `bg-base`, `bg-foreground-*`, and rounded-corner tokens used elsewhere in the library. Separate class hooks let you override the look on a single instance:

| Attribute | Targets |
| --- | --- |
| `class` | Root container (size, border, surface). |
| `viewport_class` | Scrolling viewport (inner padding that should scroll with content). |
| `content_class` | Content wrapper inside the viewport (`block` to wrap content to its width). |
| `scrollbar_class` | Both scrollbar tracks (track width, padding, color). |
| `thumb_class` | Both thumbs (color, rounding, hover/active states). |

```heex
<.scroll_area
  class="h-72 w-72 rounded-base border border-base bg-surface"
  viewport_class="p-4"
  scrollbar_class="data-[orientation=vertical]:w-2"
  thumb_class="bg-primary/40 hover:bg-primary"
  type="auto"
>
  {@content}
</.scroll_area>
```

The thumb's along-scroll size (height for vertical, width for horizontal) is computed at runtime from the viewport-to-content ratio, so it cannot be set via class. Use `scrollbar_class` to resize the perpendicular axis (track width on a vertical bar, track height on a horizontal one).

#### Touch Devices

On coarse-pointer environments the custom scrollbar markup is left in the DOM but is suppressed via media queries, and the native scrollbar is shown instead. This keeps the component out of the user's way on touch and lets the OS handle momentum, rubber-banding, and edge fades the way users expect. No JavaScript runs to style the scrollbar in this mode.

#### Examples

Sidebar navigation that stays inside the viewport and scrolls when items overflow:

```heex
<aside class="flex h-screen w-64 flex-col border-r border-base">
  <div class="p-4 font-semibold">Workspace</div>
  <.scroll_area class="flex-1" type="hover">
    <.navlist>
      <.navlist_item :for={item <- @nav}>{item.label}</.navlist_item>
    </.navlist>
  </.scroll_area>
</aside>
```

Long-form modal body that scrolls inside a fixed-height surface:

```heex
<.modal id="terms">
  <:title>Terms of service</:title>
  <.scroll_area class="h-[60vh]" type="auto">
    <div class="prose p-6">{@terms_html}</div>
  </.scroll_area>
</.modal>
```

Horizontal card carousel inside a card section:

```heex
<section class="rounded-base border border-base">
  <h3 class="border-b border-base p-3 font-medium">Recently viewed</h3>
  <.scroll_area type="scroll" scroll_hide_delay={400}>
    <div class="flex gap-3 p-3">
      <article :for={item <- @recent} class="w-56 shrink-0 rounded-base border border-base p-3">
        <h4 class="font-medium">{item.title}</h4>
        <p class="mt-1 text-foreground-softer text-sm">{item.subtitle}</p>
      </article>
    </div>
  </.scroll_area>
</section>
```


#### Component reference

##### `<.scroll_area>`

Renders a scroll area: a sized container whose inner content scrolls with a custom, themeable scrollbar instead of the browser's native one on fine-pointer devices.

Set the height (or width) on `class` so the viewport has a constraint to scroll against; without one the content simply expands and there is nothing to scroll. The component decides per axis whether to show a scrollbar based on actual overflow.

#### Attributes

- `id` (`:string`) - Identifier for the scroll area root. Auto-generated when omitted. The JavaScript controller scopes its DOM queries to this element, so nesting scroll areas inside one another works without cross-talk.
  Pass one whenever the content can change while the page is open. A generated id is new on every render, so each LiveView update replaces the whole scroll area: the scroll position jumps back to the top and hooks inside it mount again.
- `class` (`:any`) - Additional CSS classes merged onto the root element. This is where you set the size of the scroll area (`h-*`, `w-*`, `max-h-*`) and any visual chrome like borders, rounding, or background.
  Defaults to `nil`.
- `viewport_class` (`:any`) - Additional CSS classes merged onto the scrolling viewport element. Use this for inner padding (`p-*`) so the padding scrolls with the content, instead of sitting outside on the root.
  Defaults to `nil`.
- `content_class` (`:any`) - Additional CSS classes merged onto the content wrapper inside the viewport. The wrapper is a `table` so wide content scrolls sideways; `block` makes it as wide as the viewport instead, so text wraps, rows truncate, and only a child with its own overflow scrolls sideways.
  Defaults to `nil`.
- `scrollbar_class` (`:any`) - Additional CSS classes merged onto each scrollbar track (both vertical and horizontal). Use this to widen or narrow the track (`w-2`, `h-2`), recolor it, or add padding around the thumb. The default track is 6px wide with a 2px inset.
  Defaults to `nil`.
- `thumb_class` (`:any`) - Additional CSS classes merged onto each scrollbar thumb (both axes). Use this to recolor the thumb, change its rounding, or alter its hover and active states. The thumb's along-scroll size is computed from content/viewport ratios at runtime and cannot be overridden via class.
  Defaults to `nil`.
- `type` (`:string`) - Controls when the custom scrollbar is visible. Defaults to `"hover"`.
    - `hover`: fades in while the pointer is over the area or while scrolling, then fades out after `scroll_hide_delay`. Best default for most content.
    - `scroll`: appears only during scrolling and lingers for `scroll_hide_delay` afterward. Use on quiet, ephemeral surfaces like dropdowns where even a hovered bar feels noisy.
    - `always`: permanently visible regardless of overflow, filling the track as a flat bar when there is nothing to scroll. Use sparingly; `auto` usually gives a better persistent feel.
    - `auto`: visible whenever the matching axis overflows and hidden when it does not, closest to native browser scrollbars with custom styling.
  Defaults to `"hover"`. Must be one of `"hover"`, `"scroll"`, `"always"`, or `"auto"`.
- `scroll_hide_delay` (`:integer`) - Milliseconds the scrollbar lingers after the last scroll event before fading out. Only meaningful for `type="hover"` and `type="scroll"`.
  Defaults to `600`.
- `keyboard_scrolling` (`:boolean`) - Whether the viewport receives `tabindex="0"` when its content overflows, making it a tab stop that responds to arrow keys, `PageUp`/`PageDown`, `Home`, and `End`. Defaults to `true` so keyboard users can scroll content that has no other focusable children. Set to `false` for scroll areas whose contents are already keyboard-reachable (sidebars full of links, code blocks that scroll horizontally without interactive content) so the viewport does not introduce an extra, redundant tab stop.
  Defaults to `true`.
- Global attributes are accepted. Additional HTML attributes forwarded to the root element.

#### Slots

- `inner_block` (required) - Content rendered inside the scrolling viewport.

## Examples: scroll-area

Source: https://fluxonui.com/components/scroll-area

Themable scrollbar overlay with consistent appearance across browsers, falling back to native scrolling on touch devices.

#### Basic

```heex
<.scroll_area class="h-80 w-72 rounded-base border border-base" viewport_class="p-4">
  <ol class="space-y-4">
    <li :for={entry <- @changelog} class="flex flex-col gap-1">
      <div class="flex items-center justify-between">
        <span class="font-mono text-xs text-foreground">v{entry.version}</span>
        <span class="text-xs text-foreground-softer">{entry.date}</span>
      </div>
      <p class="text-sm text-foreground">{entry.title}</p>
    </li>
  </ol>
</.scroll_area>
```

#### Horizontal scroll

When inner content is wider than the viewport, a horizontal scrollbar appears at the bottom edge.

```heex
<.scroll_area class="w-full max-w-md rounded-base border border-base">
  <div class="flex gap-3 p-3">
    <article :for={tpl <- @templates} class="w-44 shrink-0 rounded-base border border-base p-3">
      <div class="flex size-9 items-center justify-center rounded-md bg-sunken text-foreground-softer">
        <.icon name={tpl.icon} class="size-5" />
      </div>
      <h4 class="mt-3 text-sm font-medium">{tpl.name}</h4>
      <p class="text-xs text-foreground-softer">{tpl.meta}</p>
    </article>
  </div>
</.scroll_area>
```

#### Both axes

When content overflows on both axes, both scrollbars appear and the corner gap is painted so the tracks do not overlap.

```heex
<.scroll_area class="h-64 w-72 rounded-base border border-base" viewport_class="p-3">
  <div class="grid grid-cols-12 gap-1.5 w-[600px]">
    <button
      :for={n <- @cells}
      class="aspect-square rounded-sm border border-base bg-base text-[10px] font-mono text-foreground-softer hover:border-primary/40 hover:bg-primary/5"
    >
      {n}
    </button>
  </div>
</.scroll_area>
```

#### Wrapping content

The content wrapper grows to fit its widest child so wide layouts can scroll sideways, but that also lets one long URL widen every message. Set `content_class="block"` to keep it at the viewport's width so text wraps. Give the scroll area an `id` if its content changes, or it jumps back to the top on every update.

```heex
<.scroll_area
  id="messages"
  class="h-64 w-72 rounded-base border border-base"
  viewport_class="p-3"
  content_class="block"
>
  <div class="space-y-2">
    <p
      :for={message <- @messages}
      class="w-fit max-w-full rounded-base bg-sunken px-3 py-2 text-sm wrap-break-word"
    >
      {message.text}
    </p>
  </div>
</.scroll_area>
```

#### Visibility modes

`type` controls when the custom scrollbar is visible: `hover` (default) shows it on pointer enter and during scroll, `scroll` shows it only while scrolling, `always` keeps it permanently visible, and `auto` mirrors native behavior.

```heex
<.scroll_area type="hover" class="h-48">...</.scroll_area>
<.scroll_area type="scroll" class="h-48">...</.scroll_area>
<.scroll_area type="always" class="h-48">...</.scroll_area>
<.scroll_area type="auto" class="h-48">...</.scroll_area>
```

#### Scroll hide delay

`scroll_hide_delay` sets how long the scrollbar lingers after the last scroll event (milliseconds). Only meaningful for `hover` and `scroll`. Scroll the two panels and notice how long the bar stays after each flick.

```heex
<.scroll_area type="scroll" scroll_hide_delay={300}>...</.scroll_area>
<.scroll_area type="scroll" scroll_hide_delay={2000}>...</.scroll_area>
```

#### Custom scrollbar styling

`scrollbar_class` resizes or recolors the track; `thumb_class` targets the thumb. The thumb's along-scroll size is computed at runtime from the content ratio and cannot be set through classes.

```heex
<.scroll_area
  class="h-80 rounded-base border border-base"
  viewport_class="p-4"
  scrollbar_class="data-[orientation=vertical]:w-2.5 data-[orientation=vertical]:p-0.5"
  thumb_class="bg-primary rounded-full"
  type="always"
>
  ...
</.scroll_area>
```

#### Edge fade

The root carries `data-overflow-y-start` and `data-overflow-y-end` while content is hidden behind the top or bottom edge. Pair them with `::before` / `::after` gradients for a clean mask.

```heex
<.scroll_area
  class="h-80 rounded-base border border-base
         before:pointer-events-none before:absolute before:inset-x-0 before:top-0 before:h-10
         before:bg-gradient-to-b before:from-base before:to-transparent
         before:opacity-0 data-[overflow-y-start]:before:opacity-100 before:transition-opacity
         after:pointer-events-none after:absolute after:inset-x-0 after:bottom-0 after:h-10
         after:bg-gradient-to-t after:from-base after:to-transparent
         after:opacity-0 data-[overflow-y-end]:after:opacity-100 after:transition-opacity"
  viewport_class="p-5"
>
  ...
</.scroll_area>
```

#### Sidebar navigation

Wrap a navlist in a flex-fill scroll area so the workspace header and footer stay pinned while the items scroll.

```heex
<aside class="flex h-screen w-64 flex-col border-r border-base">
  <div class="border-b border-base p-3">...workspace header...</div>

  <.scroll_area class="flex-1" viewport_class="px-4 py-3">
    <.navlist heading="Workspace">
      <.navlink :for={item <- @primary} navigate={item.path} active={item.active}>
        <.icon name={item.icon} class="size-5" /> {item.label}
      </.navlink>
    </.navlist>

    <.navlist heading="Projects">
      <.navlink :for={p <- @projects} navigate={p.path}>
        <.icon name="hero-folder" class="size-5" /> {p.name}
      </.navlink>
    </.navlist>
  </.scroll_area>

  <div class="border-t border-base p-3">...account footer...</div>
</aside>
```

#### Modal body

Constrain a modal body with `scroll_area` so a long form, terms text, or settings panel scrolls inside the dialog without pushing the chrome offscreen.

```heex
<.button phx-click={Fluxon.open_dialog("terms")}>Open terms</.button>

<.modal id="terms" class="w-full max-w-md p-0">
  <div class="border-b border-base px-5 py-4">
    <h3 class="text-base font-semibold">Terms of service</h3>
    <p class="mt-0.5 text-xs text-foreground-softer">Last updated May 8, 2026</p>
  </div>

  <.scroll_area class="h-[60vh]" viewport_class="px-5 py-5 space-y-7" type="auto">
    <section :for={section <- @sections} class="space-y-2">
      <h4 class="text-sm font-semibold">{section.title}</h4>
      <p class="text-sm text-foreground-soft leading-relaxed">{section.body}</p>
    </section>
  </.scroll_area>

  <div class="flex justify-end gap-2 border-t border-base px-5 py-3">
    <.button variant="ghost" phx-click={Fluxon.close_dialog("terms")}>Decline</.button>
    <.button phx-click={Fluxon.close_dialog("terms")}>I agree</.button>
  </div>
</.modal>
```

#### Card carousel

Horizontal scroll inside a card section. Pair with `type="scroll"` so the bar appears only while flicking through.

```heex
<section class="rounded-base border border-base">
  <div class="flex items-center justify-between border-b border-base px-3 py-2">
    <h3 class="text-sm font-medium">Recently viewed</h3>
    <div class="flex items-center gap-1">
      <.button size="icon-xs" variant="ghost" aria-label="Previous">
        <.icon name="hero-arrow-left" class="icon" />
      </.button>
      <.button size="icon-xs" variant="ghost" aria-label="Next">
        <.icon name="hero-arrow-right" class="icon" />
      </.button>
    </div>
  </div>

  <.scroll_area type="scroll" scroll_hide_delay={400}>
    <div class="flex gap-3 p-3">
      <article :for={item <- @items} class="w-44 shrink-0 rounded-base border border-base p-3">
        <div class={["mb-2 aspect-video rounded-sm", item.thumb]}></div>
        <h4 class="truncate text-sm font-medium">{item.title}</h4>
        <p class="mt-0.5 text-xs text-foreground-softer">{item.meta}</p>
      </article>
    </div>
  </.scroll_area>
</section>
```

#### Wide table

Wrap a wide data table to keep the layout from blowing out the page while preserving the column widths a dense table needs.

```heex
<.scroll_area class="rounded-base border border-base" viewport_class="px-3">
  <.table>
    <.table_head>
      <:col>Project</:col>
      <:col>Owner</:col>
      <:col>Region</:col>
      <:col>Plan</:col>
      <:col>Status</:col>
      <:col>Last deploy</:col>
    </.table_head>
    <.table_body>
      <.table_row :for={row <- @rows}>
        <:cell>{row.project}</:cell>
        <:cell>{row.owner}</:cell>
        <:cell>{row.region}</:cell>
        <:cell>{row.plan}</:cell>
        <:cell>
          <.badge color={row.status_color} variant="soft" size="xs">{row.status}</.badge>
        </:cell>
        <:cell>{row.last_deploy}</:cell>
      </.table_row>
    </.table_body>
  </.table>
</.scroll_area>
```

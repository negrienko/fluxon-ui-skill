# Fluxon.Components.Popover

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.popover>`.

**Contents**

- API
- Examples: popover

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Popover.html

A floating panel anchored to a trigger element that holds rich, interactive content.

Popover is the right choice when the floating content needs to be focusable, scrollable, or contain interactive elements like inputs, links, switches, or buttons. The panel positions itself relative to the trigger, flips and shifts to stay inside the viewport, animates in and out, and stays open while the user works inside it. It can be opened by click, hover, focus, or programmatic command.

###### Choosing between popover, tooltip, and dropdown

Reach for [`Fluxon.Components.Tooltip`](Fluxon.Components.Tooltip.html) when the floating content is a short, non-interactive hint that should disappear as soon as the cursor leaves. Reach for [`Fluxon.Components.Dropdown`](Fluxon.Components.Dropdown.html) when the content is a navigable menu of actions where arrow-key navigation, type-ahead, and roving focus matter. Reach for `popover` when the content is a self-contained panel of mixed interactive widgets that the user composes freely.

#### Usage

The simplest popover wraps a trigger and a `:content` slot. The first child of `<.popover>` is the trigger, and clicking it toggles the panel:

```heex
<.popover>
  <.button>Open</.button>

  <:content>
    <p class="text-sm">Anchored content here.</p>
  </:content>
</.popover>
```

Pass `open_on_hover` for a reveal-on-hover bubble, or `open_on_focus` to attach the panel to an input or other focusable trigger:

```heex
<.popover open_on_hover>
  <.icon name="hero-information-circle" class="text-foreground-softer" />

  <:content>
    <p class="text-sm">The invoice will be generated at the end of the month.</p>
  </:content>
</.popover>
```

#### Trigger Modes

The active trigger mode is inferred from the combination of attributes passed. Each mode controls when the panel opens, when it closes, and which interactions toggle it.

| Mode | When it activates | Best for |
| --- | --- | --- |
| Click | Default. Active when neither `open_on_focus` nor `target` is set. | Settings menus, filter panels, action triggers. |
| Hover | `open_on_hover` is set. Suppressed on touch devices. | Information bubbles, link previews, contextual hints with rich content. |
| Focus | `open_on_focus` is set. Click toggling is disabled in this mode. | Inputs that show suggestions, search fields, form helpers tied to focus. |
| Programmatic | `target` is set, or any popover controlled via [`Fluxon.open_popover/1`](Fluxon.html#open_popover/1). | Multi-step flows, popovers anchored to elements outside the wrapper, server-driven open state. |

Hover mode keeps the panel open while the cursor is over it, so links and buttons inside remain reachable. A short grace period after `mouseleave` lets the cursor cross the gap between trigger and panel without the popover closing.

###### Hover behavior on touch devices

Hover mode is suppressed when Fluxon detects a mobile or touch device, since touch devices have no real hover state and the panel would either never open or get stuck open after the first tap. Click mode takes over automatically, so a popover with `open_on_hover` still opens on tap.

#### Placement

`placement` hints at the preferred side relative to the trigger. The popover flips to the opposite side when there is not enough space and shifts along the cross axis to stay inside the viewport.

| Placement | When to use |
| --- | --- |
| `top`, `bottom` | Above or below the trigger. Default sides for most popovers. |
| `left`, `right` | Beside the trigger. Use for triggers in dense rows or sidebars where vertical space is scarce. |
| `*-start` | Aligns the popover's leading edge with the trigger's leading edge. Use when the panel is wider than the trigger and should extend toward the end of the row. |
| `*-end` | Aligns the popover's trailing edge with the trigger's trailing edge. Common for buttons near the right edge of a toolbar so the panel does not overflow the viewport. |

```heex
<.popover placement="bottom-end" class="w-64">
  <.button>Filters</.button>
  <:content>
    ...
  </:content>
</.popover>
```

#### Dismissal and Focus

A popover closes when the user presses `Escape`, clicks outside the panel, or (in hover and focus modes) moves the cursor or focus away. `Escape` dismissal is suppressed in focus mode so the key leaves the input naturally instead of closing the panel while the user is still working in the field.

Focus is not trapped inside the panel. `Tab` moves through the interactive content in order, and tabbing past the last element continues on to the next element on the page, so keyboard users are never stuck inside the popover.

Outside-clicks close the popover in every mode. In target mode, clicking the external trigger element does not count as an outside-click, so a single button can both open and close the popover.

#### Examples

Settings menu opened on click:

```heex
<.popover placement="bottom-end" class="w-64">
  <.button variant="ghost">
    <.icon name="hero-cog-6-tooth" /> Settings
  </.button>

  <:content>
    <div class="space-y-4">
      <div class="flex items-center justify-between">
        <span class="text-sm font-medium">Dark Mode</span>
        <.switch name="dark_mode" checked />
      </div>

      <div class="flex items-center justify-between">
        <span class="text-sm font-medium">Notifications</span>
        <.switch name="notifications" />
      </div>

      <.button size="sm" class="w-full" phx-click="reset_preferences">
        <.icon name="hero-arrow-path" class="icon" /> Reset preferences
      </.button>
    </div>
  </:content>
</.popover>
```

Search field with focus-driven suggestions:

```heex
<.popover open_on_focus placement="bottom-start" class="w-80">
  <.input
    type="search"
    name="query"
    placeholder="Search users..."
    phx-debounce="300"
    phx-change="search"
  />

  <:content>
    <div :if={@loading} class="p-4 flex justify-center">
      <.loading />
    </div>

    <button
      :for={user <- @users}
      type="button"
      phx-click="select_user"
      phx-value-id={user.id}
      class="w-full text-left p-2 hover:bg-zinc-50"
    >
      <div class="font-medium">{user.name}</div>
      <div class="text-sm text-foreground-softer">{user.email}</div>
    </button>
  </:content>
</.popover>
```

Inline help on a form field via the input's `:inner_suffix` slot:

```heex
<.input name="api_key" label="API Key" value={@api_key} class="font-mono">
  <:inner_suffix>
    <.popover open_on_hover placement="right">
      <.icon name="hero-question-mark-circle" class="text-foreground-softer" />

      <:content>
        <div class="max-w-xs space-y-2">
          <p class="text-sm font-medium">About API keys</p>
          <p class="text-sm text-foreground-softer">
            Your API key is used to authenticate requests. Keep it secure and never share
            it publicly.
          </p>
          <.link class="text-sm text-blue-600 hover:underline" navigate={~p"/docs/api-keys"}>
            Learn more about API keys
          </.link>
        </div>
      </:content>
    </.popover>
  </:inner_suffix>
</.input>
```

Filter panel anchored to the right edge of a toolbar:

```heex
<.popover placement="bottom-end" class="w-64">
  <.button variant="ghost">
    <.icon name="hero-adjustments-horizontal" class="icon" /> Table settings
  </.button>

  <:content>
    <h3 class="font-medium">Sort & view</h3>

    <div class="flex items-center gap-2 text-sm mt-3">
      <.icon name="hero-arrows-up-down" class="text-zinc-700 size-4" /> Sort by
      <.select
        native
        name="sort_by"
        value="Name"
        options={["Name", "Date", "Size", "Type", "Modified"]}
        size="sm"
        class="ml-auto py-1 shadow-none"
      />
    </div>

    <.separator class="my-4" />

    <h3 class="font-medium">Columns</h3>

    <div :for={col <- ~w(Name Date Size Type Modified)} class="flex items-center justify-between mt-3">
      <.label for={String.downcase(col)} class="text-zinc-700">{col}</.label>
      <.switch name={String.downcase(col)} id={String.downcase(col)} checked />
    </div>
  </:content>
</.popover>
```

#### Programmatic Control

[`Fluxon.open_popover/1`](Fluxon.html#open_popover/1) and [`Fluxon.close_popover/1`](Fluxon.html#close_popover/1) build [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands that toggle a popover by id from any handler:

```heex
<.button phx-click={Fluxon.open_popover("settings-popover")}>Open settings</.button>

<.popover id="settings-popover" placement="bottom-end">
  <.button variant="ghost">
    <.icon name="hero-cog-6-tooth" /> Settings
  </.button>

  <:content>
    <div class="p-2 space-y-2">
      <.button size="sm" class="w-full justify-start" navigate={~p"/profile"}>
        <.icon name="hero-user" class="icon" /> Profile
      </.button>
      <.button size="sm" class="w-full justify-start" navigate={~p"/security"}>
        <.icon name="hero-key" class="icon" /> Security
      </.button>
    </div>
  </:content>
</.popover>
```

Programmatic commands override the current state regardless of how the popover was originally opened. A popover with `open_on_hover` can still be closed from a button inside it by piping [`Fluxon.close_popover/1`](Fluxon.html#close_popover/1) from `phx-click`:

```heex
<.popover id="tooltip-popover" open_on_hover>
  <.icon name="hero-information-circle" class="text-foreground-softer" />

  <:content>
    <p class="text-sm">Helpful information tooltip</p>
    <.button size="xs" phx-click={Fluxon.close_popover("tooltip-popover")}>
      Close
    </.button>
  </:content>
</.popover>
```

#### Server-Side Control

The popover can also be driven entirely from the server, mirroring the [`Fluxon.Components.Modal`](Fluxon.Components.Modal.html) API. Choose whichever of the approaches below fits the handler.

##### Declarative `open` attribute

Bind the popover's open state directly to a LiveView assign. Updating the assign opens or closes the popover with the enter/leave animation:

```heex
<.popover id="server-controlled" open={@show_popover} placement="bottom-end">
  <.button>Toggle</.button>

  <:content>
    <p>Content driven by the server.</p>
  </:content>
</.popover>
```

###### `open` is opt-in

Omit `open` (the default) for client-driven popovers; clicks, hover, focus, Escape, and outside-click all toggle local state without round-tripping the server. Set `open` only when the server actually needs to be authoritative. Rendering `data-open` on every re-render lets LiveView's DOM patcher overwrite client state any time an unrelated assign updates inside the panel.

##### Push events from a handler

[`Fluxon.open_popover/2`](Fluxon.html#open_popover/2) and [`Fluxon.close_popover/2`](Fluxon.html#close_popover/2) queue a `push_event` on the socket:

```elixir
def handle_event("show_help", _, socket) do
  {:noreply, Fluxon.open_popover(socket, "help-popover")}
end
```

##### `on_open` and `on_close` callbacks

Attach [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands that run after the popover finishes its enter or leave animation. Use these to sync server state when the user dismisses a popover via Escape, an outside-click, or hover-out:

```heex
<.popover
  id="filter-popover"
  open={@filters_open}
  on_close={JS.push("filters_dismissed")}
>
  <.button>Filters</.button>

  <:content>
    <!-- ... -->
  </:content>
</.popover>
```

#### External Target Positioning

The `target` attribute points at any element on the page via CSS selector. The popover positions itself relative to that element instead of its inner block, hover and focus interactions are disabled, and the panel becomes programmatic-only.

##### Multi-step workflows

Anchor several popovers to the same trigger to build a step-by-step flow:

```heex
<.button id="workflow-trigger" phx-click={Fluxon.open_popover("step-1")}>
  Start workflow
</.button>

<!-- Step 1: anchored to the button above -->
<.popover id="step-1" target="#workflow-trigger" placement="bottom">
  <:content>
    <div class="space-y-3 p-2">
      <p class="text-sm font-medium">Step 1: choose option</p>
      <div class="space-y-2">
        <.button
          size="sm"
          class="w-full justify-start"
          phx-click={Fluxon.close_popover("step-1") |> Fluxon.open_popover("step-2")}
        >
          Option A
        </.button>
        <.button
          size="sm"
          class="w-full justify-start"
          phx-click={Fluxon.close_popover("step-1") |> Fluxon.open_popover("step-2")}
        >
          Option B
        </.button>
      </div>
    </div>
  </:content>
</.popover>

<!-- Step 2: also anchored to the same button -->
<.popover id="step-2" target="#workflow-trigger" placement="bottom">
  <:content>
    <div class="space-y-3 p-2">
      <p class="text-sm font-medium">Step 2: confirm</p>
      <p class="text-sm text-foreground-softer">Ready to proceed?</p>
      <div class="flex gap-2">
        <.button size="sm" phx-click={Fluxon.close_popover("step-2")}>
          Finish
        </.button>
        <.button
          size="sm"
          variant="ghost"
          phx-click={Fluxon.close_popover("step-2") |> Fluxon.open_popover("step-1")}
        >
          Back
        </.button>
      </div>
    </div>
  </:content>
</.popover>
```

##### Remote anchors

Position a popover relative to a layout element while keeping the trigger elsewhere on the page:

```heex
<.button phx-click={Fluxon.open_popover("remote-menu")}>
  Show menu
</.button>

<div id="menu-anchor" class="some-layout-element">
  Content here...
</div>

<.popover id="remote-menu" target="#menu-anchor" placement="right-start">
  <:content>
    <div class="p-2">Menu positioned relative to the anchor element.</div>
  </:content>
</.popover>
```

###### Target mode constraints

When `target` is set:

- The popover positions relative to the target element, not its own children.
- `open_on_hover` and `open_on_focus` are ignored.
- The popover opens and closes only via [`Fluxon.open_popover/1`](Fluxon.html#open_popover/1) and [`Fluxon.close_popover/1`](Fluxon.html#close_popover/1) (or their socket and `%JS{}` variants).
- The `:inner_block` slot becomes optional and can be omitted entirely.

#### Customization

Pass a `class` to the popover to override width, padding, or surface color on the panel:

```heex
<.popover class="w-80 p-6">
  <.button>Open</.button>
  <:content>...</:content>
</.popover>
```

The panel ships with fixed positioning, padding, rounded corners, a shadow, and a border drawn from Fluxon's surface tokens, so passing a single `class` is usually enough to fit a popover into a custom layout.

#### Animation

The popover fades in and out. Change the speed with a `duration-*` class, turn the animation off with `duration-0`, and change the effect with `data-closed:` classes, which set how it looks while closed:

```heex
<.popover class="duration-0">...</.popover>
<.popover class="origin-top data-closed:scale-90">...</.popover>
```

The last one also grows as it opens. See the [Animation guide](animation.html) for easing and more effects.


#### Component reference

##### `<.popover>`

Renders a floating panel anchored to a trigger element.

Use a popover when the panel needs to hold rich, focusable, or interactive content such as forms, menus, settings, or search suggestions. The panel positions itself relative to the trigger, flips and shifts to stay inside the viewport, and animates in and out. The active trigger mode (click, hover, focus, programmatic) is inferred from the attributes passed.

#### Attributes

- `id` (`:string`) - Identifier for the popover wrapper. Auto-generated when omitted. Required when controlling the popover programmatically via [`Fluxon.open_popover/1`](Fluxon.html#open_popover/1) and [`Fluxon.close_popover/1`](Fluxon.html#close_popover/1), when binding to a server assign through `open`, or whenever LiveView re-renders the popover (for example its content depends on an assign that changes) while it can be open.
  Without an explicit `id` the auto-generated one is regenerated on every render, so a patch that re-renders the popover hands its hook a new id, LiveView remounts the hook, and an open popover closes. A stable `id` lets LiveView patch it in place and keep it open.
- `target` (`:string`) - CSS selector pointing at an external element to use as the positioning anchor. When set, the popover positions itself relative to that element instead of its inner block, hover and focus interactions are disabled, and the panel becomes programmatic-only: opened and closed exclusively through [`Fluxon.open_popover/1`](Fluxon.html#open_popover/1) and [`Fluxon.close_popover/1`](Fluxon.html#close_popover/1). Use for multi-step flows that share a single trigger, or for popovers anchored to a layout element while the trigger lives elsewhere on the page. The selector is resolved on mount, so the target element must already be in the DOM at that point.
  Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged onto the floating panel. Stacked on top of the base padding, rounded corners, shadow, border, and surface background, so utilities passed here win. Use this to cap the panel width (`w-64`, `max-w-xs`), tighten padding (`p-2`), or swap the surface color for a contextual variant.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `open_on_hover` (`:boolean`) - Opens the popover on `mouseenter` of the trigger and closes it shortly after `mouseleave`. The panel stays open while the cursor is over it, so links and buttons inside remain reachable. Suppressed automatically on touch devices, where hover does not exist as a reliable signal; click mode takes over there. Best for information bubbles and link previews where the user does not need to commit a click to see the content.
  Defaults to `false`.
- `open_on_focus` (`:boolean`) - Opens the popover when any element inside the wrapper receives focus and closes it when focus leaves. Best suited for inputs that surface suggestions or contextual help while the user is typing. Click toggling is disabled in this mode so re-focusing the input does not flip the panel closed; Escape is also suppressed so the user can dismiss the popover by tabbing or clicking away rather than losing the field.
  Defaults to `false`.
- `placement` (`:string`) - Preferred side of the trigger to place the popover on. The panel flips to the opposite side when the preferred side does not fit and shifts along the cross axis to stay inside the viewport.
    - `top`, `bottom`, `left`, `right`: place the popover on the named side, centered along the cross axis. Default sides for most contexts.
    - `*-start` variants (`top-start`, `bottom-start`, `left-start`, `right-start`): align the popover's leading edge with the trigger's leading edge. Use when the panel is wider than the trigger and should extend toward the end of the row.
    - `*-end` variants (`top-end`, `bottom-end`, `left-end`, `right-end`): align the popover's trailing edge with the trigger's trailing edge. Common for buttons near the right edge of a toolbar so the panel does not overflow the viewport.
  Defaults to `"top"`. Must be one of `"top"`, `"top-start"`, `"top-end"`, `"right"`, `"right-start"`, `"right-end"`, `"left"`, `"left-start"`, `"left-end"`, `"bottom"`, `"bottom-start"`, or `"bottom-end"`.
- `open` (`:boolean`) - Server-controlled open state. When omitted (the default), the popover is purely client-driven: clicks, hover, focus, Escape, and outside-click all toggle local state with no server involvement.
  When set to `true` or `false`, the popover binds its open state to the assign and the server becomes authoritative; updating the assign opens or closes the popover with its enter/leave animation. Pair with `on_close={JS.push(...)}` so client-driven dismissals push back to the server and keep the assign in sync.
  #### Why opt-in?
  Rendering `data-open` on every re-render would let LiveView's DOM patcher overwrite client-set state any time an unrelated assign changes inside the popover content (for example, closing a popover the user just opened with a click). Omitting the attribute when the server has no opinion lets local state survive re-renders cleanly.
  Defaults to `nil`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the popover finishes opening (after the enter animation completes).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the popover finishes closing (after the leave animation completes). Fires for every dismissal path: Escape, outside-click, hover-out, and server-pushed close.
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.

#### Slots

- `inner_block` - The trigger element. The first child of the slot is treated as the trigger and receives click, hover, or focus wiring depending on the active mode. Optional when `target` is set, since the external element becomes the effective trigger; in that case the inner block can be omitted entirely.
- `content` (required) - The panel content. Accepts arbitrary HEEx, including forms, lists, switches, links, and nested components. Rendered inside a fixed-position panel with a surface background, padding, rounded corners, and shadow.

## Examples: popover

Source: https://fluxonui.com/components/popover

Floating panel anchored to a trigger, with click, hover, focus, and programmatic open modes.

#### Basic

```heex
<.popover>
  <.button>
    <.icon name="hero-share" class="icon" /> Share
  </.button>

  <:content>
    <h3 class="text-base font-semibold text-foreground">Share your project</h3>
    <p class="mt-1 text-sm text-foreground-softer">
      Anyone with the link can view this project.
    </p>

    <div class="mt-3">
      <.input
        name="link"
        readonly
        value="https://fluxonui.com/p/atlas"
        label="Project link"
      >
        <:outer_suffix>
          <.button>
            <.icon name="hero-document-duplicate" class="icon" /> Copy
          </.button>
        </:outer_suffix>
      </.input>
    </div>
  </:content>
</.popover>
```

#### Placement

Pick the preferred side with `placement`. The panel flips to the opposite side when there is not enough room and shifts to stay inside the viewport.

```heex
<.popover placement="top">
  <.button variant="ghost">Top</.button>
  <:content>
    <p class="text-sm">Anchored above the trigger.</p>
  </:content>
</.popover>

<.popover placement="right">
  <.button variant="ghost">Right</.button>
  <:content>
    <p class="text-sm">Anchored beside the trigger.</p>
  </:content>
</.popover>

<.popover placement="bottom">
  <.button variant="ghost">Bottom</.button>
  <:content>
    <p class="text-sm">Anchored below the trigger.</p>
  </:content>
</.popover>

<.popover placement="left">
  <.button variant="ghost">Left</.button>
  <:content>
    <p class="text-sm">Anchored beside the trigger.</p>
  </:content>
</.popover>
```

#### Edge alignment

`*-start` aligns the panel's leading edge with the trigger; `*-end` aligns the trailing edges. Use these when the panel is wider than the trigger or sits near a layout edge.

```heex
<.popover placement="bottom-start" class="w-64">
  <.button variant="outline">Bottom start</.button>
  <:content>
    <p class="text-sm">Leading edges aligned. Panel extends to the right.</p>
  </:content>
</.popover>

<.popover placement="bottom-end" class="w-64">
  <.button variant="outline">Bottom end</.button>
  <:content>
    <p class="text-sm">Trailing edges aligned. Panel extends to the left.</p>
  </:content>
</.popover>
```

#### Open on hover

Set `open_on_hover` for glanceable, passive info bubbles. The panel stays open while the cursor is over it so links and controls inside remain reachable. Suppressed on touch devices, where click takes over.

```heex
<.popover open_on_hover placement="top" class="w-72 p-0">
  <button
    type="button"
    class="cursor-pointer size-9 rounded-full border border-base bg-surface flex items-center justify-center text-foreground hover:highlight transition-colors"
  >
    <svg viewBox="0 0 24 24" class="size-5 -rotate-90" fill="none">
      <circle
        cx="12"
        cy="12"
        r="9"
        stroke="currentColor"
        stroke-width="2.5"
        class="text-foreground-softest/40"
        stroke-linecap="round"
      />
      <circle
        cx="12"
        cy="12"
        r="9"
        stroke="currentColor"
        stroke-width="2.5"
        class="text-foreground"
        stroke-linecap="round"
        stroke-dasharray="13.6 56.6"
      />
    </svg>
  </button>

  <:content>
    <div class="p-4">
      <div class="flex items-center gap-2">
        <h3 class="text-base font-semibold text-foreground">Context window</h3>
        <span class="rounded-md bg-sunken px-1.5 py-0.5 text-xs font-medium text-foreground-soft tabular-nums">
          24%
        </span>
      </div>
      <p class="mt-1 text-sm text-foreground-softer tabular-nums">
        52k of 258k tokens used
      </p>
      <div class="mt-3 h-1.5 w-full overflow-hidden rounded-full bg-sunken">
        <div class="h-full w-[24%] rounded-full bg-foreground"></div>
      </div>
    </div>
    <div class="border-t border-base px-4 py-2.5">
      <p class="text-xs text-foreground-softer">
        Auto-compacts when the context fills up.
      </p>
    </div>
  </:content>
</.popover>
```

#### Open on focus

Set `open_on_focus` to attach the panel to an input. Click toggling and Escape are suppressed so the panel does not flip closed while the user is typing.

```heex
<.popover open_on_focus placement="bottom-start" class="w-80 p-0">
  <.input type="search" name="query" placeholder="Search users..." phx-debounce="300" />

  <:content>
    <div class="py-2">
      <button
        :for={user <- @users}
        type="button"
        class="w-full flex items-center gap-3 px-3 py-2 hover:highlight"
      >
        <img src={user.avatar} alt="" class="size-8 rounded-full ring-1 ring-black/5" />
        <div class="flex flex-col items-start leading-tight">
          <span class="text-sm font-medium">{user.name}</span>
          <span class="text-xs text-foreground-softer">{user.email}</span>
        </div>
      </button>
    </div>
  </:content>
</.popover>
```

#### Inline form help

Drop a popover inside an input's `:inner_suffix` slot for contextual help that does not steal focus from the field.

```heex
<.input name="api_key" label="API key" value="sk_test_4eC39HqLyjWDarjtT1zdp7dc">
  <:inner_suffix>
    <.popover open_on_hover placement="right">
      <.icon name="hero-question-mark-circle" class="size-4 text-foreground-softer" />

      <:content>
        <p class="text-sm font-medium text-foreground">About API keys</p>
        <p class="mt-1 text-sm text-foreground-softer max-w-xs">
          Used to authenticate server-side requests. Treat it like a password and never embed it in client code.
        </p>
      </:content>
    </.popover>
  </:inner_suffix>
</.input>
```

#### Notification feed

A scrollable list with a header and a footer action, anchored under a bell trigger. The panel becomes a small inbox without leaving the page.

```heex
<.popover placement="bottom-end" class="w-80 p-0">
  <button
    type="button"
    aria-label="Notifications"
    class="cursor-pointer relative size-9 rounded-full flex items-center justify-center text-foreground-softer hover:highlight"
  >
    <.icon name="hero-bell" class="size-5" />
    <span class="absolute top-2 right-2.5 size-2 rounded-full bg-primary ring-2 ring-surface"></span>
  </button>

  <:content>
    <div class="flex items-center justify-between px-3 py-2 border-b border-base">
      <span class="text-sm font-semibold">Notifications</span>
      <button type="button" class="text-xs text-foreground-softer hover:text-foreground">
        Mark all read
      </button>
    </div>

    <ul class="max-h-72 overflow-y-auto py-1">
      <li :for={n <- @notifications} class="flex items-start gap-3 px-3 py-2 hover:highlight">
        <img src={n.avatar} alt="" class="size-8 rounded-full ring-1 ring-black/5 mt-0.5" />
        <div class="min-w-0 flex-1">
          <p class="text-sm">
            <span class="font-medium">{n.actor}</span> {n.action}
          </p>
          <p class="text-xs text-foreground-softer tabular-nums mt-0.5">{n.time_ago}</p>
        </div>
      </li>
    </ul>

    <.link
      navigate={~p"/activity"}
      class="block border-t border-base px-3 py-2 text-center text-xs font-medium text-foreground-soft hover:highlight"
    >
      View all activity
    </.link>
  </:content>
</.popover>
```

#### Color picker

A grid of options inside the panel. Anything that fits a small canvas (colors, emoji, icons) maps onto this pattern. Click a swatch to update the trigger.

```heex
<.popover id="color-picker" placement="bottom-start" class="w-56">
  <button
    id="color-trigger"
    type="button"
    aria-label="Pick a color"
    class="cursor-pointer size-7 rounded-full ring-1 ring-black/10 hover:ring-black/20"
    style="background-color: #6366f1"
  ></button>

  <:content>
    <div class="grid grid-cols-5 gap-2">
      <button
        :for={color <- @colors}
        type="button"
        data-swatch
        data-active={color.value == @selected_color}
        aria-label={color.name}
        phx-click={
          JS.remove_attribute("data-active", to: "#color-picker [data-swatch]")
          |> JS.set_attribute({"data-active", "true"})
          |> JS.set_attribute({"style", "background-color: " <> color.hex}, to: "#color-trigger")
        }
        style={"background-color: " <> color.hex}
        class="size-7 rounded-full ring-1 ring-black/10 hover:ring-black/20 data-[active]:ring-2 data-[active]:ring-foreground data-[active]:ring-offset-2 data-[active]:ring-offset-surface"
      ></button>
    </div>
  </:content>
</.popover>
```

#### Rich interactive content

The `:content` slot accepts arbitrary HEEx, including switches, selects, and forms. Tab moves through interactive children without trapping focus inside the panel.

```heex
<.popover placement="bottom-end" class="w-64 p-0">
  <.button variant="ghost">
    <.icon name="hero-adjustments-horizontal" class="icon" /> Table settings
  </.button>

  <:content>
    <div class="p-3">
      <p class="text-[10px] font-semibold uppercase tracking-wider text-foreground-softer mb-1.5">
        Sort by
      </p>
      <.select
        native
        name="sort_by"
        value="Name"
        options={["Name", "Date modified", "Size", "Type"]}
        size="sm"
        class="w-full shadow-none"
      />
    </div>

    <div class="border-t border-base p-3">
      <p class="text-[10px] font-semibold uppercase tracking-wider text-foreground-softer mb-2">
        Visible columns
      </p>
      <div class="space-y-1">
        <label
          :for={col <- @columns}
          for={"col-" <> col.key}
          class="flex items-center justify-between gap-2 rounded-md px-1.5 py-1 cursor-pointer hover:highlight"
        >
          <span class="text-sm">{col.name}</span>
          <.switch id={"col-" <> col.key} name={"col_" <> col.key} checked={col.visible} />
        </label>
      </div>
    </div>
  </:content>
</.popover>
```

#### Programmatic control

`Fluxon.open_popover/1` and `Fluxon.close_popover/1` build JS commands that toggle a popover by id from anywhere, including elements outside the popover wrapper.

```heex
<div class="flex items-center gap-2 rounded-full border border-dashed border-base px-3 py-1.5">
  <span class="text-xs text-foreground-softer">External controls</span>
  <.button size="sm" variant="ghost" phx-click={Fluxon.open_popover("project-info")}>
    Open
  </.button>
  <.button size="sm" variant="ghost" phx-click={Fluxon.close_popover("project-info")}>
    Close
  </.button>
</div>

<.popover id="project-info" placement="bottom" class="w-72">
  <.button variant="outline">
    <.icon name="hero-information-circle" class="icon" /> Project info
  </.button>

  <:content>
    <h3 class="text-sm font-semibold">Atlas onboarding</h3>
    <p class="mt-1 text-sm text-foreground-softer">
      Customer onboarding flow for the Atlas product line.
    </p>
    <p class="mt-3 text-xs text-foreground-softer tabular-nums">
      Updated 12 minutes ago
    </p>
  </:content>
</.popover>
```

#### Multi-step workflow

Anchor several popovers to the same trigger via `target` and chain `open`/`close` JS commands to build a guided flow without server round trips.

```heex
<.button id="setup-trigger" phx-click={Fluxon.open_popover("setup-step-1")}>
  <.icon name="hero-sparkles" class="icon" /> Quick setup
</.button>

<.popover id="setup-step-1" target="#setup-trigger" placement="bottom" class="w-80 p-0">
  <:content>
    <div class="p-5">
      <div class="flex items-center gap-1">
        <span class="h-1 flex-1 rounded-full bg-foreground"></span>
        <span class="h-1 flex-1 rounded-full bg-foreground-softest/30"></span>
        <span class="h-1 flex-1 rounded-full bg-foreground-softest/30"></span>
      </div>
      <h3 class="mt-4 text-base font-semibold">Name your workspace</h3>
      <p class="mt-1 text-sm text-foreground-softer">
        This is what your team will see in the sidebar.
      </p>
      <div class="mt-4">
        <.input name="workspace" label="Workspace name" placeholder="Acme Inc." />
      </div>
    </div>
    <div class="grid grid-cols-3 items-center gap-2 border-t border-base px-3 py-2">
      <div></div>
      <span class="text-center text-xs text-foreground-softer tabular-nums">1 of 3</span>
      <div class="flex justify-end">
        <.button
          size="sm"
          variant="solid"
          color="primary"
          phx-click={Fluxon.close_popover("setup-step-1") |> Fluxon.open_popover("setup-step-2")}
        >
          Continue
        </.button>
      </div>
    </div>
  </:content>
</.popover>

<.popover id="setup-step-2" target="#setup-trigger" placement="bottom" class="w-80 p-0">
  <:content>
    <div class="p-5">
      <div class="flex items-center gap-1">
        <span class="h-1 flex-1 rounded-full bg-foreground"></span>
        <span class="h-1 flex-1 rounded-full bg-foreground"></span>
        <span class="h-1 flex-1 rounded-full bg-foreground-softest/30"></span>
      </div>
      <h3 class="mt-4 text-base font-semibold">Invite your team</h3>
      <p class="mt-1 text-sm text-foreground-softer">
        Add teammates by email. You can do this later from Settings.
      </p>
      <div class="mt-4">
        <.input
          name="invites"
          label="Email addresses"
          placeholder="ada@acme.com, grace@acme.com"
        />
      </div>
    </div>
    <div class="grid grid-cols-3 items-center gap-2 border-t border-base px-3 py-2">
      <div>
        <.button
          size="sm"
          variant="ghost"
          phx-click={Fluxon.close_popover("setup-step-2") |> Fluxon.open_popover("setup-step-1")}
        >
          Back
        </.button>
      </div>
      <span class="text-center text-xs text-foreground-softer tabular-nums">2 of 3</span>
      <div class="flex justify-end">
        <.button
          size="sm"
          variant="solid"
          color="primary"
          phx-click={Fluxon.close_popover("setup-step-2") |> Fluxon.open_popover("setup-step-3")}
        >
          Continue
        </.button>
      </div>
    </div>
  </:content>
</.popover>

<.popover id="setup-step-3" target="#setup-trigger" placement="bottom" class="w-80 p-0">
  <:content>
    <div class="p-5 text-center">
      <div class="flex items-center gap-1">
        <span class="h-1 flex-1 rounded-full bg-foreground"></span>
        <span class="h-1 flex-1 rounded-full bg-foreground"></span>
        <span class="h-1 flex-1 rounded-full bg-foreground"></span>
      </div>
      <div class="mt-5 inline-flex size-11 items-center justify-center rounded-full bg-success/10 text-success">
        <.icon name="hero-check" class="size-6" />
      </div>
      <h3 class="mt-3 text-base font-semibold">You are all set</h3>
      <p class="mt-1 text-sm text-foreground-softer">
        Your workspace is ready. Jump in and create your first project.
      </p>
    </div>
    <div class="grid grid-cols-3 items-center gap-2 border-t border-base px-3 py-2">
      <div>
        <.button
          size="sm"
          variant="ghost"
          phx-click={Fluxon.close_popover("setup-step-3") |> Fluxon.open_popover("setup-step-2")}
        >
          Back
        </.button>
      </div>
      <span class="text-center text-xs text-foreground-softer tabular-nums">3 of 3</span>
      <div class="flex justify-end">
        <.button
          size="sm"
          variant="solid"
          color="primary"
          phx-click={Fluxon.close_popover("setup-step-3")}
        >
          Finish
        </.button>
      </div>
    </div>
  </:content>
</.popover>
```

#### Guided tour

Point each step's `target` at a different element on the page to walk the user through real UI without an overlay. Each popover is opened by chaining `open`/`close` JS commands from the previous step.

```heex
<header class="flex items-center justify-between rounded-base border border-base px-3 py-2">
  <div class="flex items-center gap-2">
    <span class="size-7 rounded-md bg-indigo-500 text-white text-sm font-semibold flex items-center justify-center">
      A
    </span>
    <span class="text-sm font-medium">Atlas</span>
  </div>
  <div class="flex items-center gap-1">
    <button
      id="tour-search"
      type="button"
      class="size-9 rounded-md flex items-center justify-center hover:highlight"
      aria-label="Search"
    >
      <.icon name="hero-magnifying-glass" class="size-5" />
    </button>
    <button
      id="tour-bell"
      type="button"
      class="size-9 rounded-md flex items-center justify-center hover:highlight"
      aria-label="Notifications"
    >
      <.icon name="hero-bell" class="size-5" />
    </button>
    <button
      id="tour-avatar"
      type="button"
      class="size-7 rounded-full ring-1 ring-black/5 overflow-hidden"
      aria-label="Account"
    >
      <img src={@current_user.avatar} alt="" class="size-full" />
    </button>
  </div>
</header>

<.button phx-click={Fluxon.open_popover("tour-1")}>
  <.icon name="hero-sparkles" class="icon" /> Take the tour
</.button>

<.popover id="tour-1" target="#tour-search" placement="bottom" class="w-72 p-0">
  <:content>
    <.tour_card
      step={1}
      title="Search anywhere"
      body="Press Cmd K from any page to jump to a file or recent action."
      next="tour-2"
    />
  </:content>
</.popover>

<.popover id="tour-2" target="#tour-bell" placement="bottom" class="w-72 p-0">
  <:content>
    <.tour_card
      step={2}
      title="Stay on top of activity"
      body="Mentions and updates land here. We will only ping you for things that need a response."
      next="tour-3"
      previous="tour-1"
    />
  </:content>
</.popover>

<.popover id="tour-3" target="#tour-avatar" placement="bottom-end" class="w-72 p-0">
  <:content>
    <.tour_card
      step={3}
      title="Manage your account"
      body="Switch workspaces, change your theme, or sign out from the avatar menu."
      previous="tour-2"
    />
  </:content>
</.popover>
```

#### Custom styling

Pass `class` to override width, padding, or surface color on the panel. Use `p-0` when the content draws its own sections.

```heex
<.popover placement="top-end" class="w-80 p-0 border border-zinc-200 shadow-lg bg-zinc-50">
  <button class="cursor-pointer size-10 flex items-center justify-center border border-zinc-200 rounded-full shadow-sm">
    <span class="text-zinc-500 font-semibold">?</span>
  </button>

  <:content>
    <div class="p-4">
      <h3 class="font-semibold text-zinc-700">Help</h3>
      <p class="mt-1 text-sm text-zinc-600">Get help and learn about our platform.</p>
    </div>

    <div class="border border-zinc-200 rounded-base p-4 -m-px bg-white">
      <h4 class="font-semibold text-sm text-zinc-700">Quick links</h4>
      <ul class="mt-3 space-y-2 text-sm">
        <li>
          <a href="#" class="inline-flex items-center gap-2 text-zinc-600 hover:text-zinc-900">
            <.icon name="hero-question-mark-circle" class="size-4" /> Help Center
          </a>
        </li>
        <li>
          <a href="#" class="inline-flex items-center gap-2 text-zinc-600 hover:text-zinc-900">
            <.icon name="hero-book-open" class="size-4" /> Documentation
          </a>
        </li>
        <li>
          <a href="#" class="inline-flex items-center gap-2 text-zinc-600 hover:text-zinc-900">
            <.icon name="hero-sparkles" class="size-4" /> What's new
          </a>
        </li>
      </ul>
    </div>

    <p class="px-4 py-2 text-sm text-zinc-500">
      Still stuck? <a href="#" class="underline">Contact support</a>.
    </p>
  </:content>
</.popover>
```

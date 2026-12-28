# Fluxon.Components.Sheet

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.sheet>`.

**Contents**

- API
- Examples: sheet

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Sheet.html

Renders a sliding panel anchored to one edge of the viewport. Sheets are well suited to navigation drawers, filter panels, detail views, and mobile-style action sheets, with a backdrop, focus management, and client and server-side open/close control.

Sheets share their underlying hook with [`Fluxon.Components.Modal`](Fluxon.Components.Modal.html) and participate in the same stacking system, so a sheet and a modal can open on top of each other and the topmost dialog always owns focus and keyboard input.

###### Sheet vs Modal

Sheets and modals expose the same attributes and lifecycle events. They differ in visual presentation: a sheet slides in from a screen edge and spans the full width or height of the viewport, while a modal centers (or aligns) over the page. Reach for [`Fluxon.Components.Modal`](Fluxon.Components.Modal.html) when the content benefits from a centered overlay; reach for the sheet when you want a drawer, side panel, or bottom action sheet.

#### Usage

Open a sheet from a button and let users dismiss it with the close button, the Escape key, or a click on the backdrop:

```heex
<.button phx-click={Fluxon.open_dialog("filters-sheet")}>Filters</.button>

<.sheet id="filters-sheet">
  <h3 class="text-lg font-semibold mb-4">Filters</h3>
  <!-- Filter content -->
  <.button phx-click={Fluxon.close_dialog("filters-sheet")}>Apply</.button>
</.sheet>
```

Both [`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1) and [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1) are pure [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands, so no round trip to the server is needed.

##### Open on page load

Pass `open` to render the sheet already visible on mount:

```heex
<.sheet id="welcome-sheet" open>
  Welcome aboard.
</.sheet>
```

##### Initial focus

When a sheet opens, focus moves onto the panel itself rather than the first control inside it, so no focus ring appears until the user presses Tab. To land focus on a specific control instead (a search field, the first form input, a primary button), add `autofocus` to that element:

```heex
<.sheet id="search-sheet" placement="top">
  <.input autofocus type="search" placeholder="Search..." />
</.sheet>
```

While the sheet is open, Tab and Shift+Tab cycle only through the controls inside it. Closing the sheet returns focus to whatever was focused before it opened.

##### Accessible name

When a sheet opens, a screen reader announces it by name. Point `aria-labelledby` at the heading so people know what opened:

```heex
<.sheet id="filters" aria-labelledby="filters-title">
  <h3 id="filters-title" class="text-lg font-semibold">Filters</h3>
  <!-- filter content -->
</.sheet>
```

Without a visible heading, write the name in `aria-label`. A sheet with neither is announced as just "dialog".

#### Placement

The `placement` attribute controls which edge the sheet slides in from. The matching slide animation is selected automatically.

| Placement | Slide direction | Use Case |
| --- | --- | --- |
| `left` (default) | Slides in from the left edge | Primary navigation drawers, app menus, tree-style file pickers |
| `right` | Slides in from the right edge | Filters, detail views, contextual settings, edit panels |
| `top` | Slides down from the top edge | Notifications, command palettes, search overlays |
| `bottom` | Slides up from the bottom edge | Mobile-style action sheets, picker dialogs, confirmation panels |

Sheets anchored to `left` or `right` span the full viewport height. Sheets anchored to `top` or `bottom` span the full viewport width (the content area receives `data-full-width`). Use `class` to set the perpendicular dimension, for example `class="w-80"` on a left sheet or `class="h-96"` on a bottom sheet.

```heex
<!-- Left drawer for navigation -->
<.sheet id="nav-sheet" placement="left" class="w-80">
  <nav class="space-y-2"><!-- ... --></nav>
</.sheet>

<!-- Right sheet for filters -->
<.sheet id="details-sheet" placement="right" class="w-96">
  <!-- Details content -->
</.sheet>

<!-- Bottom action sheet -->
<.sheet id="actions-sheet" placement="bottom" class="h-96">
  <!-- Action items -->
</.sheet>
```

#### Server-Side Control

There are two ways to drive a sheet from the server.

##### Bind `open` to an assign

The simplest pattern: tie visibility to a boolean assign and let `phx-click` events flip it.

```heex
<.button phx-click="show-sheet">Open Filters</.button>

<.sheet id="filters-sheet" open={@show_filters}>
  <!-- ... -->
</.sheet>
```

##### Push from a LiveView callback

Use [`Fluxon.open_dialog/2`](Fluxon.html#open_dialog/2) and [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2) to open or close a sheet by id from any `handle_event/3` or `handle_info/2`:

```elixir
def handle_event("apply_filters", params, socket) do
  # ...apply filter logic...
  {:noreply, Fluxon.close_dialog(socket, "filters-sheet")}
end
```

This pairs well with `prevent_closing`: the sheet will only close in response to a server-pushed event, never to ESC, backdrop click, or the built-in close button.

###### Client and server state can desync

When `open` is bound to an assign (`open={@show_filters}`), client-side dismissals (Escape, backdrop click, close button) close the sheet immediately in the browser but do not update the server assign. The next time the LiveView re-renders, the assign still says `true` and the sheet reopens.

Two ways to keep things in sync:

**1. Use `on_close` to push back to the server (recommended)**

```heex
<.sheet id="filters-sheet" open={@show_filters} on_close={JS.push("hide_filters")}>
```

Any close path (Escape, backdrop, close button, or a server-pushed close) fires `on_close`, so the server can flip its assign back to `false`.

**2. Use `prevent_closing` for server-only control**

```heex
<.sheet id="filters-sheet" open={@show_filters} prevent_closing>
  <.button phx-click="hide_filters">Close</.button>
</.sheet>
```

All client-side dismissals are disabled, so the assign and the sheet's visibility cannot drift. Best suited to critical workflows (multi-step forms, destructive confirmations) where the server must validate state before allowing the sheet to close.

#### Dynamic Content

A single sheet can display different content depending on what the user clicked. Open the sheet immediately on the client, then push an event to load the right data:

```heex
<.sheet id="filter-sheet" on_close={JS.push("reset_filters")}>
  <div :if={@filter_context}>
    <h3 class="text-lg font-semibold mb-4">{@filter_context.title}</h3>

    <div :for={filter <- @filter_context.filters} class="mb-4">
      <.input
        type="checkbox"
        label={filter.label}
        checked={filter.selected}
        phx-click="toggle_filter"
        phx-value-id={filter.id}
      />
    </div>
  </div>
</.sheet>

<.button phx-click={Fluxon.open_dialog("filter-sheet") |> JS.push("load_user_filters")}>
  User Filters
</.button>

<.button phx-click={Fluxon.open_dialog("filter-sheet") |> JS.push("load_date_filters")}>
  Date Filters
</.button>
```

Three things are happening here:

1. [`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1) opens the sheet on the client without a round trip.
2. `JS.push/2` notifies the server which dataset to load into `@filter_context`.
3. `on_close` clears `@filter_context` when the sheet closes, so the next opening starts from a clean slate.

In production you usually want a loading state and a fixed size to avoid the content shifting as new data streams in:

```heex
<.sheet id="filter-sheet" class="w-80" on_close={JS.push("reset_filters")}>
  <div class="min-h-[300px] relative">
    <div :if={!@filter_context} class="absolute inset-0 flex items-center justify-center">
      <.loading />
    </div>

    <div :if={@filter_context}>
      <h3 class="text-lg font-semibold mb-4">{@filter_context.title}</h3>
      <!-- Filter content -->
    </div>
  </div>
</.sheet>
```

#### Sizing and Scrolling

By default a left or right sheet fills the viewport height; a top or bottom sheet fills the viewport width. Use `class` to constrain the other axis. The content area scrolls when its content overflows.

For sheets with a header or footer that should remain visible while the body scrolls, structure the inner block as a flex column:

```heex
<.sheet id="settings-sheet" placement="right" class="w-96 flex flex-col">
  <header class="border-b border-zinc-100 -mx-6 px-6 pb-4 mb-4 shrink-0">
    <h2 class="text-lg font-semibold">Settings</h2>
  </header>

  <div class="flex-1 overflow-y-auto space-y-4">
    <div :for={setting <- @settings} class="py-2 border-b border-zinc-100 last:border-0">
      <div class="font-medium">{setting.name}</div>
      <div class="text-sm text-zinc-600">{setting.description}</div>
    </div>
  </div>

  <footer class="border-t border-zinc-100 -mx-6 px-6 pt-4 mt-4 shrink-0 flex justify-end">
    <.button phx-click={Fluxon.close_dialog("settings-sheet")}>Close</.button>
  </footer>
</.sheet>
```

#### Stacking

Sheets share their stacking system with modals: opening a second dialog (sheet or modal) places it on top of the first, and only the topmost dialog receives focus, keyboard input, and outside-click handling. Background dialogs remain visible for context. Closing the topmost dialog automatically returns focus to the previous one.

```heex
<.sheet id="user-edit" placement="right" class="w-96">
  <h3 class="text-lg font-semibold">Edit User</h3>
  <!-- ...form fields... -->

  <.button
    color="red"
    phx-click={Fluxon.open_dialog("confirm-discard")}
  >
    Discard changes
  </.button>
</.sheet>

<.modal id="confirm-discard">
  <h3 class="text-lg font-semibold">Discard unsaved changes?</h3>
  <div class="flex justify-end gap-3 mt-4">
    <.button phx-click={Fluxon.close_dialog("confirm-discard")}>Keep editing</.button>
    <.button
      color="red"
      phx-click={
        Fluxon.close_dialog("confirm-discard")
        |> Fluxon.close_dialog("user-edit")
      }
    >
      Discard
    </.button>
  </div>
</.modal>
```

#### Animation

The sheet slides in from its edge. Change the speed with a `duration-*` class, turn the animation off with `duration-0`, and change the effect with `data-closed:` classes, which set how it looks while closed:

```heex
<.sheet id="cart" class="duration-300 data-closed:duration-150">...</.sheet>
<.sheet id="help" class="duration-0">...</.sheet>
<.sheet id="filters" class="data-closed:translate-x-0 data-closed:opacity-0">...</.sheet>
```

The first one closes faster than it opens, and the last one fades in place instead of sliding. See the [Animation guide](animation.html) for easing and more effects.

#### Examples

##### Filter panel with apply and reset

```heex
<.button phx-click={Fluxon.open_dialog("filters-sheet")}>Filters</.button>

<.sheet id="filters-sheet" placement="right" class="w-96">
  <.form for={@filters_form} phx-change="filters_changed" phx-submit="apply_filters">
    <h3 class="text-lg font-semibold mb-4">Filters</h3>

    <.input field={@filters_form[:status]} type="select" label="Status" options={~w(any open closed)} />
    <.input field={@filters_form[:owner]} type="select" label="Owner" options={@owners} />

    <div class="flex justify-end gap-3 mt-6">
      <.button type="button" variant="ghost" phx-click="reset_filters">Reset</.button>
      <.button type="submit">Apply</.button>
    </div>
  </.form>
</.sheet>
```

##### Mobile-style action sheet

```heex
<.sheet id="row-actions" placement="bottom" class="h-auto rounded-t-xl">
  <ul class="divide-y divide-zinc-100">
    <li>
      <button class="w-full text-left py-3" phx-click="duplicate_row" phx-value-id={@row.id}>
        Duplicate
      </button>
    </li>
    <li>
      <button class="w-full text-left py-3" phx-click="archive_row" phx-value-id={@row.id}>
        Archive
      </button>
    </li>
    <li>
      <button
        class="w-full text-left py-3 text-red-600"
        phx-click="delete_row"
        phx-value-id={@row.id}
        phx-confirm="Delete this row? This cannot be undone."
      >
        Delete
      </button>
    </li>
  </ul>
</.sheet>
```

##### Server-driven sheet with state sync

```heex
<.sheet
  id="user-details"
  placement="right"
  class="w-[28rem]"
  open={@selected_user != nil}
  on_close={JS.push("clear_selected_user")}
>
  <div :if={@selected_user}>
    <h3 class="text-lg font-semibold">{@selected_user.name}</h3>
    <p class="text-sm text-zinc-600">{@selected_user.email}</p>
  </div>
</.sheet>
```

```elixir
def handle_event("select_user", %{"id" => id}, socket) do
  {:noreply, assign(socket, :selected_user, Accounts.get_user!(id))}
end

def handle_event("clear_selected_user", _params, socket) do
  {:noreply, assign(socket, :selected_user, nil)}
end
```

##### Form sheet that closes on save

```heex
<.sheet id="new-user-sheet" placement="right" class="w-96">
  <.form for={@form} phx-submit="save_user">
    <header class="mb-4">
      <h2 class="text-lg font-semibold">New User</h2>
      <p class="text-sm text-zinc-600">Create a new user account.</p>
    </header>

    <.input field={@form[:name]} label="Name" />
    <.input field={@form[:email]} type="email" label="Email" />
    <.input field={@form[:role]} type="select" label="Role" options={["admin", "user"]} />

    <div class="flex justify-end gap-3 mt-6">
      <.button type="button" phx-click={Fluxon.close_dialog("new-user-sheet")}>Cancel</.button>
      <.button type="submit" phx-disable-with="Creating...">Create user</.button>
    </div>
  </.form>
</.sheet>
```

```elixir
def handle_event("save_user", %{"user" => user_params}, socket) do
  case Accounts.create_user(user_params) do
    {:ok, _user} ->
      {:noreply,
       socket
       |> put_flash(:info, "User created successfully")
       |> Fluxon.close_dialog("new-user-sheet")}

    {:error, changeset} ->
      {:noreply, assign(socket, form: to_form(changeset))}
  end
end
```

##### Critical workflow with no client-side dismissal

```heex
<.sheet id="onboarding-sheet" placement="right" class="w-[32rem]" open={@onboarding_open} prevent_closing>
  <h3 class="text-lg font-semibold">Finish setup</h3>
  <p class="text-sm text-zinc-600 mb-4">Complete your profile to continue.</p>

  <.live_component module={OnboardingFormComponent} id="onboarding" current_user={@current_user} />
</.sheet>
```

Combined with `prevent_closing`, the sheet has no close button and ignores Escape and backdrop clicks. Only a server-side [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2) can close it, which guarantees the workflow is committed before the user moves on.


#### Component reference

##### `<.sheet>`

Renders a sliding panel anchored to one edge of the viewport.

Use a sheet for content that benefits from edge anchoring, such as navigation drawers, filter panels, detail views, and mobile-style action sheets. The component handles its own enter and exit animation, scroll lock, focus trap, and stacking with other open sheets and modals.

Open and close a sheet from the client with [`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1) and [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1), or from the server with [`Fluxon.open_dialog/2`](Fluxon.html#open_dialog/2) and [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2). Bind `open` to an assign for declarative control, and use `on_close` (or `prevent_closing`) to keep server state in sync with client-side dismissals.

#### Attributes

- `id` (`:string`) (required) - Unique identifier for the sheet. Used as the target for [`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1), [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1), and the corresponding socket-based helpers. Must be unique across all dialogs on the page.
- `open` (`:boolean`) - Controls whether the sheet is open. Defaults to `false`. Bind this to a server assign for declarative control (`open={@show_filters}`), or set it to `true` to render the sheet visible on initial mount. When the value flips, the sheet runs its slide-in or slide-out animation.
  Defaults to `false`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the sheet has finished closing. Fires for every dismissal path: Escape, backdrop click, close button, server-pushed close, and [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1).
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the sheet has finished opening and its slide-in animation completes. Fires for every open path: the client helpers, a server-pushed open, and a bound `open` assign flipping to `true`. Useful for lazily loading content, focusing a custom control, or pushing an analytics event.
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `class` (`:any`) - Extra classes merged onto the sheet's content container. The most common use is sizing: `class="w-80"` or `class="w-96"` for left or right sheets, and `class="h-72"` or `class="h-auto"` for top or bottom sheets. Also useful for adding rounded corners on edge-anchored sheets (`rounded-t-xl` on a bottom sheet) or laying out fixed headers and footers (`flex flex-col`).
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `close_on_esc` (`:boolean`) - Controls whether pressing Escape closes the sheet. Defaults to `true`. Set to `false` for full-screen experiences where Escape might conflict with nested controls (for example, a sheet hosting a code editor or video player). Ignored when `prevent_closing` is `true`.
  Defaults to `true`.
- `close_on_outside_click` (`:boolean`) - Controls whether clicking the backdrop closes the sheet. Defaults to `true`. Set to `false` to require an explicit close action (close button, custom button, or server-driven close). The sheet uses two-phase tracking so a drag that starts inside the content and ends on the backdrop will not close the sheet. Ignored when `prevent_closing` is `true`.
  Defaults to `true`.
- `prevent_closing` (`:boolean`) - When `true`, disables every client-side dismissal path: the Escape key, backdrop clicks, and the built-in close button (which is no longer rendered). The sheet can only be closed by [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2) from the server or by flipping a bound `open` assign. Useful for multi-step workflows, mandatory onboarding, or destructive confirmations where the server must validate state before allowing the sheet to close.
  Defaults to `false`.
- `hide_close_button` (`:boolean`) - Hides the built-in close button in the top-right corner without affecting Escape or backdrop dismissal. Defaults to `false`. Use this when you want to provide your own close control inside the sheet body (for example, a "Cancel" button in a footer) while keeping standard keyboard and click-out dismissals working.
  Defaults to `false`.
- `backdrop_class` (`:string`) - Extra classes merged onto the backdrop overlay. The default backdrop is a semi-transparent black layer; override it for a lighter scrim (`bg-black/30`), a tinted overlay, or a fully transparent backdrop (`bg-transparent`) when stacking sheets over already-dimmed content.
  Defaults to `nil`.
- `placement` (`:string`) - Controls which edge of the viewport the sheet anchors to and slides in from. The matching slide animation is selected automatically.
    - `left` (default): Slides in from the left edge, full-height. Use for primary navigation drawers, tree-style file pickers, or app menus.
    - `right`: Slides in from the right edge, full-height. Use for filters, detail views, contextual settings, and edit panels.
    - `top`: Slides down from the top edge, full-width. Use for notifications, command palettes, or search overlays.
    - `bottom`: Slides up from the bottom edge, full-width. Use for mobile-style action sheets, picker dialogs, and confirmation panels.
  Defaults to `"left"`. Must be one of `"left"`, `"right"`, `"top"`, or `"bottom"`.
- `aria-labelledby` (`:string`) - The id of the element that names the sheet, usually its heading. Screen readers read that name when the sheet opens.
  Defaults to `nil`.
- `aria-label` (`:string`) - The sheet's name for screen readers. Use it when no visible text names the sheet, and `aria-labelledby` when a heading does.
  Defaults to `nil`.

#### Slots

- `inner_block` (required) - The body of the sheet. Accepts arbitrary HEEx, including forms, [`Phoenix.LiveComponent`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveComponent.html)s, and other Fluxon components. Common patterns include a header, a scrollable content region, and a footer with action buttons; structure these with a flex column on the sheet's `class` for a fixed header and footer with a scrolling middle.

## Examples: sheet

Source: https://fluxonui.com/components/sheet

Slide-in panel anchored to any edge of the viewport, for filters, navigation, and detail views.

#### Basic

Point `aria-labelledby` at the heading, so screen readers announce the sheet by its title.

```heex
<.button phx-click={Fluxon.open_dialog("basic-sheet")}>Open sheet</.button>

<.sheet id="basic-sheet" aria-labelledby="basic-sheet-title" placement="right" class="w-96">
  <h3 id="basic-sheet-title" class="text-lg font-semibold">Sheet title</h3>
  <p class="text-sm text-foreground-soft mt-2">
    Use this space for supplementary content that benefits from edge anchoring.
  </p>

  <div class="flex justify-end gap-3 mt-6">
    <.button phx-click={Fluxon.close_dialog("basic-sheet")}>Cancel</.button>
    <.button variant="solid" color="primary">Save changes</.button>
  </div>
</.sheet>
```

#### Placement

`placement` sets the anchor edge and matching slide animation. Left and right sheets fill the viewport height; top and bottom fill the width.

```heex
<.button phx-click={Fluxon.open_dialog("sheet-left")}>Left</.button>
<.button phx-click={Fluxon.open_dialog("sheet-right")}>Right</.button>
<.button phx-click={Fluxon.open_dialog("sheet-top")}>Top</.button>
<.button phx-click={Fluxon.open_dialog("sheet-bottom")}>Bottom</.button>

<.sheet id="sheet-left" placement="left" class="w-80">Left drawer</.sheet>
<.sheet id="sheet-right" placement="right" class="w-80">Right panel</.sheet>
<.sheet id="sheet-top" placement="top" class="h-48">Top sheet</.sheet>
<.sheet id="sheet-bottom" placement="bottom" class="h-64">Bottom sheet</.sheet>
```

#### Sizing

Use `class` to set the perpendicular dimension. Tailwind sizing utilities like `w-80`, `w-[28rem]`, or `max-w-xl` all work.

```heex
<.button phx-click={Fluxon.open_dialog("sheet-w-80")}>Compact</.button>
<.button phx-click={Fluxon.open_dialog("sheet-w-28rem")}>Comfortable</.button>
<.button phx-click={Fluxon.open_dialog("sheet-max-xl")}>Wide</.button>

<.sheet id="sheet-w-80" placement="right" class="w-80">w-80</.sheet>
<.sheet id="sheet-w-28rem" placement="right" class="w-[28rem]">w-[28rem]</.sheet>
<.sheet id="sheet-max-xl" placement="right" class="w-full max-w-xl">max-w-xl</.sheet>
```

#### Custom backdrop

`backdrop_class` overrides the default scrim with tinted overlays, frosted glass, or a lighter dim when stacking on already-darkened content.

```heex
<.button phx-click={Fluxon.open_dialog("backdrop-tinted")}>Tinted</.button>
<.button phx-click={Fluxon.open_dialog("backdrop-frosted")}>Frosted glass</.button>
<.button phx-click={Fluxon.open_dialog("backdrop-subtle")}>Subtle dim</.button>

<.sheet id="backdrop-tinted" placement="right" class="w-96" backdrop_class="bg-blue-500/30">
  Tinted overlay
</.sheet>

<.sheet
  id="backdrop-frosted"
  placement="right"
  class="w-96"
  backdrop_class="bg-black/10 backdrop-blur-md"
>
  Frosted glass
</.sheet>

<.sheet id="backdrop-subtle" placement="right" class="w-96" backdrop_class="bg-black/10">
  Subtle dim
</.sheet>
```

#### Animation

A sheet slides in from its edge. Change the speed with `duration-*` and the effect with `data-closed:*`, which is how it looks while closed. What you write after `data-closed:` also sets the speed of closing.

```heex
<.sheet id="fade" class="data-closed:translate-x-0 data-closed:opacity-0">
  Fades in place
</.sheet>

<.sheet id="slow-open" class="duration-500 data-closed:duration-150">
  Opens slowly, closes fast
</.sheet>
```

#### Custom close control

Set `hide_close_button` to drop the built-in close glyph and provide your own dismissal in the body or footer.

```heex
<.button phx-click={Fluxon.open_dialog("custom-close-sheet")}>Open sheet</.button>

<.sheet id="custom-close-sheet" placement="right" class="w-96" hide_close_button>
  <h3 class="text-lg font-semibold">Confirm changes</h3>
  <p class="text-sm text-foreground-soft mt-2">
    Review the summary below, then choose Confirm or Cancel.
  </p>

  <div class="flex justify-end gap-3 mt-6">
    <.button phx-click={Fluxon.close_dialog("custom-close-sheet")}>Cancel</.button>
    <.button variant="solid" color="primary">Confirm</.button>
  </div>
</.sheet>
```

#### Disable dismissal shortcuts

Turn off `close_on_esc` and `close_on_outside_click` when the sheet hosts nested controls like code editors, video players, or drag interactions where Escape or backdrop clicks would conflict.

```heex
<.button phx-click={Fluxon.open_dialog("no-dismissal-sheet")}>Open sheet</.button>

<.sheet
  id="no-dismissal-sheet"
  placement="right"
  class="w-96"
  close_on_esc={false}
  close_on_outside_click={false}
>
  <h3 class="text-lg font-semibold">Focused workspace</h3>
  <p class="text-sm text-foreground-soft mt-2">
    Escape and backdrop clicks are disabled. Use the close button to dismiss.
  </p>
</.sheet>
```

#### Prevent closing

`prevent_closing` disables every client-side dismissal: Escape, backdrop click, and the built-in close button. The sheet only closes from the server, or by flipping a bound `open` assign.

```heex
<.button phx-click={Fluxon.open_dialog("locked-sheet")}>Start onboarding</.button>

<.sheet id="locked-sheet" placement="right" class="w-96" prevent_closing>
  <h3 class="text-lg font-semibold">Finish setup</h3>
  <p class="text-sm text-foreground-soft mt-2">
    Complete this step before continuing. The only way out is the button below.
  </p>

  <div class="flex justify-end mt-6">
    <.button
      variant="solid"
      color="primary"
      phx-click={Fluxon.close_dialog("locked-sheet")}
    >
      Mark complete
    </.button>
  </div>
</.sheet>
```

#### Loading state

Render the loading visual as the sheet's default content so it shows the moment the dialog opens; the server swaps in real content when ready.

```heex
<%!-- The sheet renders the skeleton as its default content, so it is --%>
<%!-- on screen the moment Fluxon.open_dialog runs. on_close resets the --%>
<%!-- state so reopening always starts back in the loading view. --%>
<.button phx-click={
  JS.push("load_user", value: %{id: 1}) |> Fluxon.open_dialog("user-sheet")
}>
  View customer
</.button>

<.sheet
  id="user-sheet"
  placement="right"
  class="w-[28rem]"
  on_close={JS.push("reset_user")}
>
  <div :if={!@user} class="space-y-3">
    <div class="size-14 rounded-full bg-zinc-200 animate-pulse" />
    <div class="h-4 w-2/3 rounded bg-zinc-200 animate-pulse" />
  </div>

  <div :if={@user}>
    <h3>{@user.name}</h3>
    <p>{@user.email}</p>
  </div>
</.sheet>
```

```elixir
def handle_event("load_user", %{"id" => _id}, socket) do
  # Kick off the real fetch here; send {:user_loaded, user} back when ready
  {:noreply, assign(socket, user: nil)}
end

def handle_info({:user_loaded, user}, socket) do
  {:noreply, assign(socket, user: user)}
end

def handle_event("reset_user", _, socket) do
  {:noreply, assign(socket, user: nil)}
end
```

#### Dynamic content per trigger

Multiple buttons open the same sheet, each pushing a different load event so the server decides what to render. Pair `open_dialog` with `JS.push` in the click handler, and use `on_close` to reset the context.

```heex
<%!-- All buttons open the same sheet, but each pushes a different load --%>
<%!-- event so the server decides what to render. on_close resets context --%>
<%!-- so the next opening starts back in the loading state. --%>
<.button phx-click={
  JS.push("load_filters", value: %{type: "users"})
  |> Fluxon.open_dialog("filter-sheet")
}>
  User filters
</.button>

<.button phx-click={
  JS.push("load_filters", value: %{type: "dates"})
  |> Fluxon.open_dialog("filter-sheet")
}>
  Date filters
</.button>

<.sheet
  id="filter-sheet"
  placement="right"
  class="w-96"
  on_close={JS.push("clear_filters")}
>
  <div :if={!@context} class="flex items-center gap-3 text-sm text-foreground-softer">
    <.loading variant="ring-bg" class="size-5" /> Loading filters...
  </div>

  <div :if={@context}>
    <h3>{@context.title}</h3>
    <ul>
      <li :for={item <- @context.items}>{item}</li>
    </ul>
  </div>
</.sheet>
```

```elixir
def handle_event("load_filters", %{"type" => _type}, socket) do
  # Kick off the real fetch here; send {:filters_loaded, context} back when ready
  {:noreply, assign(socket, context: nil)}
end

def handle_info({:filters_loaded, context}, socket) do
  {:noreply, assign(socket, context: context)}
end

def handle_event("clear_filters", _, socket) do
  {:noreply, assign(socket, context: nil)}
end
```

#### Form submission with validation

Form bound to a LiveView changeset. `phx-change` validates on every keystroke; `phx-submit` closes the sheet on success and shows field-level errors otherwise. `autofocus` on the first field puts the cursor there as soon as the sheet opens.

```heex
<.button phx-click={Fluxon.open_dialog("invite-sheet")}>Invite teammate</.button>

<.sheet id="invite-sheet" placement="right" class="w-[28rem]">
  <.form for={@form} phx-change="validate" phx-submit="save">
    <.input field={@form[:name]} label="Full name" autofocus />
    <.input field={@form[:email]} type="email" label="Email" />
    <.select field={@form[:role]} label="Role" native options={@roles} />
    <.input field={@form[:message]} type="textarea" label="Welcome message" />

    <.button type="button" phx-click={Fluxon.close_dialog("invite-sheet")}>
      Cancel
    </.button>
    <.button type="submit" variant="solid">Send invite</.button>
  </.form>
</.sheet>
```

```elixir
def handle_event("validate", %{"user" => _params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end

def handle_event("save", %{"user" => _params}, socket) do
  # Send the invite, then dismiss the sheet
  {:noreply, Fluxon.close_dialog(socket, "invite-sheet")}
end
```

#### Two-column workflow

Wide sheet with a scrollable form on one side and a sticky summary sidebar on the other. Fits checkout, export, and shipping flows.

```heex
<.button phx-click={Fluxon.open_dialog("shipping-sheet")}>
  Create shipping label
</.button>

<%!-- Mobile-first: full width with a single scroll on small screens; on lg --%>
<%!-- the sheet caps at 58rem and splits into two independently-scrolling --%>
<%!-- columns (form on the left, summary on the right). --%>
<.sheet
  id="shipping-sheet"
  placement="right"
  class="w-full lg:w-[58rem] lg:max-w-[95vw] p-0 flex flex-col"
  hide_close_button
  prevent_closing={@status == :submitting}
>
  <.form for={@form} phx-change="validate" phx-submit="save" class="flex-1 flex flex-col">
    <header class="shrink-0 flex items-center justify-between gap-3 px-4 sm:px-6 py-4 border-b border-base">
      <div>
        <h2 class="text-lg font-semibold">Create shipping label</h2>
        <p class="text-xs text-foreground-soft">Order #12567 Â· 2 items</p>
      </div>
      <.button
        type="button"
        variant="ghost"
        size="icon-sm"
        phx-click={Fluxon.close_dialog("shipping-sheet")}
        aria-label="Close"
      >
        <.icon name="hero-x-mark" class="icon" />
      </.button>
    </header>

    <%!-- Outer body switches scroll containers at the lg breakpoint. --%>
    <div class="flex-1 grid grid-cols-1 lg:grid-cols-[1fr_22rem] overflow-y-auto lg:overflow-hidden">
      <div class="px-4 sm:px-6 py-5 space-y-6 lg:overflow-y-auto lg:border-r lg:border-base">
        <section class="space-y-4">
          <h3 class="text-sm font-semibold">Shipping Details</h3>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <.select field={@form[:carrier]} label="Carrier service" options={@carriers}>
              <:inner_prefix>
                <.icon name="hero-truck" class="size-4" />
              </:inner_prefix>
            </.select>
            <.select field={@form[:service]} label="Service type" options={@services} />
          </div>

          <.select
            field={@form[:insurance]}
            label="Shipping insurance"
            sublabel="Optional"
            options={@insurance}
          />
        </section>

        <section class="space-y-4">
          <h3 class="text-sm font-semibold">Item Package</h3>

          <div class="rounded-lg border border-base p-4 space-y-5">
            <%!-- Avatar + info stay inline; weight drops below them on phones. --%>
            <div class="flex flex-col sm:flex-row sm:items-center gap-4">
              <div class="flex items-center gap-3 flex-1 min-w-0">
                <img src={@item.image} class="size-12 rounded-md" />
                <div class="flex-1 min-w-0">
                  <div class="text-sm font-medium truncate">{@item.name}</div>
                  <div class="text-xs text-foreground-soft">{@item.variant}</div>
                </div>
              </div>
              <div class="w-full sm:w-36 sm:shrink-0">
                <.input field={@form[:item_weight]} label="Item weight" size="sm">
                  <:outer_suffix class="bg-emphasis px-2 text-xs">kg</:outer_suffix>
                </.input>
              </div>
            </div>

            <.tabs id="pkg-tabs">
              <.tabs_list variant="default" active_tab="custom-pkg">
                <:tab name="custom-pkg">Custom Package</:tab>
                <:tab name="carrier-pkg">Carrier Package</:tab>
              </.tabs_list>

              <.tabs_panel name="custom-pkg" active class="pt-4 space-y-4">
                <.input
                  field={@form[:pkg_name]}
                  label="Package name"
                  placeholder="Type package name"
                />

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <.select
                    field={@form[:pkg_type]}
                    label="Package type"
                    options={@package_types}
                  />
                  <.input
                    field={@form[:pkg_weight]}
                    type="number"
                    label="Total weight"
                    sublabel="Include package"
                  >
                    <:outer_suffix class="bg-emphasis px-3">kg</:outer_suffix>
                  </.input>
                </div>

                <%!-- L, W, H share the same shape: a divider-styled inner_prefix --%>
                <%!-- for the axis letter and a static inner_suffix for the unit. --%>
                <div>
                  <label class="block text-sm font-medium mb-1.5">Dimensions</label>
                  <div class="grid grid-cols-3 gap-2 sm:gap-4">
                    <.input
                      :for={axis <- [:pkg_l, :pkg_w, :pkg_h]}
                      field={@form[axis]}
                      type="number"
                      placeholder="00"
                    >
                      <:inner_prefix class="border-r border-base pr-2 font-medium">
                        {axis |> to_string() |> String.last() |> String.upcase()}
                      </:inner_prefix>
                      <:inner_suffix>cm</:inner_suffix>
                    </.input>
                  </div>
                </div>
              </.tabs_panel>

              <.tabs_panel name="carrier-pkg" class="pt-4">
                Use a carrier-supplied box. Dimensions and weight come from the
                carrier catalog at print time.
              </.tabs_panel>
            </.tabs>
          </div>
        </section>
      </div>

      <aside class="px-4 sm:px-6 py-5 space-y-6 border-t border-base lg:border-t-0 lg:overflow-y-auto lg:bg-emphasis">
        <section>
          <h3 class="text-sm font-semibold">Summary</h3>
          <dl class="mt-3 space-y-2 text-sm">
            <div class="flex justify-between">
              <dt class="text-foreground-soft">Subtotal</dt>
              <dd class="tabular-nums">${@summary.subtotal}</dd>
            </div>
            <div class="flex justify-between">
              <dt class="text-foreground-soft">Discount</dt>
              <dd class="tabular-nums">${@summary.discount}</dd>
            </div>
            <div class="flex justify-between pt-2 border-t border-base">
              <dt class="font-medium">Total</dt>
              <dd class="font-semibold tabular-nums">${@summary.total}</dd>
            </div>
          </dl>
        </section>

        <.date_picker field={@form[:shipping_date]} label="Shipping date" />

        <section>
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-semibold">Return address</h3>
            <.button type="button" variant="ghost" size="icon-sm" aria-label="Edit">
              <.icon name="hero-pencil" class="icon" />
            </.button>
          </div>
          <div class="mt-2 text-sm text-foreground-soft">
            <div class="font-medium text-foreground">{@return_address.name}</div>
            {@return_address.line1},<br /> {@return_address.line2}
          </div>
        </section>
      </aside>
    </div>

    <footer class="shrink-0 flex items-center justify-end gap-3 px-4 sm:px-6 py-3 border-t border-base">
      <.button
        type="button"
        phx-click={Fluxon.close_dialog("shipping-sheet")}
        disabled={@status == :submitting}
      >
        Cancel
      </.button>
      <.button
        type="submit"
        variant="solid"
        color="primary"
        disabled={@status == :submitting}
      >
        <.loading :if={@status == :submitting} class="size-4" />
        <.icon :if={@status == :idle} name="hero-tag" class="size-4" />
        {if @status == :submitting, do: "Buying label...", else: "Buy shipping label"}
      </.button>
    </footer>
  </.form>
</.sheet>
```

```elixir
def handle_event("validate", %{"shipment" => _params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end

def handle_event("save", %{"shipment" => _params}, socket) do
  # Kick off the label purchase; flip to :submitting so the button shows a spinner
  {:noreply, assign(socket, status: :submitting)}
end

def handle_info(:label_purchased, socket) do
  {:noreply,
   socket
   |> assign(status: :idle)
   |> Fluxon.close_dialog("shipping-sheet")}
end
```

#### Server-driven close

Lock down dismissal with `prevent_closing` and let the server close the sheet once the workflow finishes.

```heex
<.sheet id="export-sheet" placement="right" class="w-[28rem]" prevent_closing>
  <h3>Export workspace</h3>

  <.form for={%{}} as={:export} phx-submit="start_export">
    <%!-- Radios are plain HTML  -  selection styling is pure CSS via --%>
    <%!-- Tailwind's has-[:checked] variant, so no roundtrip is needed. --%>
    <label
      :for={{label, value} <- @formats}
      class="border has-[:checked]:border-violet-500"
    >
      <input type="radio" name="export[format]" value={value} />
      {label}
    </label>

    <.button type="submit" disabled={@processing?}>Start export</.button>
  </.form>
</.sheet>
```

```elixir
def handle_event("start_export", %{"export" => %{"format" => _format}}, socket) do
  # Kick off the real export here; send {:export_result, result} back when ready
  {:noreply, assign(socket, processing?: true)}
end

def handle_info({:export_result, {:ok, _file}}, socket) do
  {:noreply,
   socket
   |> assign(processing?: false)
   |> Fluxon.close_dialog("export-sheet")}
end
```

#### Sticky header and footer

Lay the sheet out as a flex column with `flex flex-col`, then mark the header and footer as `shrink-0` and let the middle region scroll with `flex-1 overflow-y-auto`.

```heex
<.button phx-click={Fluxon.open_dialog("sticky-sheet")}>Open settings</.button>

<.sheet id="sticky-sheet" placement="right" class="w-96 flex flex-col" hide_close_button>
  <header class="border-b border-base -mx-6 px-6 pb-4 mb-4 shrink-0">
    <h2 class="text-lg font-semibold">Workspace settings</h2>
  </header>

  <div class="flex-1 overflow-y-auto -mx-6 px-6 space-y-3">
    <div :for={i <- 1..15} class="py-3 border-b border-base last:border-0">
      <div class="font-medium">Setting {i}</div>
      <div class="text-sm text-foreground-soft">A short description for this option.</div>
    </div>
  </div>

  <footer class="border-t border-base -mx-6 px-6 pt-4 mt-4 shrink-0 flex justify-end gap-3">
    <.button phx-click={Fluxon.close_dialog("sticky-sheet")}>Cancel</.button>
    <.button variant="solid" color="primary">Save</.button>
  </footer>
</.sheet>
```

#### Navigation drawer

A left-anchored sheet is the canonical app menu. Pair it with a hamburger trigger so navigation collapses neatly on small screens.

```heex
<.button phx-click={Fluxon.open_dialog("nav-drawer")}>
  <.icon name="hero-bars-3" class="size-5" /> Menu
</.button>

<.sheet id="nav-drawer" placement="left" class="w-72">
  <div class="font-semibold text-base mb-6">Acme</div>

  <nav class="space-y-1 text-sm">
    <a href="#" class="flex items-center gap-3 px-2 py-2 rounded-md hover:highlight">
      <.icon name="hero-home" class="size-5" /> Home
    </a>
    <a href="#" class="flex items-center gap-3 px-2 py-2 rounded-md hover:highlight">
      <.icon name="hero-inbox" class="size-5" /> Inbox
    </a>
    <a href="#" class="flex items-center gap-3 px-2 py-2 rounded-md hover:highlight">
      <.icon name="hero-user-group" class="size-5" /> Customers
    </a>
    <a href="#" class="flex items-center gap-3 px-2 py-2 rounded-md hover:highlight">
      <.icon name="hero-cog-6-tooth" class="size-5" /> Settings
    </a>
  </nav>
</.sheet>
```

#### Notification panel

Top-anchored sheets are full width by default. Wrap the body in `max-w-* mx-auto` to keep content readable on wide displays.

```heex
<.button phx-click={Fluxon.open_dialog("notifications-sheet")}>
  <.icon name="hero-bell" class="size-4" /> Notifications
</.button>

<.sheet id="notifications-sheet" placement="top" class="h-auto max-h-[80vh]">
  <div class="max-w-2xl mx-auto">
    <header class="flex items-center justify-between mb-4">
      <h3 class="text-lg font-semibold">Notifications</h3>
      <.button variant="ghost" size="sm">Mark all as read</.button>
    </header>

    <ul class="divide-y divide-base">
      <li class="flex gap-3 py-3">
        <.icon name="hero-check-circle-solid" class="size-5 text-success shrink-0 mt-0.5" />
        <div>
          <div class="text-sm font-medium">Deployment succeeded</div>
          <div class="text-sm text-foreground-softer">main shipped to production 4 minutes ago.</div>
        </div>
      </li>
      <li class="flex gap-3 py-3">
        <.icon name="hero-information-circle-solid" class="size-5 text-info shrink-0 mt-0.5" />
        <div>
          <div class="text-sm font-medium">Weekly digest is ready</div>
          <div class="text-sm text-foreground-softer">12 new comments and 3 mentions this week.</div>
        </div>
      </li>
      <li class="flex gap-3 py-3">
        <.icon name="hero-exclamation-triangle-solid" class="size-5 text-warning shrink-0 mt-0.5" />
        <div>
          <div class="text-sm font-medium">Trial ends in 3 days</div>
          <div class="text-sm text-foreground-softer">Add a payment method to keep your workspace.</div>
        </div>
      </li>
    </ul>
  </div>
</.sheet>
```

#### Mobile action sheet

A bottom sheet with `rounded-t-xl` mirrors the iOS and Android action-sheet pattern. Group the actions semantically: primary actions first, destructive actions on their own surface, and a Cancel that stands clearly apart.

```heex
<.button phx-click={Fluxon.open_dialog("row-actions")}>Row actions</.button>

<.sheet id="row-actions" placement="bottom" class="h-auto rounded-t-xl">
  <div class="max-w-md mx-auto space-y-3">
    <div class="rounded-lg bg-surface shadow-sm divide-y divide-base">
      <button class="w-full flex items-center gap-3 px-4 py-3.5 text-left text-sm">
        <.icon name="hero-share" class="size-5" /> Share
      </button>
      <button class="w-full flex items-center gap-3 px-4 py-3.5 text-left text-sm">
        <.icon name="hero-document-duplicate" class="size-5" /> Duplicate
      </button>
      <button class="w-full flex items-center gap-3 px-4 py-3.5 text-left text-sm">
        <.icon name="hero-archive-box" class="size-5" /> Archive
      </button>
    </div>

    <div class="rounded-lg bg-surface shadow-sm">
      <button class="w-full flex items-center gap-3 px-4 py-3.5 text-left text-sm text-danger">
        <.icon name="hero-trash" class="size-5" /> Delete invoice
      </button>
    </div>

    <.button class="w-full" phx-click={Fluxon.close_dialog("row-actions")}>Cancel</.button>
  </div>
</.sheet>
```

#### Stacked with a modal

Sheets and modals share the same stacking system, so opening a modal on top of a sheet works without extra wiring. Focus, keyboard, and outside-click handling always belong to the topmost dialog.

```heex
<.button phx-click={Fluxon.open_dialog("edit-sheet")}>Edit user</.button>

<.sheet id="edit-sheet" placement="right" class="w-96">
  <h3 class="text-lg font-semibold">Edit user</h3>
  <p class="text-sm text-foreground-soft mt-1">You have unsaved changes.</p>

  <.input name="name" label="Name" value="Jane Doe" />
  <.input name="email" type="email" label="Email" value="jane@acme.com" />

  <div class="flex justify-between gap-3 mt-6">
    <.button color="danger" phx-click={Fluxon.open_dialog("confirm-discard")}>
      Discard
    </.button>
    <.button variant="solid" color="primary">Save</.button>
  </div>
</.sheet>

<.modal id="confirm-discard" class="w-full max-w-sm p-6">
  <h3 class="text-lg font-semibold">Discard changes?</h3>
  <p class="text-sm text-foreground-soft mt-2">
    Your edits will be lost. This cannot be undone.
  </p>

  <div class="flex justify-end gap-3 mt-6">
    <.button phx-click={Fluxon.close_dialog("confirm-discard")}>Keep editing</.button>
    <.button
      variant="solid"
      color="danger"
      phx-click={Fluxon.close_dialog("confirm-discard") |> Fluxon.close_dialog("edit-sheet")}
    >
      Discard
    </.button>
  </div>
</.modal>
```

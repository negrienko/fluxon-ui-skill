# Fluxon.Components.Toast

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.toaster>`.

**Contents**

- API
- Examples: toast

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Toast.html

Renders a toaster container that surfaces transient notifications driven entirely from the server. Toasts stack, auto-dismiss, and survive WebSocket reconnects without losing state.

Toasts are delivered through two complementary server APIs that feed the same on-page toaster, so the choice between them is about transport, not visuals.

#### Setup

Place the toaster exactly once in your app layout, typically `Layouts.app/1` (or whichever function component or template wraps `{@inner_content}`), and pass `@flash`. Keep it out of `root.html.heex`: the LiveView hook can only attach to elements inside the LiveView mount, and live routes need the hook for `send_toast/3` and callback actions.

```heex
<.toaster flash={@flash} />
```

On pages with no LiveView at all (controller-rendered views), the toaster runs in a standalone mode: a small bootstrap mounts the same JavaScript component without a socket, so flash toasts queued with [`Fluxon.put_toast/3`](Fluxon.html#put_toast/3) render with full behavior, including timers, the close button, swipe, and link actions. On live routes the same bootstrap shows flash toasts at page load, before the socket connects; when the LiveView hook mounts it takes over the visible toasts in place, resuming their dismiss timers.

###### Visible toasts do not survive `push_navigate/2`

The toaster mounts inside the LiveView, so a `push_navigate/2` unmounts both the LiveView and the toaster element on screen. Any toasts currently visible at the moment of navigation are dropped, including those queued via `send_toast/3`. Use `put_toast/3` for notifications that must outlive a redirect: the flash payload rides through the navigation and the destination page re-renders the toast.

###### Remove `<.flash_group>`

If your layout still renders Phoenix's stock `<.flash_group flash={@flash} />`, remove it. The toaster replaces it. Keeping both surfaces the internal Fluxon flash key as raw stringified text in the flash group.

#### Choosing a transport

[`Fluxon.put_toast/3`](Fluxon.html#put_toast/3) rides on Phoenix flash so notifications survive navigation across controllers, redirects, and `push_navigate/2`. [`Fluxon.send_toast/3`](Fluxon.html#send_toast/3) pushes events directly into the current LiveView for rich HEEx content and callback actions.

| Function | Survives navigation | Works from controllers | HEEx content | Callback actions |
| --- | --- | --- | --- | --- |
| [`Fluxon.put_toast/3`](Fluxon.html#put_toast/3) | yes | yes | no | no |
| [`Fluxon.send_toast/3`](Fluxon.html#send_toast/3) | no | no | yes | yes |
| [`Fluxon.send_toast_loading/3`](Fluxon.html#send_toast_loading/3) | no | no | yes | yes |
| [`Fluxon.resolve_toast/4`](Fluxon.html#resolve_toast/4) | no | no | yes | yes |

Use `put_toast/3` whenever the response navigates (controller redirects, `push_navigate/2`, `live_redirect`) or comes from a dead view. Use `send_toast/3` when the LiveView stays mounted and you want richer behavior.

#### Usage

##### From a LiveView

```elixir
# Survives push_navigate. The same call works in any handler.
def handle_event("save", _, socket) do
  {:noreply,
   socket
   |> Fluxon.put_toast("Changes saved!", color: :success)
   |> push_navigate(to: ~p"/dashboard")}
end

# Stays in the current LiveView. Supports rich callback actions.
def handle_event("delete", %{"id" => id}, socket) do
  {:noreply,
   Fluxon.send_toast(socket, "Item deleted",
     color: :info,
     action: %{label: "Undo", type: :event, event: "undo", value: %{id: id}})}
end
```

##### From a Controller

```elixir
def create(conn, params) do
  # ... save the record ...
  conn
  |> Fluxon.put_toast("Welcome aboard!", color: :success)
  |> redirect(to: ~p"/dashboard")
end
```

#### Colors

The available colors map to semantic intent. When no color is specified the toast renders in a neutral default style.

```elixir
Fluxon.put_toast(socket, "Heads up",          color: :info)
Fluxon.put_toast(socket, "Saved",             color: :success)
Fluxon.put_toast(socket, "Approaching limit", color: :warning)
Fluxon.put_toast(socket, "Failed to save",    color: :danger)
Fluxon.put_toast(socket, "Just a note")  # neutral default
```

| Color | Use case |
| --- | --- |
| `:info` | Informational nudges, e.g. "New version available". |
| `:success` | Positive confirmations such as "Saved" or "Sent". |
| `:warning` | Non-blocking caution like "Approaching quota". |
| `:danger` | Failures the user should notice, such as "Failed to save". |
| (none) | Neutral output such as "Copied to clipboard". |

Each color also drives an icon shown next to the title. Pass `icon: false` to suppress it on a per-toast basis.

#### Dismissal

A toast can go away through independent triggers, each controlled separately:

- `:dismiss_after` (milliseconds): timer-driven dismissal. Defaults to `4000`. Pass `nil` for persistent toasts.
- `:dismissible`: whether the user can dismiss (close button, swipe, Escape). Defaults to `true`.
- Per-action `:dismiss`: whether clicking an action dismisses the toast. Defaults to `true` per action.

```elixir
# Default: auto-dismiss after 4 seconds.
Fluxon.put_toast(socket, "Saved")

# Custom auto-dismiss timer.
Fluxon.put_toast(socket, "Saved", dismiss_after: 8_000)

# Persistent. Stays until the user dismisses it (or you call dismiss_toast/2).
Fluxon.put_toast(socket, "Important notice", dismiss_after: nil)

# Cannot be dismissed by the user. Typical for loading toasts.
Fluxon.send_toast(socket, "Working...", dismiss_after: nil, dismissible: false)
```

Hovering anywhere on the toaster pauses every running auto-dismiss timer and freezes the progress bar; leaving resumes them. Switching away from the tab pauses the timers too, so a toast is not silently consumed while the page is in the background, and returning resumes them. On touch devices the user can swipe a toast toward its anchored edge to dismiss it (up for top positions, down for bottom positions). Passing the swipe threshold removes the toast, otherwise it animates back into place. Pressing `Escape` while focus is inside the toaster dismisses the newest dismissible toast.

Toasts render above every other overlay, modals and sheets included, and stay interactive there: dismissing a toast, or pressing `Escape` on one, never closes the modal, dropdown, or popover underneath it. `Escape` still reaches that overlay when no toast on screen would take it — nothing left to dismiss, or only non-dismissible ones — so the key is never dead. One keyboard caveat while a modal or sheet is open: its focus trap keeps `Tab` inside the dialog, so a toast is dismissed by pointer or by its own timer until the dialog closes.

#### Action buttons

Each toast can include a single action via `:action` or several via `:actions`. Every action declares a `:type`:

| `:type` | What it does | Required field |
| --- | --- | --- |
| `:event` | Pushes a LiveView event on click | `:event` |
| `:link` | Navigates | one of `:href`, `:navigate`, `:patch` |
| `:dismiss` | Closes the toast, nothing else | (none) |

##### Link actions

Link actions mirror Phoenix LiveView's `<.link>` vocabulary. Pick exactly one of `:href`, `:navigate`, or `:patch`:

```elixir
# Full page load or external URL (plain anchor)
Fluxon.put_toast(socket, "Open the docs",
  action: %{label: "Docs", type: :link, href: "https://hexdocs.pm/..."})

# Cross-LiveView navigation (push_navigate)
Fluxon.put_toast(socket, "Account created",
  action: %{label: "View profile", type: :link, navigate: ~p"/profile"})

# Same-LiveView param update (push_patch)
Fluxon.send_toast(socket, "Filter applied",
  action: %{label: "Clear", type: :link, patch: ~p"/items"})
```

A `:navigate` action performs a client-side `push_navigate`, `:patch` performs a `push_patch`, and `:href` renders a normal anchor. LiveView intercepts the click and drives the navigation, so the action participates in client-side routing automatically.

##### Callback actions (`send_toast/3` only)

```elixir
Fluxon.send_toast(socket, "Item deleted",
  action: %{label: "Undo", type: :event, event: "undo", value: %{id: 42}})
```

Clicking the button pushes the named event to the LiveView, handled in your usual `handle_event/3`. The action auto-dismisses the toast after firing; pass `dismiss: false` to keep it open. As with every LiveView event, an atom-keyed `:value` map arrives string-keyed in `handle_event/3` (`%{id: 42}` becomes `%{"id" => 42}`).

##### Dismiss-only actions

For labeled acknowledgments ("Got it", "OK") that close the toast without any other side effect, use `type: :dismiss`. Pair with `dismissible: false` so the close button is hidden and the labeled button is the single dismiss control; otherwise the toast offers two redundant ways to close.

```elixir
Fluxon.put_toast(socket, "Welcome aboard",
  color: :info,
  description: "Tour the dashboard to get started.",
  dismissible: false,
  action: %{label: "Got it", type: :dismiss, position: :inline})
```

##### Position: inline vs below

Each action's `:position` controls whether it renders in the same row as the title (`:inline`) or stacked below the body (`:below`, the default). Inline actions sit on the right side of the row, before the close button. Inline pairs well with single-line toasts; below works better when there is a description or content.

Position is per-action, so you can mix them:

```elixir
Fluxon.send_toast(socket, "New message",
  description: "From Sam, 2 minutes ago",
  actions: [
    %{label: "Reply", type: :event, event: "reply", variant: "solid", position: :inline},
    %{label: "Mark as read", type: :event, event: "mark_read", variant: "ghost", position: :below}
  ])
```

##### Multiple actions and variants

```elixir
Fluxon.send_toast(socket, "Deploy ready",
  actions: [
    %{label: "Deploy",  type: :event, event: "deploy",  variant: "solid", position: :inline},
    %{label: "Discard", type: :event, event: "discard", variant: "ghost", position: :inline}
  ])
```

Action `:variant` accepts the same values as [`Fluxon.Components.Button`](Fluxon.Components.Button.html): `surface` (default), `outline`, `solid`, `soft`, `ghost`, and `link`. The default `surface` reads as a soft-tinted background with a colored border, coordinated with the toast surface without requiring an explicit color. Actions also accept `:disabled` (boolean) and, for `send_toast/3`, an `:icon` HEEx fragment that renders to the left of the label.

##### Action color

Each action accepts a `:color` (`:info`, `:success`, `:warning`, or `:danger`) that tints every variant: solid background, soft background, surface background and border, ghost text, link text, and the outline's border and text. When omitted, the action inherits the toast's color, so a `:success` toast renders a green action button by default; a neutral toast falls back to the brand primary. The mechanism is the same nested-soft-elevation approach [`Fluxon.Components.Alert`](Fluxon.Components.Alert.html) uses: the toast shadows the soft tokens for its children so the default `surface` button (and any other soft-tinted variant) renders against an elevated tier and pops instead of dissolving into the toast.

```elixir
# Default surface variant plus inherited color: a green coordinated button.
Fluxon.send_toast(socket, "Saved",
  color: :success,
  action: %{label: "View", type: :link, href: ~p"/items/1"})

# Inherits the toast color: a red Retry on a red toast.
Fluxon.send_toast(socket, "Sync failed",
  color: :danger,
  action: %{label: "Retry", type: :event, event: "retry", variant: "solid"})

# Explicit override: a yellow Snooze on a red toast.
Fluxon.send_toast(socket, "Sync failed",
  color: :danger,
  action: %{label: "Snooze", type: :event, event: "snooze",
            variant: "solid", color: :warning})
```

#### Client-side trigger (`phx-click`)

[`Fluxon.send_toast/2`](Fluxon.html#send_toast/2), [`Fluxon.send_toast_loading/2`](Fluxon.html#send_toast_loading/2), [`Fluxon.resolve_toast/3`](Fluxon.html#resolve_toast/3), and [`Fluxon.dismiss_toast/1`](Fluxon.html#dismiss_toast/1) each return a [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) command, so you can show, resolve, or dismiss a toast straight from a `phx-click` with no server round-trip:

```heex
<.button phx-click={Fluxon.send_toast("Copied!", color: :success)}>
  Copy
</.button>
```

Chain with `JS.push/3` to combine an immediate visual confirmation with a real server event:

```heex
<.button phx-click={
  JS.push("save_draft")
  |> Fluxon.send_toast("Saving...", color: :info, dismiss_after: 2_000)
}>
  Save
</.button>
```

HEEx content and icons still work because `~H` evaluates server-side at template render time. The toast payload is embedded as the JS command's detail, so the trust chain matches `send_toast/3`: only the assigns available at template render time are captured. Use the socket form if you need to capture click-time state.

#### Rich content (`send_toast/3` only)

Replace the default title and description block with arbitrary HEEx for custom layouts (avatars, tables, multi-line content, and so on).

```elixir
Fluxon.send_toast(socket, "New follower",
  content: ~H"""
  <div class="flex items-center gap-3">
    <img src={@user.avatar} class="size-8 rounded-full" />
    <div>
      <p class="font-medium">{@user.name}</p>
      <p class="text-sm text-foreground-soft">started following you</p>
    </div>
  </div>
  """)
```

When `:content` is set the title and description are hidden so the custom markup owns the layout. The first positional argument (the title) is still used as the toast's accessible label, so pick a meaningful string.

###### Flash transport rejects HEEx

`put_toast/3` raises if you pass `:content` or a HEEx `:icon` because the flash payload must serialize through a session cookie or signed token. Use `send_toast/3` for any rich content.

#### Loading toasts

For async work, show an indeterminate loading toast and resolve it once the operation completes. The pair models a server-side promise: spin while you work, swap to a final state when done.

```elixir
def handle_event("upload", _, socket) do
  {socket, id} = Fluxon.send_toast_loading(socket, "Uploading...")
  Task.start(fn -> upload_files(socket, id) end)
  {:noreply, socket}
end

def handle_info({:upload_done, id}, socket) do
  {:noreply, Fluxon.resolve_toast(socket, id, "Upload complete!", color: :success)}
end

def handle_info({:upload_failed, id, reason}, socket) do
  {:noreply,
   Fluxon.resolve_toast(socket, id, "Upload failed",
     color: :danger,
     description: reason)}
end
```

Loading toasts default to `dismissible: false` and `dismiss_after: nil`, so they stay visible until you call `resolve_toast/4` or `dismiss_toast/2`. Both defaults can be overridden via opts. Calling `resolve_toast/4` with an unknown id falls through to a fresh `send_toast/3`, so duplicate or late resolutions are harmless.

`:color` is optional on resolve: omit it to keep the toast's current color (handy when only the title or content changes mid-flight, e.g. a progress tick that stays `:loading`), or pass one to flip it (`:loading` to `:success`). The remaining opts behave exactly like `send_toast/3`.

##### Client-kicked loading

[`Fluxon.send_toast_loading/2`](Fluxon.html#send_toast_loading/2) (and its `%JS{}` chain form) returns a [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) command, so a button can pop the spinner at the same instant it dispatches the server event, with no round-trip wait before the toast appears.

```heex
<.button phx-click={
  JS.push("upload") |> Fluxon.send_toast_loading("Uploading...", id: "upload-1")
}>
  Upload
</.button>
```

The server then resolves the same id once the work completes:

```elixir
def handle_event("upload", _, socket) do
  Task.start(fn -> upload_files(socket, "upload-1") end)
  {:noreply, socket}
end

def handle_info({:upload_done, id}, socket) do
  {:noreply, Fluxon.resolve_toast(socket, id, "Upload complete!", color: :success)}
end
```

The JS-command form **requires an explicit `:id`** so the server has a stable handle to resolve against. Passing no id raises [`ArgumentError`](https://hexdocs.pm/elixir/ArgumentError.html) when the command is built. For fire-and-forget loading messages with no later resolution, use [`Fluxon.send_toast/2`](Fluxon.html#send_toast/2) with `color: :loading`.

#### Positions

```heex
<.toaster flash={@flash} position="top-right" />
```

| Position | Use case |
| --- | --- |
| `"top-right"` | Default. Least visually disruptive on desktop layouts. |
| `"bottom-right"` | Common alternative; matches some chat and email apps. |
| `"top-center"` | High-priority alerts that should not be missed. |
| `"bottom-center"` | Mobile-friendly placement within thumb reach. |
| `"top-left"` | Often paired with RTL layouts. |
| `"bottom-left"` | Often paired with RTL layouts. |

Top positions stack new toasts above older ones; bottom positions stack new toasts below.

#### Examples

##### Save and navigate

```elixir
def handle_event("save", params, socket) do
  case Accounts.update_user(socket.assigns.user, params) do
    {:ok, user} ->
      {:noreply,
       socket
       |> Fluxon.put_toast("Profile updated", color: :success)
       |> push_navigate(to: ~p"/users/#{user}")}

    {:error, changeset} ->
      {:noreply, assign(socket, form: to_form(changeset))}
  end
end
```

##### Undo a destructive action

```elixir
def handle_event("delete", %{"id" => id}, socket) do
  item = Repo.get!(Item, id) |> Repo.delete!()

  {:noreply,
   socket
   |> assign(deleted_item: item)
   |> Fluxon.send_toast("Item deleted",
     action: %{label: "Undo", type: :event, event: "restore", value: %{id: item.id}})}
end

def handle_event("restore", %{"id" => id}, socket) do
  {:ok, _} = Items.restore(id)
  {:noreply, Fluxon.send_toast(socket, "Item restored", color: :success)}
end
```

##### Async job with a download link on completion

```elixir
def handle_event("export", _, socket) do
  {socket, id} = Fluxon.send_toast_loading(socket, "Generating report...")
  Reports.async_generate(socket.assigns.current_user, reply_to: self(), toast_id: id)
  {:noreply, socket}
end

def handle_info({:report_ready, id, url}, socket) do
  {:noreply,
   Fluxon.resolve_toast(socket, id, "Report ready",
     color: :success,
     action: %{label: "Download", type: :link, href: url},
     dismiss_after: 30_000)}
end
```

##### Welcome after signup (controller)

```elixir
def create(conn, params) do
  {:ok, user} = Accounts.register_user(params)

  conn
  |> log_in_user(user)
  |> Fluxon.put_toast("Welcome, #{user.name}!", color: :success)
  |> redirect(to: ~p"/dashboard")
end
```

##### Programmatic dismiss

```elixir
# Dismiss a specific toast by id (e.g. after a background event resolves it).
Fluxon.dismiss_toast(socket, "upload-progress")

# Drop every queued (but not yet shown) flash toast.
Fluxon.clear_toasts(socket)
```

#### Limits and gotchas

###### Things to know

- **Place the toaster once, inside your app layout.** Keep it inside the LiveView mount (e.g. `Layouts.app/1`), not in `root.html.heex`, so the hook can attach on live routes; dead-rendered pages are covered by the standalone runtime either way. The hook logs a console warning if it detects more than one toaster on the page.
- **Visible `send_toast/3` toasts do not survive `push_navigate/2`.** The toaster unmounts with the LiveView, so any on-screen toasts at the moment of navigation are dropped. Reach for `put_toast/3` when the notification must persist across a redirect: flash is the only transport that rides through a `push_navigate/2`.
- **Auto-generated IDs are opaque.** Pass an explicit `:id` whenever you intend to reference the toast later with `dismiss_toast/2` or `resolve_toast/4`.
- **Same-id dedup is intentional.** A toast id that is currently visible is silently rejected on re-show. Once dismissed, the same id can appear again, except for flash toasts, whose ids are also recorded per-tab (in `sessionStorage`, ids only) so a cached page restored via the back button does not replay an already-shown toast.


#### Component reference

##### `<.toaster>`

Renders the toaster container that surfaces every toast for the page.

Place this component exactly once in your app layout and pass `@flash` so flash-queued toasts from [`Fluxon.put_toast/3`](Fluxon.html#put_toast/3) surface after navigation. Toasts pushed via [`Fluxon.send_toast/3`](Fluxon.html#send_toast/3) arrive over the live socket and require no additional setup beyond mounting the toaster.

Once shown, a toast persists across LiveView reconnects and DOM patches without flicker, so an unrelated server update never disturbs a toast that is already on screen, and its dismiss timer resumes where it left off after a reconnect. See the module documentation for the full setup, transport, and behavior reference.

#### Attributes

- `id` (`:string`) - Sets the DOM id of the toaster element. Override only if you have a naming collision; otherwise the default `"fluxon-toaster"` is fine.
  Defaults to `"fluxon-toaster"`.
- `flash` (`:map`) - The `@flash` assign from your layout. Required for [`Fluxon.put_toast/3`](Fluxon.html#put_toast/3) to surface toasts after navigation. Forgetting to pass this silently suppresses every flash-queued toast.
  Defaults to `%{}`.
- `position` (`:string`) - Controls where the toast stack is anchored on screen.
    - `"top-right"`: default, least visually disruptive on desktop layouts.
    - `"bottom-right"`: common alternative; matches some chat and email apps.
    - `"top-center"`: high-priority alerts that should not be missed.
    - `"bottom-center"`: mobile-friendly placement within thumb reach.
    - `"top-left"`: often paired with RTL layouts.
    - `"bottom-left"`: often paired with RTL layouts.
  Top positions stack new toasts above older ones; bottom positions stack new toasts below.
  Defaults to `"top-right"`. Must be one of `"bottom-right"`, `"top-right"`, `"top-center"`, `"bottom-center"`, `"top-left"`, or `"bottom-left"`.
- `max_toasts` (`:integer`) - Caps how many toasts are visible at the same time. When the cap is hit and a new toast arrives, the oldest is removed to make room so the new one can enter immediately. Defaults to `5`, which keeps the stack readable on most viewports.
  Defaults to `5`.
- `dismiss_after` (`:integer`) - Sets the default auto-dismiss timer (in milliseconds) used when an individual toast does not specify its own. Pass `nil` for persistent toasts that are only dismissed by user action or programmatically. Defaults to `4000`.
  Defaults to `4000`.
- `class` (`:any`) - Additional Tailwind classes merged onto the toaster container. Use this to override the default width (`max-w-sm`), passing e.g. `max-w-md`, `max-w-lg`, or an arbitrary value like `w-[420px]`. Conflicting Tailwind utilities are resolved so the value you pass always replaces the matching default.
  Defaults to `nil`.

## Examples: toast

Source: https://fluxonui.com/components/toast

Transient notification that stacks, auto-dismisses, and can be swiped to close.

Preview component This component is available as a preview. Its API, behavior, and styling may change in future releases without prior deprecation.

#### Basic

A button pushes an event, the LiveView responds with `Fluxon.send_toast/3`. No client state, no JS.

```elixir
def handle_event("save", _, socket) do
  {:noreply, Fluxon.send_toast(socket, "Saved!")}
end
```

#### Semantic colors

Pass `color: :info | :success | :warning | :danger` to drive the surface tint and the leading icon. Omit `color` for the neutral default; danger toasts are announced assertively for screen readers.

```elixir
Fluxon.send_toast(socket, "New version available", color: :info)
Fluxon.send_toast(socket, "Changes published", color: :success)
Fluxon.send_toast(socket, "Approaching storage limit", color: :warning)
Fluxon.send_toast(socket, "Failed to save changes", color: :danger)
```

#### Title and description

Pass `description:` to render secondary text below the title.

```elixir
Fluxon.send_toast(socket, "Article published",
  color: :success,
  description: "Your article is live and visible to subscribers."
)
```

#### Custom dismiss timer

Override the toaster's default timer with `dismiss_after: 10_000` (milliseconds) when the message needs more reading time. Hovering anywhere on the toaster pauses every running timer.

```elixir
Fluxon.send_toast(socket, "Take your time reading this",
  color: :info,
  dismiss_after: 10_000
)
```

#### Persistent until dismissed

Pass `dismiss_after: nil` to keep the toast visible until it is closed manually, or until `Fluxon.dismiss_toast/2` is called.

```elixir
Fluxon.send_toast(socket, "Scheduled maintenance tonight",
  color: :warning,
  description: "Expect brief downtime between 10pm and 11pm UTC.",
  dismiss_after: nil
)
```

#### Non-dismissible

Set `dismissible: false` to hide the close button. The toast then disappears only on auto-dismiss or via `Fluxon.dismiss_toast/2`.

```elixir
Fluxon.send_toast(socket, "Reconnecting...",
  color: :info,
  dismissible: false,
  dismiss_after: 3_000
)
```

#### Hide the icon

Pass `icon: false` to suppress the leading color icon for a denser, text-only toast.

```elixir
Fluxon.send_toast(socket, "Copied to clipboard", icon: false)
```

#### Link action

Use `type: :link` with `:href`, `:navigate`, or `:patch` to choose how the action navigates: plain anchor, cross-LiveView push, or same-LiveView patch.

```elixir
# :href  -  plain anchor, external URLs or full-page reloads.
Fluxon.send_toast(socket, "Open the docs",
  action: %{label: "Docs", type: :link, href: "https://hexdocs.pm/fluxon"}
)

# :navigate  -  push_navigate, client-side cross-LiveView. The toaster
# (in the root layout) survives; the destination LV mounts fresh.
Fluxon.send_toast(socket, "Account created",
  color: :success,
  action: %{label: "View profile", type: :link, navigate: ~p"/profile"}
)

# :patch  -  push_patch, same LV, URL updates, handle_params/3 runs.
Fluxon.send_toast(socket, "Filter applied",
  color: :info,
  action: %{label: "Reset filter", type: :link, patch: ~p"/items"}
)
```

#### Callback action

An action with `type: :event` pushes the named event back to the LiveView when clicked, then auto-dismisses the toast. The canonical pattern is a destructive action paired with an Undo affordance.

```elixir
def handle_event("delete", %{"id" => id}, socket) do
  {:noreply,
   Fluxon.send_toast(socket, "Item deleted",
     description: "Project moved to trash.",
     action: %{label: "Undo", type: :event, event: "restore", value: %{id: id}}
   )}
end

def handle_event("restore", %{"id" => id}, socket) do
  {:noreply, Fluxon.send_toast(socket, "Restored item ##{id}", color: :success)}
end
```

#### Multiple actions with variants

Pass `actions:` with a list of action maps. Each accepts a Button `variant:` so a primary action can sit next to a quieter secondary one.

```elixir
Fluxon.send_toast(socket, "Deploy ready",
  color: :info,
  description: "Build #4821 passed all checks.",
  actions: [
    %{label: "Deploy", type: :event, event: "deploy", variant: "solid"},
    %{label: "Discard", type: :event, event: "discard", variant: "ghost"}
  ]
)
```

#### Inline action layout

Each action's `position:` controls where it renders. The default is `:below` (stacked under the title). Pass `position: :inline` to place the button in the same row as the title. Pair with `dismissible: false` when the inline action is itself a meaningful close affordance, so the X doesn't crowd the row.

```elixir
Fluxon.send_toast(socket, "User added successfully",
  color: :success,
  dismissible: false,
  action: %{
    label: "View",
    type: :link,
    href: ~p"/users/1",
    position: :inline,
    variant: "solid"
  }
)
```

#### Dismiss-only action

For labeled acknowledgments ("Got it", "OK") that close the toast with no other side effect, use `type: :dismiss`. Pair it with `dismissible: false` so the X is hidden and the labeled button is the only way to close, otherwise you end up with two redundant dismiss controls.

```elixir
Fluxon.send_toast(socket, "Welcome aboard",
  color: :info,
  description: "Tour the dashboard to get started.",
  dismissible: false,
  action: %{label: "Got it", type: :dismiss, position: :inline}
)
```

#### Keep open after action

Action clicks dismiss the toast by default. Pass `dismiss: false` on an action to keep the toast visible after firing, for retry or multi-step flows.

```elixir
Fluxon.send_toast(socket, "Sync failed",
  color: :danger,
  description: "We could not reach the upstream server.",
  action: %{
    label: "Retry",
    type: :event,
    event: "retry_sync",
    dismiss: false,
    variant: "solid"
  }
)
```

#### Rich HEEx content

Pass `content:` with a HEEx fragment to replace the title and description with arbitrary markup (avatars, multi-line layouts, custom widgets). The first argument is still used as the toast's accessible label. `send_toast/3` only.

```elixir
def handle_event("new_follower", _, socket) do
  assigns = %{user: socket.assigns.follower}

  content = ~H"""
  <div class="flex items-center gap-3">
    <img src={@user.avatar_url} class="size-9 rounded-full" />
    <div class="min-w-0">
      <p class="text-sm font-medium text-foreground">{@user.name}</p>
      <p class="text-xs text-foreground-soft">started following you</p>
    </div>
  </div>
  """

  {:noreply,
   Fluxon.send_toast(socket, "New follower",
     content: content,
     action: %{label: "Follow back", type: :event, event: "follow_back", variant: "soft"}
   )}
end
```

#### Loading toast resolved to success

`Fluxon.send_toast_loading/3` shows an indeterminate spinner and returns `{socket, id}`. After the async work completes, `Fluxon.resolve_toast/4` swaps it for a final color and animates the transition.

```elixir
def handle_event("upload", _, socket) do
  {socket, id} = Fluxon.send_toast_loading(socket, "Uploading report...")
  Task.start(fn -> upload_and_notify(self(), id) end)
  {:noreply, socket}
end

def handle_info({:upload_done, id}, socket) do
  {:noreply, Fluxon.resolve_toast(socket, id, "Upload complete!", color: :success)}
end
```

#### Loading toast resolved to error

Same lifecycle, resolved with `:danger` and a `description:` explaining the failure.

```elixir
{:noreply,
 Fluxon.resolve_toast(socket, id, "Payment declined", color: :danger,
   description: "The card was rejected by the issuer."
 )}
```

#### Loading resolved with action

Resolutions accept the same options as `send_toast/3`, including `action:` and a longer `dismiss_after:` so the result stays on screen long enough to click through.

```elixir
{:noreply,
 Fluxon.resolve_toast(socket, id, "Report ready", color: :success,
   action: %{label: "Download", type: :link, href: report_url},
   dismiss_after: 30_000
 )}
```

#### Multi-step progress

Call `resolve_toast/4` repeatedly with `:loading` to update the same toast as work moves through phases, then resolve to a final color when done. One toast changes titles in place instead of stacking a flurry of separate notifications.

```elixir
def handle_event("deploy", _, socket) do
  {socket, id} = Fluxon.send_toast_loading(socket, "Pushing to remote...")
  Process.send_after(self(), {:deploy_step, id, :build}, 1_200)
  {:noreply, socket}
end

def handle_info({:deploy_step, id, :build}, socket) do
  Process.send_after(self(), {:deploy_step, id, :deploy}, 1_200)

  {:noreply,
   Fluxon.resolve_toast(socket, id, "Building image...", color: :loading,
     dismissible: false,
     dismiss_after: nil
   )}
end

def handle_info({:deploy_step, id, :deploy}, socket) do
  Process.send_after(self(), {:deploy_step, id, :done}, 1_200)

  {:noreply,
   Fluxon.resolve_toast(socket, id, "Deploying to staging...", color: :loading,
     dismissible: false,
     dismiss_after: nil
   )}
end

def handle_info({:deploy_step, id, :done}, socket) do
  {:noreply,
   Fluxon.resolve_toast(socket, id, "Live on staging", color: :success,
     description: "https://staging.example.com",
     action: %{label: "Open", type: :link, href: "https://staging.example.com"}
   )}
end
```

#### Custom progress bar

The built-in progress bar tracks the dismiss timer. For real progress (uploads, batched work) render your own bar inside `:content` and call `resolve_toast/4` with `:loading` each tick. When the work finishes, resolve to `:success` with a link to the result.

```elixir
def handle_event("upload_photos", _, socket) do
  total = 12
  {socket, id} = Fluxon.send_toast_loading(socket, "Uploading photos",
    content: progress_content(%{current: 0, total: total}),
    id: "photo-upload"
  )

  Process.send_after(self(), {:photo_step, id, 1, total}, 250)
  {:noreply, socket}
end

def handle_info({:photo_step, id, current, total}, socket) when current < total do
  Process.send_after(self(), {:photo_step, id, current + 1, total}, 250)

  {:noreply,
   Fluxon.resolve_toast(socket, id, "Uploading photos", color: :loading,
     content: progress_content(%{current: current, total: total}),
     dismissible: false,
     dismiss_after: nil
   )}
end

def handle_info({:photo_step, id, total, total}, socket) do
  {:noreply,
   Fluxon.resolve_toast(socket, id, "Upload complete", color: :success,
     description: "#{total} photos added to your album.",
     action: %{label: "View album", type: :link, href: "#", position: :inline}
   )}
end

# Renders the title row + progress bar.
defp progress_content(assigns) do
  ~H"""
  <div class="space-y-2">
    <div class="flex items-center justify-between gap-3">
      <span class="text-sm font-medium text-foreground">Uploading photos</span>
      <span class="text-xs text-foreground-soft tabular-nums">
        {@current} / {@total}
      </span>
    </div>
    <div class="h-1.5 w-full rounded-full bg-foreground/10 overflow-hidden">
      <div
        class="h-full bg-info rounded-full transition-[width] duration-200 ease-out"
        style={"width: " <> Integer.to_string(div(@current * 100, @total)) <> "%"}
      />
    </div>
  </div>
  """
end
```

#### Programmatic dismiss by id

Pass an explicit `:id` when sending the toast, then call `Fluxon.dismiss_toast/2` with that id to close it later from anywhere in your code (background events, scheduled cleanup, etc.).

```elixir
Fluxon.send_toast(socket, "Pinned notification",
  color: :info,
  dismiss_after: nil,
  id: "demo-pinned"
)

# Later, from anywhere with access to the socket:
Fluxon.dismiss_toast(socket, "demo-pinned")
```

#### Client-side trigger

`Fluxon.send_toast/2` returns a `%JS{}` command, so a toast can fire straight from `phx-click` with no server event. Ideal for purely UI feedback ("Copied!", "Saved", "Removed") where the action lives entirely in the browser. The payload is server-rendered at template time, so HEEx content and icons still work the same as the socket form.

```heex
<.button phx-click={Fluxon.send_toast("Copied to clipboard", color: :success)}>
  Copy
</.button>
```

#### Chain a toast with a server event

Compose `Fluxon.send_toast/2` into an existing `JS` pipeline for optimistic feedback. The toast appears immediately while the server event flies in parallel; the server can then send a follow-up toast with the same id to confirm or override the outcome.

```heex
<.button phx-click={
  JS.push("save_draft")
  |> Fluxon.send_toast("Saving draft...",
    color: :info,
    dismiss_after: 1_500,
    id: "draft-save"
  )
}>
  Save draft
</.button>

# Server side: replaces the optimistic toast with a confirmation
# by reusing the same :id.
def handle_event("save_draft", _, socket) do
  # ... persist the draft ...
  {:noreply,
   Fluxon.send_toast(socket, "Draft saved",
     color: :success,
     id: "draft-save"
   )}
end
```

#### Dismiss a toast from a phx-click

`Fluxon.dismiss_toast/1` returns a `%JS{}` command keyed to a toast id. Pair it with a server-shown persistent toast to give the user a way to clear it from anywhere on the page; the dismiss runs entirely in the browser, no round-trip needed.

```heex
# Server pushes a persistent toast with a known id.
def handle_event("show_banner", _, socket) do
  {:noreply,
   Fluxon.send_toast(socket, "New version available",
     color: :info,
     dismiss_after: nil,
     id: "version-banner"
   )}
end

# Anywhere in the template, phx-click closes it without a round-trip.
<.button phx-click={Fluxon.dismiss_toast("version-banner")}>
  Hide it
</.button>
```

#### Stack cap

The toaster caps the visible stack at `max_toasts` (default `5`). When the cap is hit, the oldest toast animates out to make room.

```elixir
# Toaster setup
<.toaster flash={@flash} max_toasts={5} />

# Server side: just call send_toast as fast as you like.
# Anything beyond max_toasts pushes the oldest visible one out.
for i <- 1..8 do
  Fluxon.send_toast(socket, "Notification ##{i}", color: :info)
end
```

#### Custom width

Pass any Tailwind width utility through the `class` attr to override the default `max-w-sm`, for example `max-w-md`, `max-w-lg`, or an arbitrary value like `w-[420px]`.

```heex
<%!-- Append a Tailwind width class and key the toaster by it so
     the element remounts when the value changes. --%>
<.toaster
  id={"fluxon-toaster-" <> (@toaster_width || "sm")}
  flash={@flash}
  class={"max-w-" <> (@toaster_width || "sm")}
/>
```

```elixir
def handle_params(params, _uri, socket) do
  width = params["toaster_width"] || "sm"
  {:noreply, assign(socket, :toaster_width, width)}
end

def handle_event("set_width", %{"width" => width}, socket) do
  {:noreply, push_patch(socket, to: ~p"/components/toast?toaster_width=#{width}")}
end
```

#### Switch position at runtime

The `position` attr drives where the stack anchors. The toaster element opts out of LiveView patching (`phx-update="ignore"`), so swapping an assign will not re-render it. Drive position from a URL parameter and key the toaster element by position; LiveView then tears down the old node and mounts a fresh one.

```heex
<%!-- Key the toaster element by position so it remounts when position
     changes; phx-update="ignore" blocks attribute morphs. --%>
<.toaster
  id={"fluxon-toaster-" <> (@toaster_position || "top-right")}
  flash={@flash}
  position={@toaster_position || "top-right"}
/>
```

```elixir
def handle_params(params, _uri, socket) do
  pos = params["toaster_pos"] || "top-right"
  {:noreply, assign(socket, :toaster_position, pos)}
end

def handle_event("set_position", %{"pos" => pos}, socket) do
  {:noreply, push_patch(socket, to: ~p"/components/toast?toaster_pos=#{pos}")}
end
```

#### Survives push_navigate

`Fluxon.put_toast/3` rides on Phoenix flash, so the toast persists across `push_navigate/2`, controller redirects, and full-page reloads. Reach for it when the response navigates and the notification should follow.

```elixir
def handle_event("save", _, socket) do
  {:noreply,
   socket
   |> Fluxon.put_toast("Profile updated", color: :success)
   |> push_navigate(to: ~p"/dashboard")}
end
```

#### Setup

Mount the toaster exactly once in your root layout and pass `@flash`. Available positions are `top-right` (default), `top-left`, `top-center`, `bottom-right`, `bottom-left`, and `bottom-center`. Top positions stack newer toasts above older ones; bottom positions stack newer below.

```elixir
# lib/my_app_web/components/layouts/app.html.heex
<.toaster flash={@flash} position="top-right" max_toasts={5} dismiss_after={4000} />
```

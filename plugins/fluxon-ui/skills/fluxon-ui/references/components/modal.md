# Fluxon.Components.Modal

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.modal>`.

**Contents**

- API
- Examples: modal

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Modal.html

Renders a modal dialog: an overlay anchored over the page that captures focus until dismissed.

Modals are intended for focused interactions that need the user's full attention, confirmations, forms, detail views, or any flow where the surrounding page should pause while the user works in the dialog. The component manages focus trapping, backdrop dimming, body-scroll locking, stacking when several dialogs are open at once, and enter/leave animations. Visibility is controllable from both the client (via JS commands) and the server (via [`Fluxon.open_dialog/2`](Fluxon.html#open_dialog/2) and [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2)).

###### Modal vs Sheet

Modal and Sheet share the same underlying component and the same API; they only differ in visual presentation and motion. Modals sit centered over the viewport and animate with a scale fade. Sheets slide in from a viewport edge and are better suited for side panels, drawers, and mobile-style bottom sheets. Reach for [`Fluxon.Components.Sheet`](Fluxon.Components.Sheet.html) when the panel should feel attached to an edge; reach for `modal/1` when the dialog should command the center of the screen.

#### Usage

The simplest case opens the modal from a button on the client and closes it through the built-in close button, the Escape key, or a click on the backdrop.

```heex
<.button phx-click={Fluxon.open_dialog("welcome")}>Open</.button>

<.modal id="welcome">
  <h2 class="text-lg font-semibold">Welcome</h2>
  <p>Modal content goes here.</p>

  <.button phx-click={Fluxon.close_dialog("welcome")}>Close</.button>
</.modal>
```

To show the modal as soon as the LiveView mounts, pass `open`:

```heex
<.modal id="onboarding" open>
  Onboarding content
</.modal>
```

#### Opening and Closing

Modals can be controlled from the client, from the server, or from a mix of both. Choose the approach that best matches where the source of truth for visibility lives.

##### Client-Side Control

[`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1) and [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1) return [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) command chains. Use them in `phx-click` (or any `phx-*` JS attribute) to toggle the modal entirely on the client, with no server roundtrip:

```heex
<.button phx-click={Fluxon.open_dialog("settings")}>Settings</.button>

<.modal id="settings">
  <.button phx-click={Fluxon.close_dialog("settings")}>Done</.button>
</.modal>
```

Because both functions return `JS` chains, you can combine them with other commands using the `|>` operator (see the dynamic content example below).

##### Server-Side Control via `open`

The `open` attribute is a declarative binding to a LiveView assign. The modal shows or hides whenever the assign changes:

```heex
<.button phx-click="show-details">Show details</.button>

<.modal id="details" open={@show_details}>
  Details content
</.modal>
```

##### Server-Side Control via Helpers

[`Fluxon.open_dialog/2`](Fluxon.html#open_dialog/2) and [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2) accept a socket and push the state change down to the client without requiring a tracked assign:

```elixir
def handle_event("show-details", _params, socket) do
  {:noreply, Fluxon.open_dialog(socket, "details")}
end

def handle_event("hide-details", _params, socket) do
  {:noreply, Fluxon.close_dialog(socket, "details")}
end
```

###### Reconciling client and server state

When you bind visibility through `open={@show_modal}`, client-side dismissals (Escape, backdrop click, the close button) close the modal in the browser immediately but do not update `@show_modal` on the server. The next render that re-evaluates the assign will reopen the modal, leaving you with a state mismatch.

You have two options:

1. Pair `open={@show_modal}` with `on_close={JS.push("hide_modal")}` so every dismissal pushes a server event that resets the assign. This is the recommended approach for most cases.
2. Set `prevent_closing` to disable all client-side dismissal paths, and close the modal exclusively from server callbacks. Use this when the dialog must not be dismissed mid-flow, for example during a multi-step form or a critical confirmation.

#### Dynamic Content

A single modal instance can be reused to display different content by combining [`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1) with a `JS.push/2` that updates a server assign:

```heex
<.modal id="user-details" on_close={JS.push("reset-user-details")}>
  <div :if={@user_details}>
    <p>ID: {@user_details.id}</p>
    <p>Name: {@user_details.name}</p>
  </div>
</.modal>

<.button phx-click={
  Fluxon.open_dialog("user-details")
  |> JS.push("load-user-details", value: %{user_id: 1})
}>
  View John Doe
</.button>
```

The dialog opens instantly on the client while the server fetches and assigns the details. When the modal closes, `on_close` resets the assign so stale content does not flash on the next open.

For a smoother experience, give the modal a fixed width and render a loading state until the data arrives:

```heex
<.modal id="user-details" class="w-[400px]" on_close={JS.push("reset-user-details")}>
  <div class="min-h-[200px] relative">
    <div :if={!@user_details} class="absolute inset-0 flex items-center justify-center">
      <.loading />
    </div>

    <div :if={@user_details}>
      <p>ID: {@user_details.id}</p>
      <p>Name: {@user_details.name}</p>
    </div>
  </div>
</.modal>
```

#### Placement

The `placement` attribute positions the modal within the viewport. The default, `center`, suits most dialogs; the other options anchor the modal near a viewport edge while keeping a small amount of breathing room around it.

| Placement | Position | Use Case |
| --- | --- | --- |
| `center` | Centered horizontally and vertically | Default. Confirmations, focused forms, detail views. |
| `top` | Near the top, centered horizontally | Notification-style dialogs, command palettes, search overlays. |
| `bottom` | Near the bottom, centered horizontally | Contextual prompts that should stay close to thumb reach on mobile. |
| `left` | Near the left, centered vertically | Compact side panels with breathing room around them. |
| `right` | Near the right, centered vertically | Compact side panels with breathing room around them. |

`center` uses a scale fade; the edge-anchored placements slide in from their edge with a subtle offset. For full-height drawers or full-width banners that go edge-to-edge, use [`Fluxon.Components.Sheet`](Fluxon.Components.Sheet.html).

```heex
<.modal id="search" placement="top" class="w-[480px]">
  <input type="search" placeholder="Search..." class="w-full" />
</.modal>

<.modal id="filters" placement="right" class="w-80">
  <!-- Filter content -->
</.modal>
```

#### Sizing and Scrolling

By default, the modal sizes itself to fit its content and the wrapper scrolls when the content exceeds the viewport height. For larger or more structured layouts, set an explicit width through `class` and let an inner section own the scroll:

```heex
<.modal id="users" class="w-[600px]">
  <header class="border-b border-zinc-100 px-6 py-4">
    <h2 class="text-lg font-semibold">Users</h2>
  </header>

  <div class="max-h-[400px] overflow-y-auto px-6 py-4">
    <div :for={user <- @users} class="py-2">
      <div class="font-medium">{user.name}</div>
      <div class="text-sm text-zinc-600">{user.email}</div>
    </div>
  </div>

  <footer class="border-t border-zinc-100 px-6 py-4 flex justify-end gap-3">
    <.button phx-click={Fluxon.close_dialog("users")}>Cancel</.button>
    <.button>Save</.button>
  </footer>
</.modal>
```

This pattern keeps the header and footer pinned while only the middle section scrolls, which is useful for long lists or dense forms.

#### Stacking

Multiple modals can be open at the same time. The component manages a global stack: the most recently opened modal becomes the foreground (interactive, focus-trapped) and the rest fade into the background, dimmed but still visible. Closing the topmost modal returns focus to whatever held it before that modal opened, and the body scroll lock is released only after the entire stack is empty.

```heex
<.modal id="user-details">
  <h3 class="text-lg font-semibold">User Details</h3>
  <p>Name: {@user.name}</p>

  <.button phx-click={Fluxon.close_dialog("user-details")}>Close</.button>
  <.button phx-click={Fluxon.open_dialog("confirm-delete")} color="red">
    Delete User
  </.button>
</.modal>

<.modal id="confirm-delete">
  <h3 class="text-lg font-semibold">Confirm Deletion</h3>
  <p>This action cannot be undone.</p>

  <.button phx-click={Fluxon.close_dialog("confirm-delete")}>Cancel</.button>
  <.button
    color="red"
    phx-click={
      Fluxon.close_dialog("confirm-delete")
      |> Fluxon.close_dialog("user-details")
      |> JS.push("delete_user", value: %{user_id: @user.id})
    }
  >
    Confirm
  </.button>
</.modal>
```

Because [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1) returns a `JS` chain, you can compose actions that close several modals and push a server event in a single click.

#### Focus

When the modal opens, focus moves to the dialog container itself rather than to the first control, so no control shows a focus ring until the user tabs to one. To place initial focus on a specific control, add the `autofocus` attribute to it:

```heex
<.modal id="new-user" class="w-[400px]">
  <.form for={@form} phx-submit="save_user">
    <.input field={@form[:name]} label="Name" autofocus />
    <.input field={@form[:email]} type="email" label="Email" />
  </.form>
</.modal>
```

While the modal is open, focus stays trapped inside it. `Tab` moves focus to the next focusable element and wraps to the first after reaching the last, while `Shift` + `Tab` moves backward and wraps to the last after the first. When the modal closes, focus returns to the element that had it before the modal opened, which keeps keyboard navigation continuous across open and close. Pressing `Esc` dismisses the topmost modal unless `close_on_esc` is `false` or `prevent_closing` is `true`.

In a stack of open modals, only the foreground modal traps focus and responds to the keyboard. Background modals release the trap until they return to the foreground.

#### Accessible Name

When a modal opens, a screen reader announces it by name. Point `aria-labelledby` at the heading so people know what opened:

```heex
<.modal id="edit-user" aria-labelledby="edit-user-title">
  <h2 id="edit-user-title" class="text-lg font-semibold">Edit user</h2>
  <!-- form fields -->
</.modal>
```

Without a visible heading, write the name in `aria-label`. A modal with neither is announced as just "dialog".

#### Forms

Forms inside a modal work exactly like any other LiveView form. A common pattern is to close the modal from the success branch of the submit handler:

```heex
<.modal id="new-user" class="w-[400px]">
  <.form for={@form} phx-submit="save_user">
    <h2 class="text-lg font-semibold mb-4">New User</h2>

    <.input field={@form[:name]} label="Name" />
    <.input field={@form[:email]} type="email" label="Email" />

    <div class="flex justify-end gap-3 mt-6">
      <.button phx-click={Fluxon.close_dialog("new-user")}>Cancel</.button>
      <.button type="submit" phx-disable-with="Creating...">Create</.button>
    </div>
  </.form>
</.modal>
```

```elixir
def handle_event("save_user", %{"user" => params}, socket) do
  case Accounts.create_user(params) do
    {:ok, _user} ->
      {:noreply,
       socket
       |> put_flash(:info, "User created")
       |> Fluxon.close_dialog("new-user")}

    {:error, changeset} ->
      {:noreply, assign(socket, form: to_form(changeset))}
  end
end
```

#### Animation

The modal fades in and grows a little. Change the speed with a `duration-*` class, turn the animation off with `duration-0`, and change the effect with `data-closed:` classes, which set how it looks while closed:

```heex
<.modal id="search" class="duration-75">...</.modal>
<.modal id="palette" class="duration-0">...</.modal>
<.modal id="notice" class="data-closed:scale-100 data-closed:translate-y-8">...</.modal>
```

The last one slides up instead of growing. See the [Animation guide](animation.html) for easing and more effects.

#### Examples

##### Confirmation Dialog

```heex
<.button phx-click={Fluxon.open_dialog("confirm-archive")} color="red">
  Archive
</.button>

<.modal id="confirm-archive">
  <h3 class="text-lg font-semibold">Archive project?</h3>
  <p class="text-sm text-zinc-600 mt-2">
    You can restore archived projects from the trash within 30 days.
  </p>

  <div class="flex justify-end gap-3 mt-6">
    <.button phx-click={Fluxon.close_dialog("confirm-archive")}>Cancel</.button>
    <.button
      color="red"
      phx-click={
        Fluxon.close_dialog("confirm-archive")
        |> JS.push("archive-project", value: %{id: @project.id})
      }
    >
      Archive
    </.button>
  </div>
</.modal>
```

##### Server-Driven Critical Flow

Use `prevent_closing` together with server-side helpers when the dialog must stay open until the workflow finishes.

```heex
<.modal id="payment" open={@payment_open} prevent_closing class="w-[480px]">
  <h2 class="text-lg font-semibold">Confirm payment</h2>
  <!-- payment form -->
</.modal>
```

```elixir
def handle_event("submit-payment", params, socket) do
  case Payments.charge(params) do
    {:ok, _} ->
      {:noreply,
       socket
       |> assign(:payment_open, false)
       |> Fluxon.close_dialog("payment")}

    {:error, reason} ->
      {:noreply, assign(socket, error: reason)}
  end
end
```

##### Notification-Style Search Bar

```heex
<.modal id="search" placement="top" class="w-[480px]">
  <input
    type="search"
    placeholder="Search the docs..."
    class="w-full"
    phx-keyup="search"
    phx-debounce="200"
  />

  <ul :if={@results != []} class="mt-3 divide-y divide-zinc-100">
    <li :for={result <- @results} class="py-2">
      <a href={result.url} class="block hover:bg-zinc-50">{result.title}</a>
    </li>
  </ul>
</.modal>
```

##### Synced Visibility with `on_close`

```heex
<.modal
  id="profile"
  open={@profile_open}
  on_close={JS.push("close-profile")}
>
  <!-- profile content -->
</.modal>
```

```elixir
def handle_event("close-profile", _params, socket) do
  {:noreply, assign(socket, profile_open: false)}
end
```

##### Custom Backdrop Styling

```heex
<.modal
  id="immersive"
  backdrop_class="bg-zinc-900/90 backdrop-blur-sm"
  hide_close_button
>
  <!-- immersive content with its own dismiss UI -->
  <.button phx-click={Fluxon.close_dialog("immersive")}>Close</.button>
</.modal>
```


#### Component reference

##### `<.modal>`

Renders a modal dialog overlay.

Use this component for focused interactions that should pause the surrounding page, confirmations, forms, detail views, or critical workflows. The modal manages its own focus trap, body-scroll locking, stacking with other open dialogs, and enter/leave animations selected from the `placement` value. Visibility can be driven from the client through [`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1) and [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1), from the server through [`Fluxon.open_dialog/2`](Fluxon.html#open_dialog/2) and [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2), or declaratively through the `open` attribute.

#### Examples

```heex
<.button phx-click={Fluxon.open_dialog("welcome")}>Open</.button>

<.modal id="welcome">
  Modal content
  <.button phx-click={Fluxon.close_dialog("welcome")}>Close</.button>
</.modal>
```

```heex
<.modal id="settings" placement="right" class="w-80">
  <!-- compact side panel -->
</.modal>
```

```heex
<.modal id="confirm" open={@confirm_open} on_close={JS.push("close-confirm")}>
  <!-- synced with @confirm_open -->
</.modal>
```

#### Attributes

- `id` (`:string`) (required) - Unique identifier for the modal. Required to wire up server-side [`Fluxon.open_dialog/2`](Fluxon.html#open_dialog/2) and [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2) calls, and any client-side [`Fluxon.open_dialog/1`](Fluxon.html#open_dialog/1) or [`Fluxon.close_dialog/1`](Fluxon.html#close_dialog/1) chains that target this dialog. Must be unique across every modal and sheet on the page.
- `open` (`:boolean`) - Controls whether the modal is visible. Bind this to a server assign for declarative visibility, or pass `true` to display the modal as soon as the LiveView mounts. When pairing with client-side dismissals, use `on_close` to keep the assign in sync. Defaults to `false`.
  Defaults to `false`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the modal finishes its leave animation. Fires for every dismissal path: server-pushed close, Escape, backdrop click, and the close button.
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run after the modal finishes its enter animation. Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `class` (`:any`) - Additional classes merged onto the inner content container. Use this to set the modal's width or max-width (for example `w-[480px]`), tweak padding, round only certain corners for edge-anchored placements, or override surface colors.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `close_on_esc` (`:boolean`) - Determines whether pressing the Escape key dismisses the modal. Set to `false` when the modal hosts a flow that must be completed before the user moves on, while still allowing programmatic dismissals from the server or from explicit in-content buttons. Defaults to `true`.
  Defaults to `true`.
- `close_on_outside_click` (`:boolean`) - Determines whether clicking the backdrop dismisses the modal. Set to `false` to require the user to dismiss explicitly via the close button or another in-content control, which protects against accidental dismissals when content extends near the viewport edges. Defaults to `true`.
  Defaults to `true`.
- `prevent_closing` (`:boolean`) - Disables every client-side dismissal path at once: Escape key, backdrop click, and the built-in close button (which is also hidden). The dialog stays open until it is closed from the server through [`Fluxon.close_dialog/2`](Fluxon.html#close_dialog/2) or by toggling the `open` assign. Use this for critical workflows like payment confirmations or multi-step forms where mid-flow dismissal would corrupt the state. Defaults to `false`.
  Defaults to `false`.
- `hide_close_button` (`:boolean`) - Hides the built-in close button in the top-right corner. Use this when the content provides its own dismissal UI, when the design calls for a chrome-free overlay, or when dismissal should only happen through a specific action. Other dismissal paths (Escape, backdrop click) still work unless they are individually disabled. Defaults to `false`.
  Defaults to `false`.
- `backdrop_class` (`:string`) - Additional classes merged onto the backdrop element. Useful for changing the overlay color, opacity, or applying a `backdrop-blur-*` utility for a frosted glass effect.
  Defaults to `nil`.
- `placement` (`:string`) - Positions the modal within the viewport and selects the matching enter/leave animation. Defaults to `center`.
    - `center`: Centered horizontally and vertically. Best default for confirmations, forms, and detail views.
    - `top`: Anchored near the top edge with horizontal centering. Good for notification-style dialogs, command palettes, or search overlays.
    - `bottom`: Anchored near the bottom edge with horizontal centering. Good for contextual prompts that should stay close to thumb reach on mobile.
    - `left`: Anchored near the left edge with vertical centering. A compact side panel with breathing room around it.
    - `right`: Anchored near the right edge with vertical centering. Mirror of `left`.
  For edge-to-edge full-height drawers or full-width banners, use [`Fluxon.Components.Sheet`](Fluxon.Components.Sheet.html) instead.
  Defaults to `"center"`. Must be one of `"center"`, `"top"`, `"bottom"`, `"left"`, or `"right"`.
- `aria-labelledby` (`:string`) - The id of the element that names the modal, usually its heading. Screen readers read that name when the modal opens.
  Defaults to `nil`.
- `aria-label` (`:string`) - The modal's name for screen readers. Use it when no visible text names the modal, and `aria-labelledby` when a heading does.
  Defaults to `nil`.

#### Slots

- `inner_block` (required) - Body of the modal. Accepts arbitrary HEEx, including headers, scrollable sections, forms, and footer rows of action buttons. Set explicit dimensions on the inner content through `class` to keep the layout stable when content loads asynchronously.

## Examples: modal

Source: https://fluxonui.com/components/modal

Overlay dialog for focused interactions, with size, placement, and backdrop variants.

#### Basic

Point `aria-labelledby` at the heading, so screen readers announce the modal by its title.

```heex
<.button phx-click={Fluxon.open_dialog("reset-password")}>
  Reset password
</.button>

<.modal
  id="reset-password"
  aria-labelledby="reset-password-title"
  class="w-full max-w-[350px] flex flex-col gap-5 p-8"
>
  <div class="flex flex-col items-center text-center">
    <.icon name="hero-lock-closed" class="size-6 text-foreground-soft" />
    <h3 id="reset-password-title" class="font-medium text-lg mt-3">Reset password</h3>
    <p class="text-sm text-foreground-softer">Enter your email to reset your password.</p>
  </div>

  <.input name="email" type="email" label="Email address" />
  <.button variant="solid">Send reset link</.button>
</.modal>
```

```elixir
# The same dialog can also be opened from the server.
def handle_event("forgot_password", _params, socket) do
  {:noreply, Fluxon.open_dialog(socket, "reset-password")}
end
```

#### Sizes

Set width through `class`: responsive max-widths, fixed pixel widths, or full-width.

```heex
<div>
  <div class="flex flex-wrap gap-4 justify-center">
    <.button phx-click={Fluxon.open_dialog("modal-size-max-w-xl")}>Max width</.button>
    <.button phx-click={Fluxon.open_dialog("modal-size-400px")}>Fixed width</.button>
    <.button phx-click={Fluxon.open_dialog("modal-size-w-full")}>Full width</.button>
  </div>

  <.modal id="modal-size-max-w-xl" class="max-w-xl w-full">
    <h3 class="text-lg font-semibold text-foreground">A responsive max-width modal</h3>
    <p class="text-foreground-softer mt-2">
      This modal uses Tailwind's <code>max-w-xl</code>
      and <code>w-full</code>
      for a responsive layout: full width on small screens, capped at xl on larger ones.
    </p>

    <div class="flex justify-end gap-4 mt-6">
      <.button phx-click={Fluxon.close_dialog("modal-size-max-w-xl")}>Cancel</.button>
      <.button variant="solid">Some action</.button>
    </div>
  </.modal>

  <.modal id="modal-size-400px" class="w-[400px]">
    <h3 class="text-lg font-semibold text-foreground">A fixed-width modal</h3>
    <p class="text-foreground-softer mt-2">
      A fixed 400px width keeps layouts stable across screens.
    </p>

    <div class="flex justify-end gap-4 mt-6">
      <.button phx-click={Fluxon.close_dialog("modal-size-400px")}>Cancel</.button>
      <.button variant="solid">Some action</.button>
    </div>
  </.modal>

  <.modal id="modal-size-w-full" class="w-full">
    <h3 class="text-lg font-semibold text-foreground">A full-width modal</h3>
    <p class="text-foreground-softer mt-2">
      A full-width modal spans the entire viewport. Useful for dense dashboards or long-form editors.
    </p>

    <div class="flex justify-end gap-4 mt-6">
      <.button phx-click={Fluxon.close_dialog("modal-size-w-full")}>Cancel</.button>
      <.button variant="solid">Some action</.button>
    </div>
  </.modal>
</div>
```

#### Placement

Position the modal near any viewport edge. `center` is the default; edge-anchored placements slide in with a subtle offset. For full-height drawers or full-width banners, reach for `Fluxon.Components.Sheet` instead.

```heex
<.button phx-click={Fluxon.open_dialog("modal-placement-top")}>Top</.button>

<.modal id="modal-placement-top" placement="top" class="max-w-md">
  <h3 class="text-lg font-semibold">Top</h3>
  <p>This modal is anchored near the top edge.</p>
</.modal>

<!--
  Available placements:

  center (default), top, bottom, left, right
-->
```

#### Custom backdrop

Override the overlay with `backdrop_class`: blur, blackout, or a tinted color.

```heex
<div>
  <div class="flex flex-wrap gap-4 justify-center">
    <.button phx-click={Fluxon.open_dialog("backdrop-frosted-glass")}>Frosted glass</.button>
    <.button phx-click={Fluxon.open_dialog("backdrop-blackout")}>Blackout</.button>
    <.button phx-click={Fluxon.open_dialog("backdrop-subtle-transparency")}>Light dim</.button>
    <.button phx-click={Fluxon.open_dialog("backdrop-blue")}>Blue tint</.button>
  </div>

  <.modal id="backdrop-frosted-glass" class="max-w-lg" backdrop_class="bg-black/10 backdrop-blur-lg">
    <h3 class="text-lg font-semibold text-foreground">Frosted glass</h3>
    <p class="text-foreground-softer mt-2">
      A subtle dim plus a backdrop blur keeps the page legible while pushing it back.
    </p>
  </.modal>

  <.modal id="backdrop-blackout" class="max-w-lg" backdrop_class="bg-black">
    <h3 class="text-lg font-semibold text-foreground">Blackout</h3>
    <p class="text-foreground-softer mt-2">
      Opaque black hides the page entirely. Good for media viewers and immersive flows.
    </p>
  </.modal>

  <.modal id="backdrop-subtle-transparency" class="max-w-lg" backdrop_class="bg-black/10">
    <h3 class="text-lg font-semibold text-foreground">Light dim</h3>
    <p class="text-foreground-softer mt-2">
      A soft 10% dim keeps the surrounding context fully visible.
    </p>
  </.modal>

  <.modal id="backdrop-blue" class="max-w-lg" backdrop_class="bg-blue-500/30">
    <h3 class="text-lg font-semibold text-foreground">Blue tint</h3>
    <p class="text-foreground-softer mt-2">
      Tint the backdrop with any color to match the brand or signal mood.
    </p>
  </.modal>
</div>
```

#### Animation

Set the speed with `duration-*`, the easing with `ease-*`, and the effect with `data-closed:*`, which is how the modal looks while closed. `duration-0` turns it off. The same classes work on sheets, popovers, tooltips, dropdowns, and the panels of selects and date pickers.

```heex
<.modal id="slide-up" class="data-closed:scale-100 data-closed:translate-y-8">
  Slides up
</.modal>

<.modal id="focus" class="duration-300 data-closed:blur-md">
  Comes into focus
</.modal>

<.modal
  id="spring"
  class="duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] data-closed:scale-75"
>
  Springs open
</.modal>

<.modal id="instant" class="duration-0">
  No animation
</.modal>
```

#### Scrollable layout

Pin a header and footer while letting the middle section scroll. Use `p-0` on the modal and pad each region individually.

```heex
<.modal id="activity" class="p-0 max-w-lg w-full">
  <header class="px-5 py-4 border-b border-base">
    <h3 class="text-base font-semibold">Recent activity</h3>
  </header>

  <main class="overflow-y-auto max-h-[400px] px-5 py-4">
    <!-- Long content here -->
  </main>

  <footer class="px-5 py-3 flex justify-end gap-2 border-t border-base">
    <.button phx-click={Fluxon.close_dialog("activity")} size="sm">Close</.button>
  </footer>
</.modal>
```

#### Confirmation dialog

The classic destructive-action pattern. Compose `close_dialog` with `JS.push` so a single click closes the dialog and dispatches the action.

```heex
<.button color="danger" variant="solid" phx-click={Fluxon.open_dialog("confirm-archive")}>
  Archive project
</.button>

<.modal id="confirm-archive" class="max-w-md">
  <h3 class="text-base font-semibold">Archive project?</h3>
  <p class="text-sm text-foreground-softer mt-1">
    You can restore archived projects from the trash within 30 days.
  </p>

  <.button phx-click={Fluxon.close_dialog("confirm-archive")}>Cancel</.button>
  <.button
    color="danger"
    variant="solid"
    phx-click={
      Fluxon.close_dialog("confirm-archive")
      |> JS.push("archive_project", value: %{id: @project.id})
    }
  >
    Archive
  </.button>
</.modal>
```

```elixir
def handle_event("archive_project", %{"id" => id}, socket) do
  # Archive the project
  {:noreply, put_flash(socket, :info, "Project archived")}
end
```

#### Type-to-confirm delete

A high-friction destructive flow. The submit button stays disabled until the user types the exact phrase and ticks the acknowledgement checkbox.

```heex
<.button color="danger" variant="solid" phx-click={Fluxon.open_dialog("delete-project")}>
  Delete project
</.button>

<.modal id="delete-project" class="w-full max-w-md">
  <.form for={@form} phx-change="validate" phx-submit="confirm">
    <h3 class="text-base font-semibold">Delete {@project.name}?</h3>
    <p class="text-sm text-foreground-softer mt-2">
      This action cannot be undone.
    </p>

    <.input field={@form[:phrase]} label={"Type \"delete #{@project.name}\" to confirm"} />
    <.checkbox field={@form[:ack]} label="I acknowledge this will delete all project data." />

    <.button type="submit" variant="solid" color="danger" disabled={!@confirmable?}>
      Delete project
    </.button>
  </.form>
</.modal>
```

```elixir
def handle_event("validate", %{"deletion" => params}, socket) do
  # Re-evaluate whether the phrase and acknowledgement gate is satisfied
  {:noreply, socket}
end

def handle_event("confirm", _params, socket) do
  # Delete the project, then dismiss the dialog
  {:noreply, Fluxon.close_dialog(socket, "delete-project")}
end
```

#### Form integration

Form bound to a LiveView changeset. `phx-change` validates on every keystroke; `phx-submit` closes the modal on success and shows field-level errors otherwise. `autofocus` on the first field puts the cursor there as soon as the modal opens.

```heex
<.button phx-click={Fluxon.open_dialog("invite-modal")}>Invite teammate</.button>

<.modal id="invite-modal" class="w-full max-w-[440px]">
  <.form for={@form} phx-change="validate" phx-submit="save">
    <.input field={@form[:name]} label="Full name" autofocus />
    <.input field={@form[:email]} type="email" label="Email" />
    <.select field={@form[:role]} label="Role" native options={@roles} />

    <.button type="button" phx-click={Fluxon.close_dialog("invite-modal")}>
      Cancel
    </.button>
    <.button type="submit" variant="solid">Send invite</.button>
  </.form>
</.modal>
```

```elixir
def handle_event("validate", %{"user" => params}, socket) do
  # Re-run validation and reassign the form
  {:noreply, socket}
end

def handle_event("save", %{"user" => _params}, socket) do
  # Send the invite, then dismiss the dialog
  {:noreply, Fluxon.close_dialog(socket, "invite-modal")}
end
```

#### Image lightbox

Pair a dark backdrop with `hide_close_button` and a transparent surface to show media without competing chrome.

```heex
<div>
  <.button phx-click={Fluxon.open_dialog("lightbox")}>View image</.button>

  <.modal
    id="lightbox"
    hide_close_button
    backdrop_class="bg-black/90 backdrop-blur-sm"
    class="bg-transparent shadow-none p-0 w-full max-w-3xl"
  >
    <div class="relative">
      <img
        src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?w=1200&q=80"
        alt="Mountain landscape"
        class="w-full rounded-lg"
      />
      <button
        type="button"
        class="absolute top-3 right-3 rounded-md bg-black/40 hover:bg-black/60 px-2 py-1.5 text-white text-xs flex items-center gap-1.5 transition-colors backdrop-blur"
        phx-click={Fluxon.close_dialog("lightbox")}
        aria-label="Close"
      >
        <.icon name="hero-x-mark" class="size-3.5" /> Esc
      </button>
    </div>
    <p class="text-center text-zinc-300 text-sm mt-3">
      Mountain landscape - photo by Unsplash
    </p>
  </.modal>
</div>
```

#### Command palette

`placement="top"` with a search input and result list. A common pattern for keyboard-first apps.

```heex
<div>
  <.button phx-click={Fluxon.open_dialog("modal-command-palette")}>
    <.icon name="hero-magnifying-glass" class="size-4" />
    <span>Search...</span>
    <kbd class="ml-2 text-[10px] px-1.5 py-0.5 rounded border border-base text-foreground-softer">
      Ctrl K
    </kbd>
  </.button>

  <.modal
    id="modal-command-palette"
    placement="top"
    class="w-full max-w-xl p-0 overflow-hidden bg-surface"
    hide_close_button
  >
    <div class="flex items-center gap-3 px-4 h-12 border-b border-base">
      <.icon name="hero-magnifying-glass" class="size-4 text-foreground-softest" />
      <input
        type="text"
        placeholder="Type a command or search..."
        class="flex-1 bg-transparent outline-none text-sm text-foreground placeholder:text-foreground-softest"
        data-1p-ignore
      />
      <kbd class="text-[10px] px-1.5 py-0.5 rounded border border-base text-foreground-softer">
        Esc
      </kbd>
    </div>

    <div class="max-h-80 overflow-y-auto p-2">
      <div :for={{group, items} <- command_palette_groups()} class="mb-1 last:mb-0">
        <div class="px-2 pt-2 pb-1 text-[10px] font-semibold text-foreground-softer uppercase tracking-wide">
          {group}
        </div>
        <div class="flex flex-col">
          <button
            :for={{cmd, idx} <- Enum.with_index(items)}
            type="button"
            class={[
              "group flex items-center gap-3 px-2 py-1.5 rounded-md text-left text-sm",
              "hover:highlight",
              group == "Suggested" && idx == 0 && "bg-sunken"
            ]}
            phx-click={Fluxon.close_dialog("modal-command-palette")}
          >
            <.icon name={cmd.icon} class="size-4 text-foreground-softer shrink-0" />
            <span class="flex-1 text-foreground truncate">{cmd.label}</span>
            <span :if={cmd.shortcut} class="flex items-center gap-1">
              <kbd
                :for={key <- cmd.shortcut}
                class="text-[10px] px-1 py-0.5 rounded border border-base text-foreground-softer bg-control"
              >
                {key}
              </kbd>
            </span>
          </button>
        </div>
      </div>
    </div>

    <div class="border-t border-base px-3 py-2 flex items-center justify-between text-[11px] text-foreground-softer">
      <div class="flex items-center gap-3">
        <span class="flex items-center gap-1">
          <kbd class="px-1 py-0.5 rounded border border-base">ââ</kbd> Navigate
        </span>
        <span class="flex items-center gap-1">
          <kbd class="px-1 py-0.5 rounded border border-base">Enter</kbd> Select
        </span>
      </div>
      <span>{Enum.sum(Enum.map(command_palette_groups(), fn {_, items} -> length(items) end))} commands</span>
    </div>
  </.modal>
</div>
```

#### Integration setup

Onboarding flow with selectable methods and a conditional input. The Continue button stays disabled until the chosen method is satisfied.

```heex
<.button phx-click={Fluxon.open_dialog("connect-slack")}>Connect Slack</.button>

<.modal id="connect-slack" class="w-full max-w-md">
  <form phx-change="validate" phx-submit="connect">
    <h3 class="text-base font-semibold">Connect Slack</h3>

    <div class="flex flex-col gap-2 mt-4">
      <button :for={m <- @methods} type="button" phx-click="select" phx-value-method={m.value}>
        {m.label}
      </button>
    </div>

    <.input :if={@method == "api_key"} name="api_key" value={@api_key} label="API key" />

    <.button type="submit" variant="solid" disabled={not @can_continue?}>
      Continue
    </.button>
  </form>
</.modal>
```

```elixir
def handle_event("select", %{"method" => method}, socket) do
  # Switch the active connection method
  {:noreply, socket}
end

def handle_event("validate", %{"api_key" => _api_key}, socket) do
  # Update the API key as the user types
  {:noreply, socket}
end

def handle_event("connect", _params, socket) do
  # Kick off the integration, then dismiss the dialog
  {:noreply, Fluxon.close_dialog(socket, "connect-slack")}
end
```

#### Review with inline warning

An inline `<.alert>` shows the consequence the moment the user picks the action, replacing a separate confirmation step. The expandable target row reveals metadata on demand.

```heex
<.button phx-click={Fluxon.open_dialog("move-domain")}>Move domain</.button>

<.modal id="move-domain" class="max-w-xl w-full">
  <h3 class="text-lg font-semibold">Move domain</h3>

  <div class="mt-4">
    <%!-- Comparison list: current row is locked, target row is expandable --%>
    <div>Current env: fluxon / production</div>
    <button type="button" phx-click="toggle">
      Target env: latterly / production
    </button>
    <div :if={@expanded}>
      <%!-- Target environment metadata --%>
    </div>
  </div>

  <.alert color="warning" hide_close class="mt-5">
    The current and target environments are in different zones.
  </.alert>

  <div class="flex justify-end gap-3 mt-6">
    <.button phx-click={Fluxon.close_dialog("move-domain")}>Cancel</.button>
    <.button variant="solid">Move domain</.button>
  </div>
</.modal>
```

```elixir
def handle_event("toggle", _params, socket) do
  # Toggle the expanded state of the target row
  {:noreply, socket}
end
```

#### Multi-step wizard

Multi-step form inside a modal. Each step is validated by its own changeset before Next advances; Previous and clicking any already visited step in the sidebar are always allowed.

```heex
<.modal id="create-project" class="max-w-3xl w-full p-0">
  <div class="flex">
    <aside class="w-48 p-6">
      <ol>
        <li :for={step <- @steps}>
          <button phx-click="goto" phx-value-step={step.number}>
            {step.title}
          </button>
        </li>
      </ol>
    </aside>

    <.form for={@form} phx-submit="next" class="flex-1 p-6">
      <%!-- Render the current step's fields here --%>

      <div class="flex justify-between mt-6">
        <.button :if={@current_step > 1} phx-click="goto" phx-value-step={@current_step - 1}>
          Previous
        </.button>
        <.button type="submit" variant="solid">Next</.button>
      </div>
    </.form>
  </div>
</.modal>
```

```elixir
def handle_event("next", %{"project" => params}, socket) do
  # Validate the current step's changeset, advance on success
  {:noreply, socket}
end

def handle_event("goto", %{"step" => step}, socket) do
  # Jump to an already validated step
  {:noreply, socket}
end
```

#### Loading state

Render the loading visual as the modal's default content so it is on screen the moment the dialog opens. Three variants below: a centered spinner, a layout-matching skeleton, and a streaming bar pulse. Each kicks off a 1.5s server roundtrip before the real content takes over.

```heex
<%!-- The modal renders the skeleton as its default content, so it is --%>
<%!-- on screen the moment Fluxon.open_dialog runs. on_close pushes a --%>
<%!-- reset event so reopening always starts back in the loading state. --%>
<.button phx-click={
  JS.push("load_user", value: %{id: 1}) |> Fluxon.open_dialog("user-details")
}>
  View user
</.button>

<.modal
  id="user-details"
  class="w-[440px]"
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
</.modal>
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

#### Closing behavior

Disable individual dismissal paths with `close_on_esc` and `close_on_outside_click`, or block all of them with `prevent_closing`. The server can always force a close through `Fluxon.close_dialog/2` regardless of these flags.

```heex
<div>
  <div class="flex gap-4 flex-wrap justify-center">
    <.button phx-click={Fluxon.open_dialog("modal-closing-esc")}>Disabled ESC</.button>
    <.button phx-click={Fluxon.open_dialog("modal-closing-outside")}>Disabled outside click</.button>
    <.button phx-click={Fluxon.open_dialog("modal-closing-prevent")}>Prevent all closing</.button>
  </div>

  <.modal class="max-w-md" id="modal-closing-esc" close_on_esc={false}>
    <h3 class="text-lg font-semibold text-foreground">ESC disabled</h3>
    <p class="text-foreground-softer">
      Pressing the Escape key will not dismiss this modal. The backdrop click and close button still work.
    </p>
  </.modal>
  <.modal class="max-w-md" id="modal-closing-outside" close_on_outside_click={false}>
    <h3 class="text-lg font-semibold text-foreground">Outside click disabled</h3>
    <p class="text-foreground-softer">
      Clicking the backdrop will not dismiss this modal. ESC and the close button still work.
    </p>
  </.modal>
  <.modal class="max-w-md" id="modal-closing-prevent" prevent_closing={true}>
    <h3 class="text-lg font-semibold text-foreground">All client closing disabled</h3>
    <p class="text-foreground-softer">
      The close button is also hidden. The dialog can only be closed from the server (or by reloading the page). See the Server-driven flow example below for a working demo.
    </p>
  </.modal>
</div>
```

#### Hide the close button

`hide_close_button` removes the built-in close icon in the top-right corner so the modal can ship its own dismissal UI. ESC and outside-click still work unless they are individually disabled.

```heex
<.modal id="welcome" hide_close_button class="max-w-md text-center">
  <h3 class="text-lg font-semibold">Welcome aboard</h3>
  <p class="text-sm text-foreground-softer mt-2">
    Press ESC, click outside, or use the action below to dismiss.
  </p>

  <.button class="mt-6" phx-click={Fluxon.close_dialog("welcome")}>
    Got it
  </.button>
</.modal>
```

#### Stacked modals

Multiple modals can be open at once. Fluxon tracks the stack: the topmost dialog stays interactive and focus-trapped, the rest dim. Closing the top one returns focus to its previous holder.

```heex
<.button phx-click={Fluxon.open_dialog("user-details")}>Open user</.button>

<.modal id="user-details" class="max-w-md">
  <h3>{@user.name}</h3>

  <.button color="danger" phx-click={Fluxon.open_dialog("confirm-delete")}>
    Delete user
  </.button>
</.modal>

<.modal id="confirm-delete" class="max-w-sm">
  <h3>Delete {@user.name}?</h3>

  <.button phx-click={Fluxon.close_dialog("confirm-delete")}>Cancel</.button>

  <%!-- Close both dialogs and dispatch the action in one chain --%>
  <.button
    color="danger"
    phx-click={
      Fluxon.close_dialog("confirm-delete")
      |> Fluxon.close_dialog("user-details")
      |> JS.push("delete_user", value: %{id: @user.id})
    }
  >
    Confirm delete
  </.button>
</.modal>
```

```elixir
def handle_event("delete_user", %{"id" => _id}, socket) do
  # Delete the user; the server can also pop dialogs off the stack
  {:noreply,
   socket
   |> Fluxon.close_dialog("confirm-delete")
   |> Fluxon.close_dialog("user-details")}
end
```

#### Open from the server

The server can open a modal at any time with `Fluxon.open_dialog/2`: delayed prompts, push notifications, or any flow where the trigger lives in `handle_info/2` rather than a click.

```heex
<.button phx-click="start_countdown">Trigger from server</.button>

<.modal id="surprise-modal">
  <h3>Opened by the server</h3>
</.modal>
```

```elixir
def handle_event("start_countdown", _, socket) do
  Process.send_after(self(), :open_modal, 3_000)
  {:noreply, socket}
end

def handle_info(:open_modal, socket) do
  {:noreply, Fluxon.open_dialog(socket, "surprise-modal")}
end
```

#### Close from the server

Lock down dismissal with `prevent_closing` and let the server close the modal once the workflow finishes.

```heex
<.modal id="payment-modal" prevent_closing class="w-full max-w-md">
  <h3>Confirm payment</h3>

  <.button phx-click="process_payment" disabled={@processing?}>
    Pay $190.00
  </.button>
</.modal>
```

```elixir
def handle_event("process_payment", _, socket) do
  # Kick off the real charge here; send {:payment_result, result} back when ready
  {:noreply, assign(socket, processing?: true)}
end

def handle_info({:payment_result, {:ok, _charge}}, socket) do
  {:noreply,
   socket
   |> assign(processing?: false)
   |> Fluxon.close_dialog("payment-modal")}
end
```

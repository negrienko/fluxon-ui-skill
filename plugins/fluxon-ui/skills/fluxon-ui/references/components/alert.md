# Fluxon.Components.Alert

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.alert>`.

**Contents**

- API
- Examples: alert

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Alert.html

Provides `<.alert>` component for status messages, notifications, and important inline feedback.

Alerts are blocks placed inline in the page that combine a semantic color, a default status icon, optional title and subtitle, an arbitrary content body, and a built-in dismiss button.

###### Alert vs Toast vs Flash

Fluxon offers several ways to communicate status. Pick the one that matches the lifetime and placement of the message:

| Component | Lifetime | Placement | Use Case |
| --- | --- | --- | --- |
| `<.alert>` | Persistent | Inline, in document flow | Page-level notices, form errors, banners that need acknowledgement |
| `<.toast>` | Transient | Floating, auto-dismissed | Brief feedback after an action ("Saved", "Copied") |
| `<.flash>` | Per-request | Anywhere | Phoenix flash messages between requests |

The alert component is not intended to replace Phoenix's `<.flash />` messages. For a consistent aesthetic, apply the alert's styles directly to your flash component.

#### Usage

The simplest alert is a single line of content with the default color:

```heex
<.alert>Your changes have been saved.</.alert>
```

Add a title and a semantic color to call attention to specific outcomes:

```heex
<.alert color="success" title="Profile Updated">
  Your profile changes have been saved successfully.
</.alert>
```

#### Semantic Colors

Each color communicates the nature of the message and sets the background, border, text tones, and default status icon together as a coordinated theme:

```heex
<.alert color="default">Neutral message</.alert>
<.alert color="primary">Branded or featured message</.alert>
<.alert color="info" title="Update Available">A new version is ready to install.</.alert>
<.alert color="success" title="Order Confirmed">Your order has been processed.</.alert>
<.alert color="warning" title="Session Expiring">Your session will expire in 5 minutes.</.alert>
<.alert color="danger" title="Connection Lost">Unable to connect to the server.</.alert>
```

| Color | Default Icon | Use Case |
| --- | --- | --- |
| `default` | Info circle | Neutral system messages with no semantic emphasis |
| `primary` | Info circle | Branded or featured announcements |
| `info` | Info circle | Informational notices, tips, or non-urgent updates |
| `success` | Check circle | Confirmation of successful actions or positive outcomes |
| `warning` | Info circle | Attention-needed states like expiring sessions or limits |
| `danger` | X circle | Errors, critical failures, or destructive consequences |

All colors are tuned for both light and dark modes through the design system's color tokens.

#### Content Structure

Alerts compose optional content regions (title, subtitle, and the main body), so you can scale from a single sentence to a fully structured message.

##### Body only

When neither `title` nor `subtitle` is set, the body sits centered next to the icon on a single visual row:

```heex
<.alert color="success">Your changes have been saved.</.alert>
```

##### Title and body

When a title is present, it occupies the first row and the body wraps onto the second row beneath it:

```heex
<.alert title="Profile Updated" color="success">
  Your profile changes have been saved successfully.
</.alert>
```

##### Title, subtitle, and body

The subtitle renders inline next to the title, well-suited for a category, code, or short context tag:

```heex
<.alert
  color="info"
  title="Scheduled Maintenance"
  subtitle="System Update"
>
  The system will be unavailable on Saturday from 2 AM to 4 AM.
</.alert>
```

#### Icons

Each color has a default status icon. You can replace it with custom markup or hide it entirely.

##### Hide the icon

Use `hide_icon` for compact alerts where the color alone conveys meaning:

```heex
<.alert hide_icon>
  Message without an icon
</.alert>
```

##### Provide a custom icon

The `:icon` slot replaces the default SVG. Use Fluxon's `<.icon>` helper or any inline markup:

```heex
<.alert color="info">
  <:icon>
    <.icon name="hero-bell" class="size-4.5" />
  </:icon>
  You have new notifications.
</.alert>
```

###### Sizing Custom Icons

The default icons render at `size-4.5` (18px). Match this size in custom icons to keep the grid aligned across alerts.

#### Dismissing Alerts

By default, alerts include a close button in the trailing column. Clicking it hides the alert client-side immediately.

##### Non-dismissible alerts

Set `hide_close` for alerts the user must acknowledge through other means (for example, permanent banners or alerts replaced by a server-driven render):

```heex
<.alert color="warning" hide_close>
  This message will remain visible until further notice.
</.alert>
```

##### React to dismissal on the server

Pass a [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) command to `on_close` to run server logic. Your commands execute first; the alert is then hidden client-side:

```heex
<.alert
  color="info"
  on_close={JS.push("dismiss_announcement", value: %{id: @announcement.id})}
>
  We've updated our terms of service.
</.alert>
```

```elixir
def handle_event("dismiss_announcement", %{"id" => id}, socket) do
  {:noreply, mark_announcement_seen(socket, id)}
end
```

#### Action Buttons

The default slot accepts arbitrary content, so you can embed buttons, links, or forms for recovery and follow-up actions:

```heex
<.alert
  color="warning"
  title="Unsaved Changes"
  on_close={JS.push("dismiss_warning")}
>
  You have unsaved changes that will be lost.

  <div class="mt-4 flex gap-2">
    <.button size="xs" phx-click="save_changes">Save Changes</.button>
    <.button size="xs" color="ghost" phx-click="discard_changes">Discard</.button>
  </div>
</.alert>
```

#### Examples

##### Form error banner

Render a top-of-form alert summarizing validation problems:

```heex
<.alert :if={@form.errors != []} color="danger" title="We couldn't save your changes" hide_close>
  Please review the highlighted fields below and try again.
</.alert>
```

##### Trial expiration notice

Surface an actionable warning with an inline upgrade link:

```heex
<.alert
  color="warning"
  title="Trial Ending Soon"
  subtitle={"#{@trial_days_left} days left"}
>
  Upgrade to keep access to advanced features after your trial ends.

  <div class="mt-4">
    <.button size="xs" navigate={~p"/billing/upgrade"}>Upgrade Plan</.button>
  </div>
</.alert>
```

##### Dismissible system announcement

Persist the dismissal on the server so the alert does not return on the next render:

```heex
<.alert
  :if={@show_changelog_notice}
  color="info"
  title="What's new"
  on_close={JS.push("dismiss_changelog_notice")}
>
  We've redesigned the dashboard. Click any widget to learn more.
</.alert>
```

##### Critical connection failure

Combine `hide_close` with a custom icon for an alert the user can't dismiss until the app recovers:

```heex
<.alert color="danger" title="Connection Lost" hide_close>
  <:icon>
    <.icon name="hero-wifi-slash" class="size-4.5" />
  </:icon>
  We're having trouble reaching the server. Reconnecting...
</.alert>
```

##### Maintenance window banner

A persistent informational banner inside a layout:

```heex
<.alert color="info" title="Scheduled Maintenance" subtitle="2:00 AM UTC" hide_close>
  Reports may be temporarily unavailable on Saturday during system updates.
</.alert>
```


#### Component reference

##### `<.alert>`

Renders a single status alert with an optional title, subtitle, status icon, and dismiss button.

Use this to surface feedback inline in the document flow, including confirmations, warnings, errors, and informational notices. Ships with semantic colors, default status icons per color, and a built-in close button that hides the alert client-side and can be extended with custom [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands via `on_close`.

#### Attributes

- `id` (`:string`) - The DOM id of the alert element. Used as the target for the built-in close action and for any external `JS.hide/2` or `JS.show/2` commands that need to address the alert. Defaults to a generated id when omitted.
- `class` (`:any`) - Additional CSS classes appended to the alert root. Merged with the component's base layout classes and color-specific styles, so utilities here override defaults where they conflict.
  Defaults to `nil`.
- `title` (`:string`) - Primary heading rendered above (or beside, when no body is set) the alert content. When provided, the body wraps to a second row beneath the title.
  Defaults to `nil`.
- `subtitle` (`:string`) - Secondary text rendered inline next to the title. Useful for a short context tag like a code, category, or timestamp. The title row is rendered when either `title` or `subtitle` is present.
  Defaults to `nil`.
- `color` (`:string`) - The semantic color of the alert. Sets the background, border, text tones, and default status icon together as a coordinated theme.
    - `default`: neutral surface tones with an info icon. Use for system messages with no semantic emphasis.
    - `primary`: branded soft background with an info icon. Use for featured announcements.
    - `info`: info tones with an info icon. Use for informational notices and tips.
    - `success`: success tones with a check icon. Use to confirm successful actions.
    - `warning`: warning tones with an info icon. Use for attention-needed states like expiring sessions.
    - `danger`: danger tones with an X icon. Use for errors and critical failures.
  Defaults to `"default"`. Must be one of `"default"`, `"primary"`, `"danger"`, `"success"`, `"info"`, or `"warning"`.
- `hide_icon` (`:boolean`) - When true, removes the leading icon column entirely and shifts the body to start at the first column. Use when the color and title already convey meaning without a glyph.
  Defaults to `false`.
- `hide_close` (`:boolean`) - When true, removes the trailing dismiss button. Use for permanent banners or alerts that must be acknowledged through another flow.
  Defaults to `false`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run when the user clicks the dismiss button. Your commands execute first; the alert is then hidden client-side.
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.

#### Slots

- `inner_block` - The main alert body. Accepts plain text or rich content such as buttons, links, or forms for recovery actions. Rendered with color-aware text styling.
- `icon` - Custom markup that replaces the default status icon. When omitted and `hide_icon` is false, an icon matching the chosen color is rendered. Match the default `size-4.5` (18px) bounding box to keep alerts visually aligned.

## Examples: alert

Source: https://fluxonui.com/components/alert

Inline status message with semantic colors, optional icon, title, subtitle, and dismiss.

#### Basic

```heex
<.alert class="w-full max-w-md">Your changes have been saved.</.alert>
```

#### Colors

```heex
<div class="w-full max-w-md space-y-4">
  <.alert>Neutral system message.</.alert>
  <.alert color="primary">Branded or featured announcement.</.alert>
  <.alert color="info">A new version is available.</.alert>
  <.alert color="success">Your order has been processed.</.alert>
  <.alert color="warning">Your session expires in 5 minutes.</.alert>
  <.alert color="danger">Unable to connect to the server.</.alert>
</div>
```

#### With title

```heex
<div class="w-full max-w-md space-y-4">
  <.alert color="success" title="Profile updated">
    Your profile changes have been saved.
  </.alert>

  <.alert color="warning" title="Review required">
    Please double-check the highlighted fields before submitting.
  </.alert>

  <.alert color="danger" title="Payment failed">
    We could not process your card. Try a different payment method.
  </.alert>
</div>
```

#### With title and subtitle

Set `subtitle` to render a short context tag inline next to the title, like a code, category, or timestamp.

```heex
<div class="w-full max-w-md space-y-4">
  <.alert color="info" title="Scheduled maintenance" subtitle="2:00 AM UTC">
    Reports may be temporarily unavailable on Saturday during system updates.
  </.alert>

  <.alert color="warning" title="Trial ending" subtitle="3 days left">
    Upgrade to keep advanced features after your trial.
  </.alert>

  <.alert color="danger" title="Build failed" subtitle="exit 137">
    The runner ran out of memory. Bump the worker tier and retry.
  </.alert>
</div>
```

#### Custom icon

Pass an `:icon` slot to replace the default status glyph. Match the default `size-5` bounding box to keep alerts aligned.

```heex
<.alert color="info" title="What's new">
  <:icon>
    <.icon name="hero-megaphone-solid" class="size-5" />
  </:icon>
  We've redesigned the dashboard. Click any widget to learn more.
</.alert>

<.alert color="warning" title="Pro tip">
  <:icon>
    <.icon name="hero-light-bulb-solid" class="size-5" />
  </:icon>
  Press <kbd>Cmd</kbd>+<kbd>K</kbd> to jump to any project.
</.alert>

<.alert color="primary" title="3 new notifications">
  <:icon>
    <.icon name="hero-bell-solid" class="size-5" />
  </:icon>
  Two pull requests need your review and one deploy is waiting.
</.alert>
```

#### Hide icon

Set `hide_icon` to drop the leading glyph when the color and title already convey meaning.

```heex
<div class="w-full max-w-md space-y-4">
  <.alert color="success" hide_icon>
    Saved.
  </.alert>

  <.alert color="info" title="Tip" hide_icon>
    Hold Shift to multi-select rows in any table.
  </.alert>
</div>
```

#### Persistent (no close)

Use `hide_close` for permanent banners or alerts replaced by a server-driven render.

```heex
<div class="w-full max-w-md space-y-4">
  <.alert color="warning" title="Read-only mode" hide_close>
    You don't have edit access on this workspace.
  </.alert>

  <.alert color="danger" title="Region degraded" hide_close>
    We're investigating elevated error rates in eu-west-2.
  </.alert>
</div>
```

#### With action buttons

The default slot accepts arbitrary HEEx, so you can render buttons or links beneath the body.

```heex
<div class="w-full max-w-md space-y-4">
  <.alert color="warning" title="Unsaved changes">
    Leaving this page will discard your edits.
    <div class="mt-3 flex gap-2">
      <.button size="xs" color="warning" variant="surface">Save changes</.button>
      <.button size="xs" variant="ghost" color="warning">Discard</.button>
    </div>
  </.alert>

  <.alert color="info" title="Session expiring">
    Your session ends in 5 minutes.
    <div class="mt-3">
      <.button size="xs" color="info" variant="surface">Extend session</.button>
    </div>
  </.alert>
</div>
```

#### Server-side dismissal

Pass a `Phoenix.LiveView.JS` command to `on_close`. Your push runs first, then the built-in 200ms fade-and-scale animation hides the alert.

```heex
<.alert
  color="info"
  title="What's new"
  on_close={JS.push("dismiss_announcement", value: %{id: @announcement.id})}
>
  We've updated our terms of service. Review the changes before continuing.
</.alert>
```

```elixir
def handle_event("dismiss_announcement", %{"id" => _id}, socket) do
  # Mark the announcement as dismissed
  {:noreply, socket}
end
```

#### Full-width banner

Drop the rounded corners and side borders with `class` so the alert spans the layout edge to edge.

```heex
<.alert color="info" class="rounded-none border-x-0">
  <div class="text-center flex items-center">
    Special offer: 50% off your first month with code WELCOME50.
    <.button size="xs" variant="surface" color="info" class="ml-2">Learn more</.button>
  </div>
</.alert>
```

#### Form error summary

Top-of-form summary that pairs `danger` with `hide_close` so the user must address the listed errors.

```heex
<div class="w-full max-w-md">
  <.alert color="danger" hide_close title="We couldn't save your changes">
    Please review the highlighted fields below and try again.
    <ul class="mt-2 list-disc list-inside space-y-1">
      <li>Email is required.</li>
      <li>Password must be at least 8 characters.</li>
      <li>Display name cannot be blank.</li>
    </ul>
  </.alert>
</div>
```

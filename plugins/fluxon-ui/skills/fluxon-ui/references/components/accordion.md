# Fluxon.Components.Accordion

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.accordion>`, `<.accordion_item>`.

**Contents**

- API
- Examples: accordion

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Accordion.html

A vertical stack of collapsible sections that lets users expand and collapse panels of related content. Useful for FAQs, settings groups, navigation sub-trees, and any layout where content density needs to stay manageable.

Accordion is a compound component family backed by a small JavaScript controller. The server renders the markup and an initial open/closed state per item, and the controller keeps focus management, keyboard navigation, and item state in sync as the user toggles items or as LiveView patches the DOM. Panel expansion is animated entirely in CSS using a `grid-template-rows` transition, so there is no JavaScript-driven height calculation and rapid toggles cannot glitch mid-animation.

The system has two pieces designed to be used together:

- `accordion/1`: the container that mounts the JavaScript hook and configures the expansion mode (single vs multiple, whether all panels can close at once).
- `accordion_item/1`: a single section with a clickable header and a collapsible panel. The item body is the panel content; an optional `:indicator` slot replaces the default chevron.

A typical structure looks like this:

```elixir
accordion
├── accordion_item
│   ├── :header slot (button label)
│   └── :panel slot (collapsible content)
├── accordion_item
└── accordion_item
```

###### Choosing between `accordion` and `tabs`

Reach for `accordion` when sections are independently useful and several can stay open at once, when the content stack should grow vertically (FAQs, settings groups, filter panels), or when collapsed sections should still hint at what they contain. Reach for [`Fluxon.Components.Tabs`](Fluxon.Components.Tabs.html) when only one panel should be visible at a time and the alternatives are mutually exclusive views of the same area.

#### Usage

Single-section expansion (the default, where opening one item closes any other):

```heex
<.accordion>
  <.accordion_item expanded>
    <:header>What is Fluxon?</:header>
    <:panel>A UI component library for Phoenix LiveView applications.</:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>How do I get started?</:header>
    <:panel>Add Fluxon to your dependencies and follow the installation guide.</:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Where do I report issues?</:header>
    <:panel>Open a ticket in the support portal.</:panel>
  </.accordion_item>
</.accordion>
```

Trigger buttons are keyboard operable. With focus on a trigger, `Space` or `Enter` toggles that section, the up and down arrow keys move focus between triggers (wrapping at the ends and skipping disabled items), and `Home` and `End` jump to the first or last trigger. Only the focused trigger stays in the page tab sequence, so `Tab` steps out of the accordion once the user is done navigating it.

#### Expansion Modes

Two boolean attributes on `accordion/1` shape how the open set behaves. They combine: setting both yields a "one or more" accordion that allows several open items but never zero.

| Attribute | Behavior |
| --- | --- |
| (default) | Only one item can be open at a time. Opening another closes the previous. Use for guided flows or FAQ-style lists where the user is reading one section at a time. |
| `multiple` | Any number of items can be open simultaneously. Use for filter panels, reference checklists, or settings groups that the user wants to compare side by side. |
| `prevent_all_closed` | At least one item must remain open. The last open item ignores close clicks. Use when collapsing the entire panel would leave the user with no context. |

```heex
<.accordion multiple>
  <.accordion_item>
    <:header>Section 1</:header>
    <:panel>Content one.</:panel>
  </.accordion_item>
  <.accordion_item>
    <:header>Section 2</:header>
    <:panel>Content two.</:panel>
  </.accordion_item>
</.accordion>

<.accordion prevent_all_closed>
  <.accordion_item expanded>
    <:header>Always One Open</:header>
    <:panel>This or another section will always be expanded.</:panel>
  </.accordion_item>
  <.accordion_item>
    <:header>Another Section</:header>
    <:panel>More content here.</:panel>
  </.accordion_item>
</.accordion>
```

###### `prevent_all_closed` requires an initial open item

When `prevent_all_closed` is set, render at least one `accordion_item` with `expanded`. If no item starts open, the controller has nothing to keep open and the constraint silently does nothing on the first interaction.

#### Disabled Items

Mark an item as `disabled` to render its trigger with the native `disabled` attribute. The controller refuses to toggle disabled items on click and skips them during arrow-key navigation, but their content stays in the DOM and renders inside the panel as normal.

```heex
<.accordion>
  <.accordion_item>
    <:header>Available</:header>
    <:panel>This section can be opened and closed.</:panel>
  </.accordion_item>
  <.accordion_item disabled>
    <:header>Coming soon</:header>
    <:panel>Locked content. The trigger button cannot be activated.</:panel>
  </.accordion_item>
</.accordion>
```

When a disabled item is rendered with `expanded`, the controller honors the server-rendered state and shows the panel. The user cannot collapse it through the UI, only the server can.

#### Custom Indicator

Each item ships with a chevron that rotates 180 degrees when the item expands. To replace it with a different visual, for example a plus/minus toggle, pass an `:indicator` slot. The slot content sits where the chevron would and inherits the same `data-expanded` style hook from the item, so any rotation, swap, or scale can be wired through Tailwind variants:

```heex
<.accordion>
  <.accordion_item>
    <:header>Custom indicator</:header>
    <:indicator>
      <.icon name="hero-plus" class="size-4 group-data-expanded/accordion-item:hidden" />
      <.icon name="hero-minus" class="size-4 hidden group-data-expanded/accordion-item:block" />
    </:indicator>
    <:panel>Content with a plus/minus indicator instead of the default chevron.</:panel>
  </.accordion_item>
</.accordion>
```

Pass an empty `:indicator` slot to suppress the chevron entirely without providing a replacement.

#### Server-Driven State

The `expanded` boolean on `accordion_item` is the source of truth. On mount and after every LiveView patch, the controller re-reads which items are expanded and rebuilds its open set from the server-rendered DOM, so driving `expanded` from an assign is enough to control the accordion entirely from the server.

```heex
<.accordion id="settings" multiple>
  <.accordion_item expanded={@open_section == :profile}>
    <:header phx-click={JS.push("toggle_section", value: %{section: "profile"})}>
      Profile
    </:header>
    <:panel>
      <.live_component module={ProfileForm} id="profile-form" user={@user} />
    </:panel>
  </.accordion_item>

  <.accordion_item expanded={@open_section == :billing}>
    <:header phx-click={JS.push("toggle_section", value: %{section: "billing"})}>
      Billing
    </:header>
    <:panel>
      <.live_component module={BillingPanel} id="billing" account={@account} />
    </:panel>
  </.accordion_item>
</.accordion>
```

```elixir
def handle_event("toggle_section", %{"section" => section}, socket) do
  section = String.to_existing_atom(section)

  open =
    if socket.assigns.open_section == section, do: nil, else: section

  {:noreply, assign(socket, :open_section, open)}
end
```

###### Local clicks vs server patches

The JavaScript controller updates `data-expanded` on the clicked item immediately, so the UI stays responsive even before a server round trip completes. After each LiveView patch the controller re-reads the server-rendered open state and adopts it, overwriting the optimistic local state. As long as your assign is the source of truth, the local optimistic state and the patched state stay consistent.

#### Examples

An FAQ list with a single section open at a time:

```heex
<.accordion>
  <.accordion_item expanded>
    <:header>How is my data stored?</:header>
    <:panel>All data is encrypted at rest and in transit.</:panel>
  </.accordion_item>
  <.accordion_item>
    <:header>Can I export my data?</:header>
    <:panel>Yes, from Settings &rarr; Account &rarr; Export.</:panel>
  </.accordion_item>
  <.accordion_item>
    <:header>Where do I report a bug?</:header>
    <:panel>Use the support widget in the bottom-right corner of any page.</:panel>
  </.accordion_item>
</.accordion>
```

Settings groups in `multiple` mode where the user can keep several open while comparing options. The `:panel` slot accepts its own `class` to override the default body padding, here removing the right padding to give form controls full width:

```heex
<.accordion multiple class="rounded-base border border-base">
  <.accordion_item class="px-4">
    <:header>Notifications</:header>
    <:panel class="pr-0 space-y-2">
      <.switch name="email_notifications" label="Email" />
      <.switch name="push_notifications" label="Push" />
    </:panel>
  </.accordion_item>
  <.accordion_item class="px-4">
    <:header>Privacy</:header>
    <:panel class="pr-0 space-y-2">
      <.switch name="public_profile" label="Public profile" />
      <.switch name="show_activity" label="Show activity" />
    </:panel>
  </.accordion_item>
  <.accordion_item class="px-4">
    <:header>Integrations</:header>
    <:panel>
      <.button variant="outline" phx-click="connect_github">Connect GitHub</.button>
    </:panel>
  </.accordion_item>
</.accordion>
```

Server-driven exclusive expansion using `phx-click` on the trigger:

```heex
<.accordion id="onboarding">
  <.accordion_item
    :for={step <- @steps}
    expanded={@current_step == step.id}
  >
    <:header phx-click={JS.push("focus_step", value: %{id: step.id})}>
      Step {step.number}: {step.title}
    </:header>
    <:panel>{step.body}</:panel>
  </.accordion_item>
</.accordion>
```

Disabled trial item alongside available ones:

```heex
<.accordion>
  <.accordion_item>
    <:header>Free plan</:header>
    <:panel>Get started with the basics.</:panel>
  </.accordion_item>
  <.accordion_item>
    <:header>Pro plan</:header>
    <:panel>Unlock advanced features.</:panel>
  </.accordion_item>
  <.accordion_item disabled>
    <:header>
      <span>Enterprise plan</span>
      <.badge class="ml-2">Contact sales</.badge>
    </:header>
    <:panel>Custom contracts and dedicated support.</:panel>
  </.accordion_item>
</.accordion>
```

Reacting to section changes on the server by putting `phx-click` on each header. Pair it with an `expanded` assign so the server both records the interaction and drives which panel is open:

```heex
<.accordion id="reports">
  <.accordion_item
    :for={report <- @reports}
    expanded={@active_report == report.id}
  >
    <:header phx-click={JS.push("select_report", value: %{id: report.id})}>
      {report.title}
    </:header>
    <:panel>{report.summary}</:panel>
  </.accordion_item>
</.accordion>
```

```elixir
def handle_event("select_report", %{"id" => id}, socket) do
  active = if socket.assigns.active_report == id, do: nil, else: id
  {:noreply, assign(socket, :active_report, active)}
end
```


#### Component reference

##### `<.accordion>`

Renders the accordion container.

Wraps a list of `accordion_item/1` components, mounts the JavaScript hook that handles toggling and keyboard navigation, and configures the expansion mode (single vs multiple, whether all panels can close at once) for every item inside. Required wrapper for any `accordion_item/1`; items rendered outside an `accordion/1` will not respond to interaction.

#### Attributes

- `id` (`:string`) - Identifier for the accordion container. Auto-generated when omitted. The controller scopes its DOM queries to this element, so nested accordions inside an item panel do not interfere with the outer accordion's state machine.
- `class` (`:any`) - Additional CSS classes merged onto the container. Stacked on top of the base styles, which render a vertical stack with dividers between items, so utilities passed here win.
  Defaults to `nil`.
- `multiple` (`:boolean`) - Allows any number of items to be expanded simultaneously. When `false` (the default), opening one item closes any other open item. Use for filter panels, settings groups, and other contexts where users want to compare several sections at once.
  Defaults to `false`.
- `prevent_all_closed` (`:boolean`) - Refuses to close the last open item, guaranteeing at least one panel is always expanded. Render at least one `accordion_item` with `expanded` so the constraint has something to anchor to. Combine with `multiple` for a "one or more" mode that allows several open items but never zero.
  Defaults to `false`.
- Global attributes are accepted. Additional HTML attributes forwarded to the container element.

#### Slots

- `inner_block` (required) - One or more `accordion_item/1` components. Other content renders too, but only items participate in keyboard navigation and the open/closed state machine.

##### `<.accordion_item>`

Renders one collapsible section inside an `accordion/1`.

The `:header` slot is the trigger label and the `:panel` slot is the collapsible content. The open/closed state is driven by the `expanded` boolean, which is re-read on every LiveView patch. An optional `:indicator` slot replaces the default chevron.

#### Attributes

- `id` (`:string`) - Identifier for this item. Auto-generated when omitted. The id is the key the controller uses to track which items are open. When LiveView patches add or remove items, assigning a stable id (for example one derived from your data) preserves the open set across patches, since ids survive reordering but positions do not.
- `class` (`:any`) - Additional CSS classes merged onto the item wrapper. Useful for per-item borders, backgrounds, or padding that should differ from the rest of the stack.
  Defaults to `nil`.
- `expanded` (`:boolean`) - Controls server-rendered open state and acts as the source of truth re-read on every LiveView patch. Drive this from the same assign that owns the open/closed state in your LiveView (for example `expanded={@open_section == :billing}`) and the controller will follow whatever the server sends. Client-side toggles update the DOM optimistically; the next server patch reasserts whatever the server sends.
  Defaults to `false`.
- `disabled` (`:boolean`) - Renders the trigger with the native `disabled` attribute, makes the controller ignore click events on it, and skips the item during arrow-key navigation. The panel still renders inside the item, so a server-rendered `disabled expanded` item shows its content but the user cannot collapse it through the UI.
  Defaults to `false`.
- Global attributes are accepted. Additional HTML attributes forwarded to the item wrapper element.

#### Slots

- `header` (required) - Content rendered inside the trigger button. Always visible regardless of expansion state. Accepts text, icons, badges, or any inline content; the chevron (or `:indicator` slot) sits to the right of this content.
  Any slot attribute other than `class` is forwarded to the underlying `<button>`. Useful for `phx-click`, `phx-value-*`, custom `data-*` hooks, or extra ARIA properties on the trigger.
    - `class` (string): merged onto the trigger button after the base styles.
- `panel` (required) - Collapsible content shown when the item is expanded. Always present in the DOM (so descendant LiveComponent state survives toggling); visibility is animated via a CSS `grid-template-rows` transition.
    - `class` (string): merged onto the inner content wrapper after the base padding/text styles. Use this to override the default padding (`pr-8 pb-4`), text color, or layout of the panel body.
  Accepts attributes:
    - `class` (`:any`)
- `indicator` - Replacement for the default chevron. Renders to the right of the header label inside the trigger. The item wrapper carries `data-expanded` when open, so any expand/collapse visual can be driven with `group-data-expanded/accordion-item:` Tailwind variants on the slot content. Omit the slot to keep the default rotating chevron, or pass an empty slot body to suppress the chevron entirely.

## Examples: accordion

Source: https://fluxonui.com/components/accordion

Vertical stack of collapsible sections with single or multiple open panels.

#### Basic

```heex
<.accordion>
  <.accordion_item>
    <:header>What is the refund policy?</:header>
    <:panel>
      Request a refund within 15 days of purchase if the product does not meet your needs.
    </:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Can I upgrade my license later?</:header>
    <:panel>
      Yes. Upgrade at any time and pay only the difference between your current and target tier.
    </:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Do you offer technical support?</:header>
    <:panel>
      Email support is included with every plan. Priority response is included with Pro.
    </:panel>
  </.accordion_item>
</.accordion>
```

#### Default expanded item

```heex
<.accordion>
  <.accordion_item expanded>
    <:header>How is my data stored?</:header>
    <:panel>
      All data is encrypted at rest and in transit using AES-256 and TLS 1.3.
    </:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Can I export my data?</:header>
    <:panel>
      Yes. Export everything to JSON or CSV from Settings, Account, Export.
    </:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Where do I report a bug?</:header>
    <:panel>
      Use the support widget in the bottom-right corner of any page.
    </:panel>
  </.accordion_item>
</.accordion>
```

#### Multiple sections open

Use `multiple` to keep several panels open at once.

```heex
<.accordion multiple>
  <.accordion_item expanded>
    <:header>Shipping</:header>
    <:panel>Free standard shipping on orders over $50.</:panel>
  </.accordion_item>

  <.accordion_item expanded>
    <:header>Returns</:header>
    <:panel>Free returns within 30 days.</:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Warranty</:header>
    <:panel>Two-year limited warranty against manufacturing defects.</:panel>
  </.accordion_item>
</.accordion>
```

#### Always one open

`prevent_all_closed` refuses to collapse the last open item, so the panel never goes empty. Pair with an initial `expanded` item.

```heex
<.accordion prevent_all_closed>
  <.accordion_item expanded>
    <:header>Overview</:header>
    <:panel>Try to collapse this item; it stays open.</:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Details</:header>
    <:panel>Opening another item lets the previous one close.</:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Notes</:header>
    <:panel>At least one item is always expanded.</:panel>
  </.accordion_item>
</.accordion>
```

#### Disabled item

Disabled items don't toggle on click and are skipped by arrow-key navigation.

```heex
<.accordion>
  <.accordion_item>
    <:header>Free plan</:header>
    <:panel>Get started with the basics.</:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>Pro plan</:header>
    <:panel>Unlock advanced features and priority support.</:panel>
  </.accordion_item>

  <.accordion_item disabled>
    <:header>Enterprise plan (contact sales)</:header>
    <:panel>Custom contracts and dedicated support.</:panel>
  </.accordion_item>
</.accordion>
```

#### Headers with icons and badges

The `:header` slot accepts any inline content, including icons and badges.

```heex
<.accordion multiple>
  <.accordion_item expanded>
    <:header>
      <span class="flex items-center gap-2">
        <.icon name="hero-rocket-launch" class="size-5 text-primary" />
        <span>Getting started</span>
        <.badge color="success" size="xs">New</.badge>
      </span>
    </:header>
    <:panel>
      Install the package, run the generator, and you are ready to ship in under five minutes.
    </:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>
      <span class="flex items-center gap-2">
        <.icon name="hero-shield-check" class="size-5 text-info" />
        <span>Security</span>
      </span>
    </:header>
    <:panel>
      SOC 2 Type II audited. SSO via SAML and OIDC available on all paid plans.
    </:panel>
  </.accordion_item>

  <.accordion_item>
    <:header>
      <span class="flex items-center gap-2">
        <.icon name="hero-credit-card" class="size-5 text-foreground-softer" />
        <span>Billing</span>
        <.badge color="warning" size="xs">Action needed</.badge>
      </span>
    </:header>
    <:panel>
      Update your payment method before April 30 to avoid an interruption in service.
    </:panel>
  </.accordion_item>
</.accordion>
```

#### Custom indicator

Replace the default chevron by passing an `:indicator` slot. Toggle visuals with the `group-data-expanded/accordion-item` Tailwind variant.

```heex
<.accordion>
  <.accordion_item>
    <:header>What is included in the free trial?</:header>
    <:indicator>
      <.icon
        name="hero-plus"
        class="size-4 text-foreground-softer group-data-expanded/accordion-item:hidden"
      />
      <.icon
        name="hero-minus"
        class="hidden size-4 text-foreground-softer group-data-expanded/accordion-item:block"
      />
    </:indicator>
    <:panel>
      Full access to every feature for 14 days. No credit card required.
    </:panel>
  </.accordion_item>
</.accordion>
```

#### No indicator

Pass an empty `:indicator` slot to suppress the chevron entirely.

```heex
<.accordion>
  <.accordion_item expanded>
    <:header>Read more</:header>
    <:indicator></:indicator>
    <:panel>
      The header reads as a plain link without a chevron.
    </:panel>
  </.accordion_item>
</.accordion>
```

#### Card style

```heex
<.accordion class="space-y-3 divide-y-0">
  <.accordion_item class="rounded-xl border border-base bg-surface px-5">
    <:header class="py-4">What is the refund policy?</:header>
    <:panel class="pr-0 pb-4">
      Request a refund within 15 days of purchase.
    </:panel>
  </.accordion_item>

  <.accordion_item class="rounded-xl border border-base bg-surface px-5">
    <:header class="py-4">Can I upgrade my license later?</:header>
    <:panel class="pr-0 pb-4">
      Yes. Pay only the difference between tiers.
    </:panel>
  </.accordion_item>

  <.accordion_item class="rounded-xl border border-base bg-surface px-5">
    <:header class="py-4">Do you offer technical support?</:header>
    <:panel class="pr-0 pb-4">
      Email support is included with every plan.
    </:panel>
  </.accordion_item>
</.accordion>
```

#### Settings group

Combine `multiple` with per-item class overrides to group form controls into one panel.

```heex
<.accordion multiple class="rounded-xl border border-base bg-surface">
  <.accordion_item class="px-5">
    <:header class="py-4">
      <span class="flex items-center gap-2">
        <.icon name="hero-bell" class="size-5 text-foreground-softer" />
        <span>Notifications</span>
      </span>
    </:header>
    <:panel class="space-y-3 pr-0 pb-4">
      <.switch name="notif_email" label="Email" checked />
      <.switch name="notif_push" label="Push" />
      <.switch name="notif_digest" label="Weekly digest" checked />
    </:panel>
  </.accordion_item>

  <.accordion_item class="px-5">
    <:header class="py-4">
      <span class="flex items-center gap-2">
        <.icon name="hero-lock-closed" class="size-5 text-foreground-softer" />
        <span>Privacy</span>
      </span>
    </:header>
    <:panel class="space-y-3 pr-0 pb-4">
      <.switch name="public_profile" label="Public profile" />
      <.switch name="show_activity" label="Show activity" checked />
    </:panel>
  </.accordion_item>

  <.accordion_item class="px-5">
    <:header class="py-4">
      <span class="flex items-center gap-2">
        <.icon name="hero-link" class="size-5 text-foreground-softer" />
        <span>Integrations</span>
      </span>
    </:header>
    <:panel class="pr-0 pb-4">
      <.button variant="outline" size="sm">Connect GitHub</.button>
    </:panel>
  </.accordion_item>
</.accordion>
```

#### Setup checklist

Several accordions stacked into a longer flow, each one a section.

```heex
<section class="space-y-3">
  <h3 class="text-sm font-semibold text-foreground">Workspace setup</h3>

  <.accordion class="rounded-xl border border-base bg-surface">
    <.accordion_item class="px-5">
      <:header class="py-4">
        <span class="flex flex-1 items-center gap-3">
          <.icon name="hero-check-circle-solid" class="size-5 text-success" />
          <span class="font-medium">Verify your email</span>
          <.badge color="success" class="ml-auto">Ready</.badge>
        </span>
      </:header>
      <:panel class="pr-0 pb-4">
        We sent a confirmation link to your inbox.
      </:panel>
    </.accordion_item>

    <.accordion_item expanded class="px-5">
      <:header class="py-4">
        <span class="flex items-center gap-3">
          <.icon name="hero-arrow-path" class="size-5 text-warning" />
          <span class="font-medium">Invite your teammates</span>
        </span>
      </:header>
      <:panel class="pr-0 pb-4">
        <div class="space-y-3">
          <p class="text-foreground-soft">
            Add teammates by email or share an invite link.
          </p>
          <.input name="invite_email" type="email" placeholder="alex@acme.co">
            <:outer_suffix>
              <.button variant="outline">Send invite</.button>
            </:outer_suffix>
          </.input>
        </div>
      </:panel>
    </.accordion_item>

    <.accordion_item class="px-5">
      <:header class="py-4">
        <span class="flex items-center gap-3">
          <.icon name="hero-ellipsis-horizontal-circle" class="size-5 text-foreground-softer" />
          <span class="font-medium">Choose your plan</span>
        </span>
      </:header>
      <:panel class="pr-0 pb-4">
        Pick a plan before your trial ends.
      </:panel>
    </.accordion_item>
  </.accordion>
</section>

<section class="space-y-3">
  <h3 class="text-sm font-semibold text-foreground">Make it yours</h3>

  <.accordion class="rounded-xl border border-base bg-surface">
    <.accordion_item class="px-5">
      <:header class="py-4">
        <span class="flex items-center gap-3">
          <.icon name="hero-ellipsis-horizontal-circle" class="size-5 text-foreground-softer" />
          <span class="font-medium">Upload your team logo</span>
        </span>
      </:header>
      <:panel class="pr-0 pb-4">SVG or PNG, at least 256Ã256.</:panel>
    </.accordion_item>

    <.accordion_item class="px-5">
      <:header class="py-4">
        <span class="flex items-center gap-3">
          <.icon name="hero-ellipsis-horizontal-circle" class="size-5 text-foreground-softer" />
          <span class="font-medium">Connect a custom domain</span>
        </span>
      </:header>
      <:panel class="pr-0 pb-4">Point a CNAME at app.flux.host.</:panel>
    </.accordion_item>
  </.accordion>
</section>
```

#### Server-driven state

`expanded` is re-read on every LiveView patch, so binding it to an assign makes the server the source of truth.

```heex
<.button_group>
  <.button
    :for={step <- @steps}
    phx-click={JS.push("focus_step", value: %{id: step.id})}
    data-active={@current_step == step.id || nil}
    class="data-active:highlight-strong data-active:font-medium"
  >
    Step {step.number}
  </.button>
</.button_group>

<.accordion id="onboarding">
  <.accordion_item
    :for={step <- @steps}
    id={"onboarding-#{step.id}"}
    expanded={@current_step == step.id}
  >
    <:header phx-click={JS.push("focus_step", value: %{id: step.id})}>
      Step {step.number}: {step.title}
    </:header>
    <:panel>{step.body}</:panel>
  </.accordion_item>
</.accordion>
```

```elixir
def handle_event("focus_step", %{"id" => _id}, socket) do
  # Update the assign that drives `expanded` on each accordion_item
  {:noreply, socket}
end
```

# Fluxon.Components.Dropdown

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.dropdown>`, `<.dropdown_button>`, `<.dropdown_checkbox>`, `<.dropdown_checkbox_group>`, `<.dropdown_custom>`, `<.dropdown_header>`, `<.dropdown_link>`, `<.dropdown_radio>`, `<.dropdown_radio_group>`, `<.dropdown_separator>`, `<.dropdown_submenu_trigger>`.

**Contents**

- API
- Examples: dropdown

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Dropdown.html

A menu of actions and links anchored to a trigger button, with keyboard navigation, hover intent, and nested submenus.

Dropdown is a compound component family. The server renders a toggle, a floating menu panel, and any submenu panels; in the browser the panels are positioned next to their trigger, kept on screen, and animated in and out. The toggle keeps focus the entire time the menu is open: arrow keys move a visible highlight between items rather than moving focus, so the user never loses their place on the trigger.

The system is composed of pieces designed to be used together:

- `dropdown/1`: the container that mounts the JavaScript hook, renders the toggle, the root menu panel, and any submenu panels declared through the `:submenu` slot.
- `dropdown_link/1`: a navigable menu item rendered as a Phoenix `<.link>`. Use for `navigate`, `patch`, or plain `href` items.
- `dropdown_button/1`: an action menu item rendered as a `<button>`. Use for `phx-click` handlers, [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands, and other non-navigation actions.
- `dropdown_submenu_trigger/1`: an item that opens a linked `:submenu` panel. References the submenu by id and shows a right-pointing chevron.
- `dropdown_checkbox/1` and `dropdown_radio/1`: items that turn an option on or off, or pick one option out of several, without closing the menu.
- `dropdown_checkbox_group/1` and `dropdown_radio_group/1`: a set of those items bound to one form field, for filter menus and view settings.
- `dropdown_header/1`: a non-interactive label for a group of items.
- `dropdown_separator/1`: a thin divider between groups.
- `dropdown_custom/1`: an arbitrary content area for avatars, summaries, or any markup that is not a menu item.

A typical structure looks like this:

```elixir
dropdown
├── :toggle slot              (optional; falls back to a default <.button>)
├── dropdown_custom           (optional, header card)
├── dropdown_header           (optional, group label)
├── dropdown_link / dropdown_button   (interactive menu items)
├── dropdown_checkbox / dropdown_radio  (options that stay open on pick)
├── dropdown_checkbox_group / dropdown_radio_group  (options bound to a form field)
├── dropdown_separator        (optional, visual divider)
├── dropdown_submenu_trigger  (optional, opens a submenu)
└── :submenu slot             (one panel per submenu, matched by `id`)
    ├── dropdown_link / dropdown_button
    └── dropdown_submenu_trigger      (submenus can nest indefinitely)
```

###### Choosing between `dropdown` and `popover`

Reach for `dropdown` when the floating panel is a list of menu items: actions, navigation targets, or hierarchical groups that the user picks one of. Dropdown builds the menu pattern for you: a moving highlight, arrow-key navigation between items, and submenu open and close.

Reach for [`Fluxon.Components.Popover`](Fluxon.Components.Popover.html) when the floating panel is arbitrary interactive content: a settings panel with switches, a filter form, a help blurb. Popover does not impose menu semantics or roving highlight.

#### Usage

A dropdown with a default toggle and a few navigation links:

```heex
<.dropdown>
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
  <.dropdown_link navigate={~p"/settings"}>Settings</.dropdown_link>
  <.dropdown_separator />
  <.dropdown_link href={~p"/sign_out"} method="delete">Sign out</.dropdown_link>
</.dropdown>
```

The default toggle renders a [`Fluxon.Components.Button.button/1`](Fluxon.Components.Button.html#button/1) labelled "Menu" with a chevron icon. Pass `label` to change the text, or render a fully custom toggle through the `:toggle` slot. The menu opens on click and stays anchored to the toggle while it is open.

Mix `dropdown_link/1` (navigation) and `dropdown_button/1` (actions) freely. Both take the highlight and participate in keyboard navigation. Activating either kind of item closes the menu and returns focus to the toggle button:

```heex
<.dropdown label="Actions" placement="bottom-end">
  <.dropdown_button phx-click="duplicate">Duplicate</.dropdown_button>
  <.dropdown_button phx-click="archive">Archive</.dropdown_button>
  <.dropdown_separator />
  <.dropdown_button phx-click="delete" phx-confirm="Delete this record?" class="text-danger-foreground">
    Delete
  </.dropdown_button>
</.dropdown>
```

#### Custom Toggle

When the default `<.button>` toggle is not the shape you want, use the `:toggle` slot. The dropdown renders the slot inside a single focusable element that carries the menu behavior and its disabled state, so the toggle can take any shape: an avatar pill, an icon button, a full-width account card. You bring the content and the styling; the dropdown makes it open, close, and respond to the keyboard like a menu button. Style it entirely through the slot's `class`:

```heex
<.dropdown>
  <:toggle class="flex items-center gap-x-2 rounded-lg p-2 hover:highlight">
    <img src={~p"/images/human-avatar-01.png"} alt="User" class="size-6 rounded-lg" />
    <span class="text-sm font-semibold">Emma Johnson</span>
    <.icon name="hero-chevron-down" class="size-4" />
  </:toggle>

  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
  <.dropdown_link navigate={~p"/billing"}>Billing</.dropdown_link>
  <.dropdown_separator />
  <.dropdown_link href={~p"/sign_out"} method="delete">Sign out</.dropdown_link>
</.dropdown>
```

The content must be non-interactive: provide text, icons, images, and layout markup, never a nested button or link, since that would create a second focusable control inside the toggle. The toggle stays a single focusable element with one tab stop. For an icon-only toggle, give it an accessible name with visually hidden text:

```heex
<:toggle class="rounded-md p-1.5 hover:highlight">
  <.icon name="hero-ellipsis-horizontal" class="size-4" />
  <span class="sr-only">Open menu</span>
</:toggle>
```

###### Use either `label` or `:toggle`, not both

When the `:toggle` slot is provided, `label` and `toggle_class` are ignored: the slot supplies the toggle's content and styling. Provide `label` only when relying on the default toggle.

#### Disabled Items

Disabled items are visually dimmed, skipped by `ArrowUp` and `ArrowDown` navigation, and cannot be activated by click, `Enter`, or `Space`. The two kinds of menu items use different attributes because anchor elements do not support the native `disabled` attribute:

```heex
<.dropdown>
  <.dropdown_button>Account</.dropdown_button>
  <.dropdown_button disabled>Upgrade plan</.dropdown_button>
  <.dropdown_separator />
  <.dropdown_link navigate={~p"/settings"}>Settings</.dropdown_link>
  <.dropdown_link navigate={~p"/admin"} data-disabled>Admin panel</.dropdown_link>
</.dropdown>
```

| Item | Disable with | Why |
| --- | --- | --- |
| `dropdown_button/1` | `disabled` | Native HTML attribute on `<button>` |
| `dropdown_link/1` | `data-disabled` | `<a>` has no native `disabled` |
| `dropdown_submenu_trigger/1` | `disabled` | Renders as `<button>` |

Both produce the same visual and behavioral result: dimmed text, no pointer events, and the item is skipped during keyboard navigation.

#### Rich Content

Combine headers, separators, and custom areas to build menus that go beyond a flat list of links. Headers, separators, and custom content are non-interactive: they are skipped by `ArrowUp` and `ArrowDown`, and hovering them clears the current item highlight and closes any open child submenu at the same level.

```heex
<.dropdown class="w-64">
  <.dropdown_custom class="flex items-center p-2">
    <img src={~p"/images/avatar.png"} alt="" class="size-9 rounded-full" />
    <div class="flex flex-col ml-3">
      <span class="text-sm font-medium">Emma Johnson</span>
      <span class="text-xs text-foreground-softer">emma@acme.com</span>
    </div>
  </.dropdown_custom>

  <.dropdown_separator />

  <.dropdown_header>Account</.dropdown_header>
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
  <.dropdown_link navigate={~p"/billing"}>Billing</.dropdown_link>

  <.dropdown_header>Support</.dropdown_header>
  <.dropdown_link navigate={~p"/help"}>Documentation</.dropdown_link>
  <.dropdown_link navigate={~p"/contact"}>Contact us</.dropdown_link>

  <.dropdown_separator />

  <.dropdown_link href={~p"/sign_out"} method="delete" class="text-danger-foreground">
    Sign out
  </.dropdown_link>
</.dropdown>
```

Custom content can hold focusable controls such as buttons and inputs. They are not part of the highlight, so arrow keys still move through the surrounding menu items, and `Tab` reaches them as described in Opening and Closing below.

#### Hover Interaction

Set `open_on_hover` to open the dropdown when the cursor enters the toggle. Moving between the toggle, the menu panel and its submenus keeps it open; moving away from all of them starts the close timer. `hover_open_delay` and `hover_close_delay` add intent buffers to prevent accidental activation:

```heex
<.dropdown open_on_hover hover_open_delay={150} hover_close_delay={250}>
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
  <.dropdown_link navigate={~p"/settings"}>Settings</.dropdown_link>
</.dropdown>
```

Click still toggles the dropdown when `open_on_hover` is enabled, and keyboard activation through `Enter`, `Space`, `ArrowDown`, or `ArrowUp` still works the same way. The hover delays apply only to the cursor path; keyboard activation is immediate.

#### Positioning

The `placement` attribute controls where the menu renders relative to the toggle. When there is not enough room, the panel flips to the opposite side and shifts along the toggle to stay inside the viewport, and a menu taller than the space available is capped and scrolls.

```heex
<.dropdown placement="bottom-end">
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
</.dropdown>

<.dropdown placement="right-start">
  <.dropdown_link navigate={~p"/settings"}>Settings</.dropdown_link>
</.dropdown>
```

| Placement family | When to use |
| --- | --- |
| `bottom-*` | Default for header bars, toolbars, and form-row menus. |
| `top-*` | Triggers near the bottom of the viewport (footers, sticky bars). |
| `right-*` | Sidebars or vertical menus where the panel should expand sideways. |
| `left-*` | Right-aligned triggers where a right-anchored panel would clip. |

The `-start` and `-end` suffixes align the panel to the start or end edge of the trigger along the cross axis, while plain `top`, `bottom`, `left`, and `right` center it.

#### Submenus

Build hierarchical menus with the `:submenu` slot and `dropdown_submenu_trigger/1`. The trigger lives inside the parent menu and references its submenu by id; the submenu panel is declared as a sibling slot, not nested inside the trigger. Submenu panels render beside the root menu rather than inside it, so they can extend past the parent's boundaries without being clipped by `overflow: hidden`.

```heex
<.dropdown>
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
  <.dropdown_link navigate={~p"/settings"}>Settings</.dropdown_link>
  <.dropdown_separator />

  <.dropdown_submenu_trigger submenu="more">More options</.dropdown_submenu_trigger>

  <:submenu id="more">
    <.dropdown_link navigate={~p"/preferences"}>Preferences</.dropdown_link>
    <.dropdown_link navigate={~p"/integrations"}>Integrations</.dropdown_link>
    <.dropdown_link navigate={~p"/notifications"}>Notifications</.dropdown_link>
  </:submenu>
</.dropdown>
```

Each `:submenu` slot needs an `id` that matches the `submenu` attribute of its trigger. A trigger with no matching `:submenu` becomes a regular menu item that does nothing on `ArrowRight`, and a `:submenu` with no trigger is unreachable.

###### Match `submenu` and `id` exactly

The link between trigger and panel is a string equality check on `submenu` and `id`. Typos silently break the relationship: the trigger renders, but pressing `ArrowRight` or hovering it does nothing because there is no panel to open.

Submenus default to `right-start` placement. Override per submenu through the slot's `placement` attribute:

```heex
<:submenu id="more" placement="left-start">
  <!-- Opens to the left of the trigger instead of the right -->
</:submenu>
```

A submenu opens a few pixels clear of its menu, on whichever side it ends up. Change the space with the `--submenu-gap` CSS variable, in `px` or `rem`. Set it on one submenu through the slot's `class`, or on every submenu of a dropdown through `container_class`. A negative value makes the submenu overlap its menu:

```heex
<.dropdown container_class="[--submenu-gap:-8px]">
  ...
</.dropdown>
```

##### Nested Submenus

Submenus can hold their own `dropdown_submenu_trigger/1` items, which reference yet another `:submenu` slot. There is no enforced nesting limit; each level opens and closes independently:

```heex
<.dropdown>
  <.dropdown_submenu_trigger submenu="file">File</.dropdown_submenu_trigger>

  <:submenu id="file">
    <.dropdown_button phx-click="new_file">New</.dropdown_button>
    <.dropdown_submenu_trigger submenu="export">Export</.dropdown_submenu_trigger>
  </:submenu>

  <:submenu id="export">
    <.dropdown_button phx-click="export" phx-value-format="pdf">PDF</.dropdown_button>
    <.dropdown_button phx-click="export" phx-value-format="csv">CSV</.dropdown_button>
  </:submenu>
</.dropdown>
```

When a submenu opens, its parent trigger stays highlighted so the user can see where they came from. Hovering a sibling menu item, a header, a separator, or a custom content area closes any open submenu at the same level. Mouse hover on a submenu trigger uses a 50ms intent delay before opening, which prevents accidental activation when the cursor passes diagonally over the trigger on its way to a sibling.

The way from a trigger to its submenu is forgiving. While the pointer moves from the trigger toward the open submenu, rows it crosses on the way are ignored, and so is any gap between the panels, so a submenu placed a little apart from its menu is still easy to reach. When the pointer stops for a moment or turns away, the row under it takes over as usual. The panel's own padding and the space between items never close anything.

#### Checkbox and Radio Items

Menus often hold settings as well as actions: "Show completed", a sort order, or a set of filters. Checkbox and radio items toggle instead of acting, and they keep the menu open so the user can change several things in a row.

Pick the shape by where the state lives:

| State lives in | Multiple choice | Single choice |
| --- | --- | --- |
| A LiveView assign | `dropdown_checkbox/1` | `dropdown_radio/1` |
| A form field | `dropdown_checkbox_group/1` | `dropdown_radio_group/1` |

Items driven by assigns use `checked` and `phx-click`, and the server's next render updates them. Items bound to a form render hidden inputs, flip right away in the browser, and run the form's `phx-change`, so a filter panel needs no draft state of its own:

```heex
<.form for={@filters} phx-change="preview" phx-submit="apply">
  <.dropdown id="filters" label="Filters">
    <.dropdown_submenu_trigger submenu="status">Status</.dropdown_submenu_trigger>
    <.dropdown_submenu_trigger submenu="sort">Sort</.dropdown_submenu_trigger>
    <.dropdown_separator />
    <.dropdown_custom class="flex gap-2">
      <.button type="button" phx-click={Fluxon.clear_dropdown("filters")}>Reset</.button>
      <.button type="submit" variant="solid">Apply</.button>
    </.dropdown_custom>

    <:submenu id="status">
      <.dropdown_checkbox_group field={@filters[:status]}>
        <:checkbox value="todo" label="To-do" />
        <:checkbox value="done" label="Done" />
      </.dropdown_checkbox_group>
    </:submenu>

    <:submenu id="sort">
      <.dropdown_radio_group field={@filters[:sort]}>
        <:radio value="name" label="Name" />
        <:radio value="date" label="Date" />
      </.dropdown_radio_group>
    </:submenu>
  </.dropdown>
</.form>
```

Set `close_on_select` on an item or group to close the menu after each pick, which suits one-shot choices like a theme switcher.

Each item leads with a checkbox or radio control that matches Fluxon's own inputs. For any other look, set `indicator={false}` and draw your own. The item carries `data-checked` while it is on, so style the row with `data-checked:` and anything inside it with Tailwind's `in-data-checked:` variant. This puts a check mark at the end of the chosen sort order:

```heex
<.dropdown_radio_group field={@view[:sort]} indicator={false}>
  <:radio :for={{value, label} <- [{"name", "Name"}, {"date", "Date"}]} value={value}>
    {label}
    <.icon name="hero-check" class="ml-auto size-4 invisible in-data-checked:visible" />
  </:radio>
</.dropdown_radio_group>
```

The check mark flips as soon as the user picks, before the server answers. `in-data-checked:` matches any ancestor with `data-checked`, so avoid it for a dropdown that sits inside another element carrying that attribute, such as a selected row.

[`Fluxon.clear_dropdown/1`](Fluxon.html#clear_dropdown/1) unchecks every form-bound item in a dropdown and reports the change once per form. A radio group keeps its choice unless it is `deselectable`, since the user could not clear it by hand either, and items driven by assigns are left alone. A native `type="reset"` button does something different: it puts the items back to what the server last rendered.

###### Give a dropdown that re-renders an `id`

Without an `id`, the dropdown generates a new one on every render. LiveView then treats it as a different element and replaces it, which closes an open menu. Checkbox and radio items re-render the dropdown on every pick, whether through `phx-click` or the form's `phx-change`, so give those dropdowns a fixed `id`. The items themselves take stable ids from their `field` or `name`.

#### Opening and Closing

The toggle keeps focus the whole time the menu is open, so opening and moving through the menu never pulls focus away from the trigger. The menu opens when the user clicks the toggle, presses `Enter` or `Space` on it, or presses an arrow key: `ArrowDown` opens with the first enabled item highlighted, and `ArrowUp` opens with the last enabled item highlighted, which reaches the bottom of a long menu in one keystroke. With `open_on_hover` set, moving the cursor onto the toggle opens it too.

While the menu is open, `ArrowDown` and `ArrowUp` move the highlight between enabled items. The highlight does not wrap at the top or bottom, so a held arrow key settles on the first or last item instead of cycling. Disabled items, headers, separators, and custom content are skipped.

The menu closes when the user activates an item (checkbox and radio items excepted), clicks the toggle again, clicks outside the panel, or tabs away. Pressing `Escape` closes every open menu and submenu at once. Both `Escape` and activating an item return focus to the toggle, so the user lands back where they started.

A panel can also hold its own focusable controls through `dropdown_custom/1`: a close button, an input, Reset and Apply buttons. `Tab` from the toggle moves into them in order, `Shift+Tab` from the first one goes back to the toggle, and `Tab` past the last one leaves the dropdown and closes it. Keys pressed on those controls belong to them, so buttons respond to `Space` and `Enter` and inputs take typing. A panel with no such controls closes on `Tab`. If the menu closes while focus is inside it, focus returns to the toggle.

#### Animation

The menu fades in and out. Change the speed with a `duration-*` class, turn the animation off with `duration-0`, and change the effect with `data-closed:` classes, which set how it looks while closed:

```heex
<.dropdown label="Options" class="duration-0">...</.dropdown>
<.dropdown label="Options" class="origin-top-left data-closed:scale-90">...</.dropdown>
```

The last one also grows out of its button. A submenu takes the same classes in its own `class`. See the [Animation guide](animation.html) for easing and more effects.

#### Examples

Row-action menu in a table. The panel flips above its row when there is no room below, so the last rows are never clipped by the page footer:

```heex
<.table>
  <.table_head>
    <:col>Number</:col>
    <:col>Status</:col>
    <:col></:col>
  </.table_head>
  <.table_body>
    <.table_row :for={invoice <- @invoices}>
      <:cell>{invoice.number}</:cell>
      <:cell>{invoice.status}</:cell>
      <:cell>
        <.dropdown id={"invoice-#{invoice.id}-actions"} placement="bottom-end">
          <:toggle class="rounded-md p-1.5 hover:highlight">
            <.icon name="hero-ellipsis-horizontal" class="size-4" />
            <span class="sr-only">Actions for invoice {invoice.number}</span>
          </:toggle>

          <.dropdown_link navigate={~p"/invoices/#{invoice.id}"}>View</.dropdown_link>
          <.dropdown_button phx-click="resend" phx-value-id={invoice.id}>Resend email</.dropdown_button>
          <.dropdown_separator />
          <.dropdown_button
            phx-click="void"
            phx-value-id={invoice.id}
            phx-confirm="Void this invoice?"
            class="text-danger-foreground"
          >
            Void
          </.dropdown_button>
        </.dropdown>
      </:cell>
    </.table_row>
  </.table_body>
</.table>
```

User account menu with an avatar header, grouped sections, and a destructive sign-out action separated from the rest:

```heex
<.dropdown class="w-64" placement="bottom-end">
  <:toggle class="flex items-center gap-2 rounded-full p-1 hover:highlight">
    <img src={@current_user.avatar_url} alt="" class="size-8 rounded-full" />
    <.icon name="hero-chevron-down" class="size-4 text-foreground-softer" />
  </:toggle>

  <.dropdown_custom class="flex flex-col gap-0.5 px-2 py-2">
    <span class="text-sm font-medium">{@current_user.name}</span>
    <span class="text-xs text-foreground-softer">{@current_user.email}</span>
  </.dropdown_custom>

  <.dropdown_separator />

  <.dropdown_header>Account</.dropdown_header>
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
  <.dropdown_link navigate={~p"/billing"}>Billing</.dropdown_link>

  <.dropdown_header>Workspace</.dropdown_header>
  <.dropdown_link navigate={~p"/team"}>Team</.dropdown_link>
  <.dropdown_link navigate={~p"/integrations"}>Integrations</.dropdown_link>

  <.dropdown_separator />

  <.dropdown_link
    href={~p"/sign_out"}
    method="delete"
    class="text-danger-foreground"
  >
    Sign out
  </.dropdown_link>
</.dropdown>
```

Hover-driven nav menu with submenus for a marketing header, where keyboard users can still click or press `Enter` on the toggle:

```heex
<.dropdown open_on_hover hover_open_delay={120} hover_close_delay={200} label="Products">
  <.dropdown_submenu_trigger submenu="cloud">Cloud</.dropdown_submenu_trigger>
  <.dropdown_submenu_trigger submenu="self-hosted">Self-hosted</.dropdown_submenu_trigger>
  <.dropdown_separator />
  <.dropdown_link navigate={~p"/pricing"}>Pricing</.dropdown_link>

  <:submenu id="cloud">
    <.dropdown_link navigate={~p"/cloud/starter"}>Starter</.dropdown_link>
    <.dropdown_link navigate={~p"/cloud/team"}>Team</.dropdown_link>
    <.dropdown_link navigate={~p"/cloud/enterprise"}>Enterprise</.dropdown_link>
  </:submenu>

  <:submenu id="self-hosted">
    <.dropdown_link navigate={~p"/self-hosted/community"}>Community</.dropdown_link>
    <.dropdown_link navigate={~p"/self-hosted/business"}>Business</.dropdown_link>
  </:submenu>
</.dropdown>
```

File menu with [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands wired to actions in the surrounding view:

```heex
<.dropdown label="File">
  <.dropdown_button phx-click={JS.push("file:new")}>New</.dropdown_button>
  <.dropdown_button phx-click={JS.dispatch("editor:save")}>Save</.dropdown_button>
  <.dropdown_separator />

  <.dropdown_submenu_trigger submenu="export-as">Export as</.dropdown_submenu_trigger>

  <:submenu id="export-as">
    <.dropdown_button phx-click="export" phx-value-format="pdf">PDF</.dropdown_button>
    <.dropdown_button phx-click="export" phx-value-format="csv">CSV</.dropdown_button>
    <.dropdown_button phx-click="export" phx-value-format="json">JSON</.dropdown_button>
  </:submenu>

  <.dropdown_separator />
  <.dropdown_button phx-click={JS.dispatch("editor:close")}>Close window</.dropdown_button>
</.dropdown>
```

Live filter menu whose toggle counts the active filters. Each facet sits in a submenu, every pick filters the list through `phx-change`, and there is no Apply step:

```heex
<.form for={@filters} phx-change="filter">
  <.dropdown id="account-filters" class="w-56">
    <:toggle class="h-9 gap-2 rounded-lg border border-base px-3 text-sm hover:highlight">
      <.icon name="hero-funnel" class="size-4" /> Filter
      <span :if={@filter_count > 0} class="rounded border border-base px-1 text-xs">
        {@filter_count}
      </span>
    </:toggle>

    <.dropdown_submenu_trigger submenu="filter-status">Status</.dropdown_submenu_trigger>
    <.dropdown_submenu_trigger submenu="filter-plan">Plan</.dropdown_submenu_trigger>

    <:submenu id="filter-status">
      <.dropdown_checkbox_group field={@filters[:status]}>
        <:checkbox value="active" label="Active" />
        <:checkbox value="at_risk" label="At risk" />
        <:checkbox value="churned" label="Churned" />
      </.dropdown_checkbox_group>
    </:submenu>

    <:submenu id="filter-plan">
      <.dropdown_radio_group field={@filters[:plan]} deselectable>
        <:radio value="starter" label="Starter" />
        <:radio value="enterprise" label="Enterprise" />
      </.dropdown_radio_group>
    </:submenu>
  </.dropdown>

  <.button
    :if={@filter_count > 0}
    type="button"
    phx-click={Fluxon.clear_dropdown("account-filters")}
  >
    Clear
  </.button>
</.form>
```

```elixir
def handle_event("filter", %{"filters" => params}, socket) do
  status = Enum.reject(params["status"] || [], &(&1 == ""))
  plan = if params["plan"] in [nil, ""], do: nil, else: params["plan"]
  filters = %{"status" => status, "plan" => plan}

  {:noreply,
   assign(socket,
     filters: to_form(filters, as: :filters),
     filter_count: length(status) + if(plan, do: 1, else: 0),
     accounts: Accounts.list(filters)
   )}
end
```

#### Server-Side Control

Give a dropdown an `id` to open, close, toggle, or clear it from anywhere, without a reference to its toggle. In a template, [`Fluxon.open_dropdown/1`](Fluxon.html#open_dropdown/1), [`Fluxon.close_dropdown/1`](Fluxon.html#close_dropdown/1), [`Fluxon.toggle_dropdown/1`](Fluxon.html#toggle_dropdown/1), and [`Fluxon.clear_dropdown/1`](Fluxon.html#clear_dropdown/1) return [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands:

```heex
<.button phx-click={Fluxon.open_dropdown("account-menu")}>Open account menu</.button>

<.dropdown id="account-menu">
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
</.dropdown>
```

From a LiveView handler, pass the socket instead:

```elixir
def handle_event("sign_out", _params, socket) do
  {:noreply, Fluxon.close_dropdown(socket, "account-menu")}
end
```

The helpers send the `fluxon:dropdown:open`, `fluxon:dropdown:close`, `fluxon:dropdown:toggle`, and `fluxon:dropdown:clear` events, which you can also dispatch yourself with [`Phoenix.LiveView.JS.dispatch/3`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html#dispatch/3).

To run [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands each time the menu opens or closes, pass `on_open` and `on_close`. They run as the menu starts to open or close, and always come in pairs, even when the menu is closed during its opening animation. Use them to sync external state, toggle a class on the trigger, or notify the server:

```heex
<.dropdown
  id="filters"
  on_open={JS.push("menu_opened")}
  on_close={JS.push("menu_closed")}
>
  <.dropdown_button phx-click="reset_filters">Reset filters</.dropdown_button>
</.dropdown>
```


#### Component reference

##### `<.dropdown>`

Renders the dropdown container, toggle, root menu panel, and any declared submenu panels.

Use this as the wrapper for every dropdown. The default toggle is a [`Fluxon.Components.Button.button/1`](Fluxon.Components.Button.html#button/1) labelled with `label` and a chevron icon; pass `:toggle` to render a custom trigger element instead. The root menu panel and any submenu panels stay anchored to their trigger, flip and shift to stay on screen, and animate in and out as the user opens or closes them.

Place menu items, checkbox and radio items, headers, separators, and custom content inside the inner block. Declare each submenu panel as a separate `:submenu` slot whose `id` matches the `submenu` attribute on its trigger.

#### Attributes

- `id` (`:string`) - Unique identifier for the dropdown root element. Used to derive stable ids for the toggle and menu panel, and as the target when opening, closing, or toggling the dropdown with the `fluxon:dropdown:*` commands. Generated automatically when not provided, but a generated id changes whenever the dropdown re-renders, and LiveView then replaces it, closing it if open. Pass an id to a dropdown that re-renders while in use.
- `label` (`:string`) - Text rendered inside the default toggle button next to the chevron icon. Ignored when the `:toggle` slot is provided, since the slot replaces the default button entirely. Defaults to `"Menu"`.
  Defaults to `"Menu"`.
- `class` (`:any`) - Additional CSS classes merged into the menu panel. Use this to set the panel width (`w-56`, `w-64`), tighten or loosen padding, or override the maximum height (any `max-h-*`, or `max-h-none` to fill the space on whichever side the menu opens). Does not affect the toggle or the outer container.
  `duration-*`, `ease-*` and `data-closed:*` classes set how it opens and closes, see Animation.
  Defaults to `nil`.
- `container_class` (`:string`) - Additional CSS classes merged into the outer container element that wraps the toggle and menu panel. Use this when the dropdown needs to participate in a flex or grid row, or to tweak `display` and `position` on the wrapper.
  Defaults to `nil`.
- `toggle_class` (`:string`) - Additional CSS classes merged into the default toggle button. Has no effect when a custom toggle is supplied through the `:toggle` slot; style that toggle through the slot's own `class` attribute instead.
  Defaults to `nil`.
- `disabled` (`:boolean`) - When `true`, the toggle is disabled and the menu cannot be opened by click, hover, or keyboard. Applies whether the toggle is the default button or a custom one supplied through the `:toggle` slot, dimming it in both cases.
  Defaults to `false`.
- `placement` (`:string`) - Where the menu panel renders relative to the toggle button. The plain side names (`top`, `right`, `bottom`, `left`) center the panel along the cross axis; `-start` and `-end` suffixes align it to the start or end edge of the toggle. When there is not enough room in the requested direction, the panel flips to the opposite side and shifts to stay on screen. Defaults to `"bottom-start"`.
  Accepted values: `top`, `top-start`, `top-end`, `right`, `right-start`, `right-end`, `bottom`, `bottom-start`, `bottom-end`, `left`, `left-start`, `left-end`.
  Defaults to `"bottom-start"`. Must be one of `"top"`, `"top-start"`, `"top-end"`, `"right"`, `"right-start"`, `"right-end"`, `"bottom"`, `"bottom-start"`, `"bottom-end"`, `"left"`, `"left-start"`, or `"left-end"`.
- `open_on_hover` (`:boolean`) - When `true`, the menu opens when the cursor enters the toggle and closes when the cursor leaves both the toggle and the menu panel. Click and keyboard activation continue to work in this mode. Use for nav-style menus where hover discovery matters; leave at `false` for action menus where accidental opening would be annoying.
  Defaults to `false`.
- `hover_open_delay` (`:integer`) - Milliseconds to wait after the cursor enters the toggle before opening the menu. Only applies when `open_on_hover` is `true`. A small delay (around 100-200ms) prevents the menu from flashing open when the cursor passes over the toggle on its way somewhere else.
  Defaults to `0`.
- `hover_close_delay` (`:integer`) - Milliseconds to wait after the cursor leaves the toggle and panel before closing the menu. Only applies when `open_on_hover` is `true`. A grace period (around 200-300ms) lets the user move the cursor between the toggle and the panel without the menu closing under them.
  Defaults to `0`.
- `on_open` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run when the menu starts to open. Always followed by `on_close`, even when the menu is closed during its opening animation.
  Defaults to `%Phoenix.LiveView.JS{ops: []}`.
- `on_close` ([`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html)) - [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands to run when the menu starts to close. Defaults to `%Phoenix.LiveView.JS{ops: []}`.

#### Slots

- `inner_block` (required) - The contents of the root menu panel. Holds `dropdown_link/1`, `dropdown_button/1`, `dropdown_submenu_trigger/1`, the checkbox and radio items and groups, `dropdown_header/1`, `dropdown_separator/1`, and `dropdown_custom/1` in any order.
- `toggle` - Content for a custom toggle. The dropdown renders this slot inside a single focusable element that carries the menu behavior and its disabled state, so the toggle can take any shape: an avatar pill, an icon button, a full-width account card, and so on. Style it through the slot's `class`, and provide non-interactive content only (text, icons, images, layout markup), since a nested button or link would create a second focusable control inside the toggle. When this slot is provided, `label` and `toggle_class` are ignored.
  Accepts attributes:
    - `class` (`:any`) - CSS classes for the toggle element. Drives its full appearance: shape, color, padding, and radius.
- `submenu` - Declares a submenu panel that opens when its matching `dropdown_submenu_trigger/1` is activated. Each `:submenu` is rendered as a sibling of the root menu panel rather than nested inside the trigger, so the panel can extend past the parent's boundaries without being clipped. The slot's `id` must match the `submenu` attribute on its trigger.
  Accepts attributes:
    - `id` (`:string`) (required) - Unique identifier for this submenu panel. Must match the `submenu` attribute of the linked `dropdown_submenu_trigger/1`.
    - `class` (`:any`) - Additional CSS classes merged into the submenu panel. Useful for setting a panel-specific width or its own animation, with `duration-*`, `ease-*` and `data-closed:*` classes.
    - `placement` (`:string`) - Placement of this submenu relative to its trigger. Accepts the same values as the root `placement` attribute. Defaults to `"right-start"`.

##### `<.dropdown_button>`

Renders an action menu item as a `<button type="button">`.

Use this for menu items that fire an action rather than navigating: `phx-click` handlers, [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands, dispatched events, and confirm dialogs through `phx-confirm`. The item joins the menu's keyboard navigation and takes the highlight as the user arrows through the list. Clicking or pressing `Enter` or `Space` while the item is highlighted invokes the button's click event and closes the dropdown.

Disable a button item with the standard `disabled` attribute. Disabled buttons are dimmed, ignore pointer events, and are skipped during arrow-key navigation.

#### Examples

```heex
<.dropdown_button phx-click="update_view" phx-value-view="grid">Grid</.dropdown_button>

<.dropdown_button phx-click={JS.push("update_view", value: %{view: "list"})}>
  List
</.dropdown_button>

<.dropdown_button phx-click={Fluxon.open_dialog("new-user-dialog")}>
  New user
</.dropdown_button>

<.dropdown_button
  phx-click="delete"
  phx-value-id={@record.id}
  phx-confirm="Delete this record?"
  class="text-danger-foreground"
>
  Delete
</.dropdown_button>

<.dropdown_button disabled>Unavailable</.dropdown_button>
```

#### Attributes

- `id` (`:string`) - Optional identifier for the button element. When omitted, the server renders none, and on LiveView 1.1.29 or later the dropdown gives the item one in the browser for `aria-activedescendant`. Provide a stable id when other code needs to target this specific menu item.
  Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged into the button element. Useful for highlighting destructive actions (`text-danger-foreground`) or for one-off layout tweaks.
  Defaults to `nil`.
- Global attributes are accepted. Additional HTML attributes forwarded to the underlying `<button>` element. Accepts the standard form button attributes plus any `phx-*`, `data-*`, and `aria-*` attributes. Pass `disabled` to disable the item. Supports all globals plus: `["autofocus", "disabled", "form", "formaction", "formenctype", "formmethod", "formnovalidate", "formtarget", "name", "type", "value"]`.

#### Slots

- `inner_block` (required) - The button content. Usually a short label, optionally with an icon. Icons that use the `.icon` class are positioned automatically by the menu item layout.

##### `<.dropdown_checkbox>`

Renders a menu item that turns a single option on or off.

Use this for toggles that live in a menu, such as "Show completed" in a view options menu, or a single yes/no filter such as "Include archived". Clicking the item, or pressing `Enter` or `Space` while it is highlighted, flips it and keeps the menu open so the user can change several options in a row. Set `close_on_select` to close the menu after each change instead.

The item works in two modes, and can use both at once:

- **Event mode.** Pass `checked` and handle `phx-click` yourself. The server owns the state, so the item updates on the next render. The item sends the state it is switching to as `phx-value-checked` (`"true"` or `"false"`), so a handler can set the value instead of flipping it, and an event that arrives late or twice cannot invert the result.
- **Form mode.** Pass `field` or `name`. The item renders a hidden checkbox, flips it right away on the client, and fires a `change` event so the surrounding form's `phx-change` runs. Like [`Fluxon.Components.Checkbox.checkbox/1`](Fluxon.Components.Checkbox.html#checkbox/1), a hidden input with `unchecked_value` keeps the field in the payload when the item is off.

#### Examples

Event mode:

```heex
<.dropdown label="View">
  <.dropdown_checkbox checked={@show_completed} phx-click="set_show_completed">
    Show completed
  </.dropdown_checkbox>
  <.dropdown_checkbox checked={@compact} phx-click="set_compact">
    Compact rows
  </.dropdown_checkbox>
</.dropdown>
```

```elixir
def handle_event("set_show_completed", %{"checked" => checked}, socket) do
  {:noreply, assign(socket, :show_completed, checked == "true")}
end
```

Form mode:

```heex
<.form for={@filters} phx-change="filter">
  <.dropdown label="Options">
    <.dropdown_checkbox field={@filters[:include_archived]}>Include archived</.dropdown_checkbox>
  </.dropdown>
</.form>
```

#### Attributes

- `id` (`:string`) - Identifier for the item. Defaults to one derived from `field` or `name`. Without either, the dropdown gives the item an id in the browser on LiveView 1.1.29 or later, for `aria-activedescendant`. On earlier versions, pass one.
  Defaults to `nil`.
- `checked` (`:boolean`) - Whether the item is on. When omitted, the state comes from comparing the field value (or `value`) with `checked_value`.
  Defaults to `nil`.
- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - A form field to bind to. Supplies `name`, `value`, and the item id. Defaults to `nil`.
- `name` (`:string`) - Form field name for the hidden inputs. Setting it (or `field`) turns on form mode. Defaults to `nil`.
- `value` (`:any`) - The current field value, compared with `checked_value` when `checked` is omitted. Defaults to `nil`.
- `checked_value` (`:string`) - Value submitted when the item is on. Defaults to `"true"`.
- `unchecked_value` (`:string`) - Value submitted when the item is off. Defaults to `"false"`.
- `disabled` (`:boolean`) - Dims the item, skips it during arrow-key navigation, and blocks toggling. Defaults to `false`.
- `close_on_select` (`:boolean`) - Closes the whole menu after the item is toggled. By default the menu stays open. Defaults to `false`.
- `indicator` (`:boolean`) - Draws a checkbox (or a radio circle for radio items) that matches [`Fluxon.Components.Checkbox`](Fluxon.Components.Checkbox.html) and [`Fluxon.Components.Radio`](Fluxon.Components.Radio.html). Set it to `false` to draw your own: the item carries `data-checked` while it is on, so style it with `data-checked:` and anything inside it with `in-data-checked:`.
  Defaults to `true`.
- `form` (`:string`) - The id of a form to associate the hidden inputs with. Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged into the item. Defaults to `nil`.
- Global attributes are accepted. Additional attributes for the item, such as `phx-click` and `phx-value-*`.

#### Slots

- `inner_block` (required) - The item label. Any markup is allowed.

##### `<.dropdown_checkbox_group>`

Renders a group of menu items bound to one form field that holds a list of values.

Use this for multi-select filters inside a menu: statuses, tags, owners. Each `:checkbox` slot is one option. The group renders a hidden checkbox per option, named after the field with `[]` appended, so the server receives a list. Toggling an option flips its input on the client right away and fires a `change` event, which runs the surrounding form's `phx-change`. The menu stays open so the user can pick several options in a row.

A hidden input with an empty value keeps the field in the payload when nothing is checked, matching [`Fluxon.Components.Checkbox.checkbox_group/1`](Fluxon.Components.Checkbox.html#checkbox_group/1). Drop the empty string on the server:

```elixir
statuses = Enum.reject(params["status"] || [], &(&1 == ""))
```

Values are compared as strings, so a field holding atoms (for example an `Ecto.Enum` array) checks the options whose `value` is the matching string.

Groups can sit in the root menu or fill a `:submenu`. Use [`Fluxon.clear_dropdown/1`](Fluxon.html#clear_dropdown/1) to uncheck every option in a dropdown at once.

#### Examples

```heex
<.form for={@filters} phx-change="filter">
  <.dropdown label="Status">
    <.dropdown_checkbox_group field={@filters[:status]}>
      <:checkbox value="todo" label="To-do" />
      <:checkbox value="in_progress" label="In progress" />
      <:checkbox value="done" label="Done" />
    </.dropdown_checkbox_group>
  </.dropdown>
</.form>
```

Rich option content goes in the slot body:

```heex
<.dropdown_checkbox_group field={@filters[:owner]} label="Owner">
  <:checkbox :for={user <- @users} value={user.id}>
    <img src={user.avatar_url} alt="" class="size-5 rounded-full" />
    {user.name}
  </:checkbox>
</.dropdown_checkbox_group>
```

#### Attributes

- `id` (`:string`) - Identifier for the group. Defaults to one derived from `field` or `name`. Each option's id is the group id followed by the option's value, so it stays with the option when the list changes.
  Defaults to `nil`.
- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - A form field to bind to. Supplies `name`, `value`, and the group id. Defaults to `nil`.
- `name` (`:string`) - Form field name. The group appends `[]`. Defaults to `nil`.
- `value` (`:list`) - The values currently checked. Defaults to `[]`.
- `label` (`:string`) - A visible caption above the options that also labels the group for assistive technology. Defaults to `nil`.
- `disabled` (`:boolean`) - Disables every option in the group. Defaults to `false`.
- `close_on_select` (`:boolean`) - Closes the whole menu after any option is toggled. By default the menu stays open. Defaults to `false`.
- `indicator` (`:boolean`) - Draws a checkbox (or a radio circle for radio items) that matches [`Fluxon.Components.Checkbox`](Fluxon.Components.Checkbox.html) and [`Fluxon.Components.Radio`](Fluxon.Components.Radio.html). Set it to `false` to draw your own: the item carries `data-checked` while it is on, so style it with `data-checked:` and anything inside it with `in-data-checked:`.
  Defaults to `true`.
- `form` (`:string`) - The id of a form to associate the hidden inputs with. Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged into the group element. Defaults to `nil`.
- Global attributes are accepted. Additional attributes forwarded to every hidden checkbox, such as `phx-debounce`. Supports all globals plus: `["phx-debounce", "phx-throttle"]`.

#### Slots

- `checkbox` (required) - One entry per option. The body, when given, replaces `label`. Accepts attributes:
    - `value` (`:any`) (required) - Value submitted when this option is checked.
    - `label` (`:string`) - Plain text label, used when the slot has no body.
    - `checked` (`:boolean`) - Forces this option on regardless of the group `value`.
    - `disabled` (`:boolean`) - Disables this option only.
    - `class` (`:any`) - Additional CSS classes merged into this option.

##### `<.dropdown_custom>`

Renders an arbitrary content area inside a dropdown menu.

Use this for content that does not behave like a menu item: a user card at the top of an account menu, a usage summary with a "Manage" button, an inline form, or a status indicator. Custom content is skipped by `ArrowUp` and `ArrowDown` navigation, so the surrounding menu items keep their tight vertical flow. Focusable elements inside the area remain reachable via `Tab`. Hovering a custom area clears the current item highlight and closes any open submenu at the same level.

#### Examples

 preview-open

```heex
<.dropdown_custom class="flex items-center p-2">
  <img src="https://i.pravatar.cc/150?u=1" alt="" class="size-9 rounded-full" />
  <div class="flex flex-col ml-3 mr-10">
    <span class="text-sm font-medium leading-snug">Emma Johnson</span>
    <span class="text-xs text-foreground-softer leading-snug">emma@acme.com</span>
  </div>
  <.badge color="danger" class="ml-auto">PRO</.badge>
</.dropdown_custom>

<.dropdown_custom class="flex items-center gap-x-10 bg-accent rounded-lg p-2">
  <div class="flex flex-col">
    <span class="text-sm font-medium">Available tokens</span>
    <span class="text-sm text-foreground-softer">Only 75 tokens available</span>
  </div>
  <.button size="xs" class="ml-auto" phx-click="open_billing">Manage</.button>
</.dropdown_custom>
```

 preview-separator  preview-close

#### Attributes

- `class` (`:any`) - Additional CSS classes merged into the custom container. Use this to set padding, background, or layout (`flex`, `grid`) for the embedded content.
  Defaults to `nil`.
- Global attributes are accepted. Additional HTML attributes forwarded to the underlying container element.

#### Slots

- `inner_block` (required) - The content to render inside the custom area. Any HEEx markup is allowed, including other Fluxon components. Focusable children stay reachable through `Tab`.

##### `<.dropdown_header>`

Renders a non-interactive section label inside a dropdown menu.

Use this to group related menu items under a small caption such as "Account", "Workspace", or "Support". Headers are skipped by `ArrowUp` and `ArrowDown` navigation and cannot be activated by click or keyboard. Hovering a header clears the current item highlight and closes any open submenu at the same level, matching the behavior of separators and custom content areas.

#### Examples

 preview-open

```heex
<.dropdown_header>Account</.dropdown_header>
<.dropdown_link patch={~p"/profile"}>Edit profile</.dropdown_link>
<.dropdown_link patch={~p"/settings"}>Preferences</.dropdown_link>

<.dropdown_header>Support</.dropdown_header>
<.dropdown_link navigate={~p"/faq"}>FAQ</.dropdown_link>
<.dropdown_link navigate={~p"/contact"}>Contact us</.dropdown_link>
```

 preview-separator  preview-close

#### Attributes

- `class` (`:any`) - Additional CSS classes merged into the header element. Useful for changing the typography or spacing of one specific group label without overriding the component's defaults.
  Defaults to `nil`.
- Global attributes are accepted. Additional HTML attributes forwarded to the underlying `<header>` element.

#### Slots

- `inner_block` (required) - The header content. Usually a short text label but can contain icons or badges for richer section markers.

##### `<.dropdown_link>`

Renders a navigable menu item as a Phoenix `<.link>`.

Use this for menu items whose primary effect is navigation: live navigation (`navigate`), live patches (`patch`), external URLs (`href`), and `delete`-style sign-out links. The item joins the menu's keyboard navigation and takes the highlight as the user arrows through the list. Clicking or activating the item via `Enter` or `Space` triggers the link and closes the dropdown.

Anchor elements do not support the native `disabled` attribute, so disable a link item with `data-disabled`. The disabled state dims the item, removes pointer events, and skips it during arrow-key navigation.

#### Examples

```heex
<.dropdown_link navigate={~p"/dashboard"}>Dashboard</.dropdown_link>
<.dropdown_link patch={~p"/settings"}>Settings</.dropdown_link>
<.dropdown_link href="https://example.com" target="_blank" rel="noopener">
  Documentation
</.dropdown_link>
<.dropdown_link href={~p"/sign_out"} method="delete">Sign out</.dropdown_link>
<.dropdown_link navigate={~p"/admin"} data-disabled>Admin panel</.dropdown_link>
```

#### Attributes

- `id` (`:string`) - Optional identifier for the link element. When omitted, the server renders none, and on LiveView 1.1.29 or later the dropdown gives the item one in the browser for `aria-activedescendant`. Provide a stable id when other elements need to reference the item, for example through `aria-*` attributes.
  Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged into the link element. Useful for highlighting destructive items (`text-danger-foreground`) or for tweaking padding on a single row.
  Defaults to `nil`.
- Global attributes are accepted. Additional HTML attributes forwarded to the underlying [`Phoenix.Component.link/1`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.Component.html#link/1). Accepts LiveView navigation attributes (`navigate`, `patch`, `replace`, `method`, `csrf_token`) and standard anchor attributes (`href`, `target`, `rel`, `download`, ...). Set `data-disabled` here to disable the link. Supports all globals plus: `["navigate", "patch", "href", "replace", "method", "csrf_token", "download", "hreflang", "referrerpolicy", "rel", "target", "type"]`.

#### Slots

- `inner_block` (required) - The link content. Usually short label text, optionally combined with an icon. Icons that use the `.icon` class are positioned automatically by the menu item layout.

##### `<.dropdown_radio>`

Renders a menu item that picks one option out of several.

Use this for single-choice menus that are not tied to a form, such as a theme switcher or a sort order. Render one `dropdown_radio` per option and pass `checked` to the one currently in effect. The state belongs to the server: handle `phx-click` and re-render with the new choice. Picking an option keeps the menu open unless `close_on_select` is set.

To bind a set of options to one form field, use `dropdown_radio_group/1` instead. It renders the hidden inputs, labels the options as one group, and can let the user clear the choice.

#### Examples

```heex
<.dropdown label="Theme">
  <.dropdown_radio
    :for={theme <- ~w(light dark system)}
    checked={@theme == theme}
    phx-click="set_theme"
    phx-value-theme={theme}
    close_on_select
  >
    {String.capitalize(theme)}
  </.dropdown_radio>
</.dropdown>
```

#### Attributes

- `id` (`:string`) - Identifier for the item. Defaults to one derived from `field` or `name` and `value`. Without them, the dropdown gives the item an id in the browser on LiveView 1.1.29 or later, for `aria-activedescendant`. On earlier versions, pass one.
  Defaults to `nil`.
- `checked` (`:boolean`) - Whether this option is the current choice. When omitted, compares the field value with `value`. Defaults to `nil`.
- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - A form field to bind to. Every option of the field must pass the same field. Defaults to `nil`.
- `name` (`:string`) - Form field name for the hidden radio input. Setting it (or `field`) turns on form mode. Defaults to `nil`.
- `value` (`:any`) - The value this option submits in form mode. Defaults to `nil`.
- `disabled` (`:boolean`) - Dims the item, skips it during arrow-key navigation, and blocks picking it. Defaults to `false`.
- `close_on_select` (`:boolean`) - Closes the whole menu after the option is picked. By default the menu stays open. Defaults to `false`.
- `indicator` (`:boolean`) - Draws a checkbox (or a radio circle for radio items) that matches [`Fluxon.Components.Checkbox`](Fluxon.Components.Checkbox.html) and [`Fluxon.Components.Radio`](Fluxon.Components.Radio.html). Set it to `false` to draw your own: the item carries `data-checked` while it is on, so style it with `data-checked:` and anything inside it with `in-data-checked:`.
  Defaults to `true`.
- `form` (`:string`) - The id of a form to associate the hidden input with. Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged into the item. Defaults to `nil`.
- Global attributes are accepted. Additional attributes for the item, such as `phx-click` and `phx-value-*`.

#### Slots

- `inner_block` (required) - The option label. Any markup is allowed.

##### `<.dropdown_radio_group>`

Renders a group of menu items bound to one form field that holds a single value.

Use this for single-choice settings inside a menu: sort order, group by, a date preset. Each `:radio` slot is one option. The group renders a hidden radio input per option, and picking an option checks it on the client right away and fires a `change` event, which runs the surrounding form's `phx-change`.

A hidden input with an empty value keeps the field in the payload when nothing is picked. Set `deselectable` to let the user clear the choice by picking the current option again, which is common for optional filters. Values are compared as strings, so a field holding an atom (for example an `Ecto.Enum`) picks the option whose `value` is the matching string.

#### Examples

```heex
<.form for={@view} phx-change="update_view">
  <.dropdown label="Sort">
    <.dropdown_radio_group field={@view[:sort]} label="Sort by">
      <:radio value="name" label="Name" />
      <:radio value="updated_at" label="Last updated" />
    </.dropdown_radio_group>
    <.dropdown_separator />
    <.dropdown_radio_group field={@view[:direction]} label="Direction">
      <:radio value="asc" label="Ascending" />
      <:radio value="desc" label="Descending" />
    </.dropdown_radio_group>
  </.dropdown>
</.form>
```

#### Attributes

- `id` (`:string`) - Identifier for the group. Defaults to one derived from `field` or `name`. Each option's id is the group id followed by the option's value, so it stays with the option when the list changes.
  Defaults to `nil`.
- `field` ([`Phoenix.HTML.FormField`](https://hexdocs.pm/phoenix_html/4.3.0/Phoenix.HTML.FormField.html)) - A form field to bind to. Supplies `name`, `value`, and the group id. Defaults to `nil`.
- `name` (`:string`) - Form field name for the hidden radio inputs. Defaults to `nil`.
- `value` (`:any`) - The value currently picked. Defaults to `nil`.
- `label` (`:string`) - A visible caption above the options that also labels the group for assistive technology. Defaults to `nil`.
- `deselectable` (`:boolean`) - Lets the user clear the choice by picking the current option again. Defaults to `false`.
- `disabled` (`:boolean`) - Disables every option in the group. Defaults to `false`.
- `close_on_select` (`:boolean`) - Closes the whole menu after an option is picked. By default the menu stays open. Defaults to `false`.
- `indicator` (`:boolean`) - Draws a checkbox (or a radio circle for radio items) that matches [`Fluxon.Components.Checkbox`](Fluxon.Components.Checkbox.html) and [`Fluxon.Components.Radio`](Fluxon.Components.Radio.html). Set it to `false` to draw your own: the item carries `data-checked` while it is on, so style it with `data-checked:` and anything inside it with `in-data-checked:`.
  Defaults to `true`.
- `form` (`:string`) - The id of a form to associate the hidden inputs with. Defaults to `nil`.
- `class` (`:any`) - Additional CSS classes merged into the group element. Defaults to `nil`.
- Global attributes are accepted. Additional attributes forwarded to every hidden radio input. Supports all globals plus: `["phx-debounce", "phx-throttle"]`.

#### Slots

- `radio` (required) - One entry per option. The body, when given, replaces `label`. Accepts attributes:
    - `value` (`:any`) (required) - Value submitted when this option is picked.
    - `label` (`:string`) - Plain text label, used when the slot has no body.
    - `checked` (`:boolean`) - Forces this option to be the picked one.
    - `disabled` (`:boolean`) - Disables this option only.
    - `class` (`:any`) - Additional CSS classes merged into this option.

##### `<.dropdown_separator>`

Renders a thin horizontal divider between groups of dropdown items.

Use this to separate logically distinct groups inside the same menu, such as the boundary between account links and a destructive sign-out action. The separator is purely decorative: it is skipped by keyboard navigation, and hovering it clears the current item highlight and closes any open submenu at the same level.

#### Examples

 preview-open

```heex
<.dropdown_link patch={~p"/profile"}>Edit profile</.dropdown_link>
<.dropdown_link patch={~p"/settings"}>Preferences</.dropdown_link>
<.dropdown_separator />
<.dropdown_link href={~p"/sign_out"} method="delete">Sign out</.dropdown_link>
```

 preview-separator  preview-close

#### Attributes

- `class` (`:any`) - Additional CSS classes merged into the separator element. Useful for adjusting vertical rhythm (`my-2`, `my-3`) when the surrounding items feel too tight or too loose.
  Defaults to `nil`.
- Global attributes are accepted. Additional HTML attributes forwarded to the underlying `<div>` element.

##### `<.dropdown_submenu_trigger>`

Renders a menu item that opens a linked submenu panel.

The trigger displays the slot content followed by a right-pointing chevron, indicating that it expands a child menu. Link the trigger to a sibling `:submenu` slot by setting `submenu` to that slot's `id`; the submenu panel renders beside the root panel rather than inside the trigger, so it is never clipped by the parent's overflow.

Opening:

- Pressing `ArrowRight`, `Enter`, or `Space` while the trigger is highlighted opens the submenu and highlights its first enabled item.
- Hovering the trigger with the mouse opens the submenu after a 50ms intent delay; the delay is cancelled if the cursor leaves before it elapses, which prevents accidental activation when the cursor passes diagonally over the trigger.
- Pressing `ArrowLeft` while inside the submenu, or resting on a sibling menu item, closes it. Rows crossed on the way from the trigger to its submenu are ignored. The parent trigger remains highlighted while the submenu is open so the user can see the chain.

The element's `id` defaults to `"\#{submenu}-trigger"`, giving the trigger a stable id derived from the submenu it opens.

#### Examples

```heex
<.dropdown>
  <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>

  <.dropdown_submenu_trigger submenu="more-options">
    More options
  </.dropdown_submenu_trigger>

  <:submenu id="more-options">
    <.dropdown_link navigate={~p"/settings"}>Settings</.dropdown_link>
    <.dropdown_link navigate={~p"/preferences"}>Preferences</.dropdown_link>
  </:submenu>
</.dropdown>
```

Submenus can hold further submenu triggers for unlimited nesting:

```heex
<.dropdown_submenu_trigger submenu="export">Export</.dropdown_submenu_trigger>

<:submenu id="export">
  <.dropdown_button phx-click="export" phx-value-format="pdf">PDF</.dropdown_button>
  <.dropdown_submenu_trigger submenu="export-image">Image</.dropdown_submenu_trigger>
</:submenu>

<:submenu id="export-image">
  <.dropdown_button phx-click="export" phx-value-format="png">PNG</.dropdown_button>
  <.dropdown_button phx-click="export" phx-value-format="jpg">JPG</.dropdown_button>
</:submenu>
```

#### Attributes

- `submenu` (`:string`) (required) - The id of the `:submenu` slot this trigger opens. Must match the `id` attribute of a `:submenu` declared on the parent `dropdown/1`. A trigger whose `submenu` does not match any panel renders normally but does nothing on `ArrowRight` or hover.
- `class` (`:any`) - Additional CSS classes merged into the trigger element. Useful when one specific submenu trigger needs different emphasis from the surrounding menu items.
  Defaults to `nil`.
- `disabled` (`:boolean`) - When `true`, the trigger is disabled and dimmed, the linked submenu cannot be opened from it by click, hover, or keyboard, and the item is skipped during arrow-key navigation.
  Defaults to `false`.

#### Slots

- `inner_block` (required) - The trigger label. Usually a short text describing the submenu (for example "More options", "Export"). The right-pointing chevron is rendered automatically after this content.

## Examples: dropdown

Source: https://fluxonui.com/components/dropdown

Action menu anchored to a trigger, with submenus and keyboard navigation.

#### Basic

```heex
<.dropdown id="basic-dropdown" label="Account">
  <.dropdown_button>Profile</.dropdown_button>
  <.dropdown_button>Billing</.dropdown_button>
  <.dropdown_button>Team</.dropdown_button>
  <.dropdown_separator />
  <.dropdown_button>Sign out</.dropdown_button>
</.dropdown>
```

#### Links and buttons

`dropdown_link` renders a Phoenix `<.link>` for navigation; `dropdown_button` renders a `<button>` for actions. Both participate in keyboard navigation.

```heex
<.dropdown label="Navigate">
  <.dropdown_link navigate="/dashboard">Dashboard</.dropdown_link>
  <.dropdown_link patch="/settings">Settings</.dropdown_link>
  <.dropdown_link href="https://fluxonui.com" target="_blank" rel="noopener">
    Documentation
  </.dropdown_link>
</.dropdown>

<.dropdown label="Act">
  <.dropdown_button phx-click="duplicate">Duplicate</.dropdown_button>
  <.dropdown_button phx-click="archive">Archive</.dropdown_button>
  <.dropdown_button phx-click={JS.dispatch("editor:save")}>Save copy</.dropdown_button>
</.dropdown>
```

#### With icons

Add `class="icon"` on icon elements; the menu item layout sizes and aligns them automatically.

```heex
<.dropdown label="Workspace">
  <.dropdown_link navigate="/home">
    <.icon name="hero-home" class="icon" /> Home
  </.dropdown_link>
  <.dropdown_link navigate="/projects">
    <.icon name="hero-folder" class="icon" /> Projects
  </.dropdown_link>
  <.dropdown_link navigate="/team">
    <.icon name="hero-users" class="icon" /> Team
  </.dropdown_link>
  <.dropdown_link navigate="/settings">
    <.icon name="hero-cog-6-tooth" class="icon" /> Settings
  </.dropdown_link>
</.dropdown>
```

#### Sections

Group related items with `dropdown_header` labels and `dropdown_separator` dividers. Headers and separators are skipped by keyboard navigation.

```heex
<.dropdown label="Settings">
  <.dropdown_header>Account</.dropdown_header>
  <.dropdown_link navigate="/profile">
    <.icon name="hero-user" class="icon" /> Profile
  </.dropdown_link>
  <.dropdown_link navigate="/billing">
    <.icon name="hero-credit-card" class="icon" /> Billing
  </.dropdown_link>

  <.dropdown_header>Workspace</.dropdown_header>
  <.dropdown_link navigate="/team">
    <.icon name="hero-users" class="icon" /> Team
  </.dropdown_link>
  <.dropdown_link navigate="/integrations">
    <.icon name="hero-cog-6-tooth" class="icon" /> Integrations
  </.dropdown_link>
</.dropdown>
```

#### Disabled items

Anchors don't accept the native `disabled`, so disable a `dropdown_link` with `data-disabled`. Use `disabled` on `dropdown_button`.

```heex
<.dropdown label="Account">
  <.dropdown_button>Available</.dropdown_button>
  <.dropdown_button disabled>Upgrade plan</.dropdown_button>
  <.dropdown_separator />
  <.dropdown_link navigate="/settings">Settings</.dropdown_link>
  <.dropdown_link navigate="/admin" data-disabled>Admin panel</.dropdown_link>
</.dropdown>
```

#### Trailing accessories

The menu item layout reserves a third column for content that flows after the label. Drop in shortcuts, counts, or badges.

```heex
<.dropdown label="Quick actions" class="w-64">
  <.dropdown_button phx-click={JS.push("open_search")}>
    <.icon name="hero-magnifying-glass" class="icon" /> Search <kbd class="text-xs text-foreground-softest">Cmd+K</kbd>
  </.dropdown_button>
  <.dropdown_button phx-click="duplicate">
    <.icon name="hero-document-duplicate" class="icon" /> Duplicate
    <kbd class="text-xs text-foreground-softest">Cmd+Shift+D</kbd>
  </.dropdown_button>
  <.dropdown_separator />
  <.dropdown_link navigate="/notifications">
    <.icon name="hero-bell" class="icon" /> Notifications
    <.badge size="xs">12</.badge>
  </.dropdown_link>
  <.dropdown_link navigate="/upgrade">
    <.icon name="hero-sparkles" class="icon" /> Upgrade
    <.badge color="warning" size="xs">PRO</.badge>
  </.dropdown_link>
</.dropdown>
```

#### Destructive action

Pair `text-danger` with `phx-confirm` for delete-style items. The browser confirms before the click event fires.

```heex
<.dropdown label="Document">
  <.dropdown_button>
    <.icon name="hero-pencil-square" class="icon" /> Rename
  </.dropdown_button>
  <.dropdown_button>
    <.icon name="hero-document-duplicate" class="icon" /> Duplicate
  </.dropdown_button>
  <.dropdown_separator />
  <.dropdown_button
    class="text-danger"
    phx-click="delete"
    phx-value-id="42"
    phx-confirm="Delete this document? This cannot be undone."
  >
    <.icon name="hero-trash" class="icon" /> Delete
  </.dropdown_button>
</.dropdown>
```

#### Open on hover

`open_on_hover` opens the menu when the cursor enters the toggle. Pair with `hover_open_delay` and `hover_close_delay` to add intent buffers.

```heex
<.dropdown id="hover-dropdown" label="Products" open_on_hover hover_open_delay={120} hover_close_delay={200}>
  <.dropdown_link navigate="/components/dropdown">Cloud</.dropdown_link>
  <.dropdown_link navigate="/components/dropdown">Self-hosted</.dropdown_link>
  <.dropdown_separator />
  <.dropdown_link navigate="/components/dropdown">Pricing</.dropdown_link>
</.dropdown>
```

#### Placement

`placement` picks the side and alignment relative to the toggle. Floating UI flips and shifts the panel to keep it inside the viewport.

```heex
<.dropdown placement="top" label="Top">...</.dropdown>
<.dropdown placement="right-end" label="Right end">...</.dropdown>
<.dropdown placement="bottom-end" label="Bottom end">...</.dropdown>
```

#### Menu height

The menu panel is capped at `max-h-[500px]` and shrinks to fit the space available, only opening on the other side once that space gets too small. Pass another `max-h-*` through `class` to change the cap, or `max-h-none` to fill the space on whichever side it opens.

```heex
<.dropdown label="Default">...</.dropdown>
<.dropdown label="Shorter cap" class="max-h-64">...</.dropdown>
<.dropdown label="No cap" class="max-h-none">...</.dropdown>
```

#### Custom toggle

Pass any markup as the `:toggle` slot. Workspace switchers, profile chips, or filter pills all map onto this pattern. The wrapper carries the menu's ARIA wiring; the inner element is yours.

```heex
<.dropdown class="w-60">
  <:toggle class="flex items-center gap-x-2 rounded-base border border-base bg-base px-2 py-1.5 hover:highlight aria-expanded:highlight">
    <span class="size-7 inline-flex items-center justify-center rounded-md bg-indigo-500 text-white text-sm font-semibold">
      A
    </span>
    <span class="flex flex-col items-start leading-tight">
      <span class="text-sm font-semibold">Acme Inc.</span>
      <span class="text-xs text-foreground-softer">Workspace</span>
    </span>
    <.icon
      name="hero-chevron-down"
      class="size-4 text-foreground-softer ml-2 in-aria-expanded:rotate-180 transition-transform"
    />
  </:toggle>

  <.dropdown_header>Switch workspace</.dropdown_header>

  <.dropdown_button>
    <span class="size-5 inline-flex items-center justify-center rounded bg-indigo-500 text-white text-[10px] font-semibold -ml-0.5">
      A
    </span>
    Acme Inc. <.icon name="hero-check" class="size-4 text-foreground" />
  </.dropdown_button>
  <.dropdown_button>
    <span class="size-5 inline-flex items-center justify-center rounded bg-blue-500 text-white text-[10px] font-semibold -ml-0.5">
      G
    </span>
    Globex
  </.dropdown_button>
  <.dropdown_button>
    <span class="size-5 inline-flex items-center justify-center rounded bg-emerald-500 text-white text-[10px] font-semibold -ml-0.5">
      I
    </span>
    Initech
  </.dropdown_button>

  <.dropdown_separator />

  <.dropdown_button>
    <.icon name="hero-plus" class="icon" /> Create workspace
  </.dropdown_button>
</.dropdown>
```

#### Footer action

Anchor a primary call-to-action at the bottom of a menu with a final `dropdown_custom`. Fits permission, sharing, or upgrade CTAs.

```heex
<.dropdown label="View options" class="w-64">
  <.dropdown_button>
    <.icon name="hero-pencil-square" class="icon" /> Rename
  </.dropdown_button>
  <.dropdown_button>
    <.icon name="hero-link" class="icon" /> Copy link
  </.dropdown_button>
  <.dropdown_button>
    <.icon name="hero-star" class="icon" /> Add to favorites
  </.dropdown_button>

  <.dropdown_separator />

  <.dropdown_custom class="px-1.5 pt-1 pb-0.5">
    <.button size="sm" variant="solid" color="primary" class="w-full">
      Sharing and permissions
    </.button>
  </.dropdown_custom>
</.dropdown>
```

#### Checkbox and radio items

`dropdown_checkbox` turns a setting on or off; `dropdown_radio` picks one of several. Both keep the menu open between clicks. Pass `checked` from your assigns and handle `phx-click`. Checkbox items send their new state as `checked`.

```heex
<.dropdown id="view-options" label="View" placement="bottom-end" class="w-52">
  <.dropdown_checkbox checked={@show_completed} phx-click="set_show_completed">
    Show completed
  </.dropdown_checkbox>
  <.dropdown_checkbox checked={@show_due} phx-click="set_show_due">
    Show due dates
  </.dropdown_checkbox>
  <.dropdown_separator />
  <.dropdown_header>Sort by</.dropdown_header>
  <.dropdown_radio
    :for={{value, label} <- [{"due", "Due date"}, {"title", "Title"}]}
    checked={@sort == value}
    phx-click="sort"
    phx-value-sort={value}
  >
    {label}
  </.dropdown_radio>
</.dropdown>
```

```elixir
# Checkbox items send their new state as "checked".
def handle_event("set_show_completed", %{"checked" => checked}, socket) do
  {:noreply, assign(socket, :show_completed, checked == "true")}
end

def handle_event("set_show_due", %{"checked" => checked}, socket) do
  {:noreply, assign(socket, :show_due, checked == "true")}
end

def handle_event("sort", %{"sort" => sort}, socket) do
  {:noreply, assign(socket, :sort, sort)}
end
```

#### Form integration

Bind items to a form field with `dropdown_checkbox_group`, `dropdown_radio_group`, or a `field` on `dropdown_checkbox`. A click updates the item instantly and runs the form's `phx-change`. `label` adds a group header; `deselectable` lets a second click clear the selected radio.

```heex
<.form for={@form} phx-change="change">
  <.dropdown id="issue-display" label="Display" class="w-56">
    <.dropdown_checkbox_group field={@form[:labels]} label="Labels">
      <:checkbox value="bug" label="Bug" />
      <:checkbox value="feature" label="Feature" />
      <:checkbox value="docs" label="Documentation" />
    </.dropdown_checkbox_group>
    <.dropdown_separator />
    <.dropdown_radio_group field={@form[:order]} label="Order by" deselectable>
      <:radio value="created" label="Created" />
      <:radio value="updated" label="Updated" />
      <:radio value="priority" label="Priority" />
    </.dropdown_radio_group>
    <.dropdown_separator />
    <.dropdown_checkbox field={@form[:archived]}>Include archived</.dropdown_checkbox>
  </.dropdown>
</.form>
```

```elixir
def handle_event("change", %{"display" => params}, socket) do
  # Groups send a hidden "" so they stay in the payload when nothing is checked.
  issues =
    Issues.list(
      labels: Enum.reject(params["labels"], &(&1 == "")),
      order: params["order"],
      archived: params["archived"] == "true"
    )

  {:noreply, assign(socket, form: to_form(params, as: :display), issues: issues)}
end
```

#### Selectable items

Set `indicator={false}` to replace the radio circle with your own mark, and show it on the selected item with `in-data-checked:`. `close_on_select` closes the menu once a choice is made.

```heex
<.form for={@form} phx-change="update">
  <.dropdown id="visibility" label="Visibility" class="w-56">
    <.dropdown_radio_group field={@form[:visibility]} indicator={false} close_on_select>
      <:radio :for={{value, icon, label} <- @visibility_options} value={value}>
        <.icon name={icon} class="size-4 text-foreground-softer" /> {label}
        <.icon name="hero-check" class="ml-auto size-4 invisible in-data-checked:visible" />
      </:radio>
    </.dropdown_radio_group>
  </.dropdown>
</.form>
```

#### Custom indicators

With `indicator={false}`, draw any mark you like: a trailing check, a dot, bold text, or an icon that lights up. Style the selected item with `data-checked:` and its contents with `in-data-checked:`.

```heex
<.dropdown_radio_group field={@form[:density]} indicator={false}>
  <:radio :for={{value, label} <- @densities} value={value}>
    {label}
    <.icon name="hero-check" class="ml-auto size-4 invisible in-data-checked:visible" />
  </:radio>
</.dropdown_radio_group>

<.dropdown_radio_group field={@form[:density]} indicator={false}>
  <:radio :for={{value, label} <- @densities} value={value}>
    <span class="flex size-4 items-center justify-center">
      <span class="size-1.5 rounded-full bg-current invisible in-data-checked:visible" />
    </span>
    {label}
  </:radio>
</.dropdown_radio_group>

<.dropdown_radio_group field={@form[:density]} indicator={false}>
  <:radio
    :for={{value, label} <- @densities}
    value={value}
    class="data-checked:font-semibold data-checked:text-foreground"
  >
    {label}
  </:radio>
</.dropdown_radio_group>

<.dropdown_checkbox_group field={@form[:starred]} indicator={false}>
  <:checkbox :for={{value, label} <- @projects} value={value}>
    <.icon
      name="hero-star-solid"
      class="size-4 text-foreground-softest in-data-checked:text-amber-500"
    />
    {label}
  </:checkbox>
</.dropdown_checkbox_group>
```

#### Inline toggles

Use `dropdown_custom` to embed switches alongside menu items. Custom rows are skipped by arrow-key navigation but their controls remain reachable through Tab.

```heex
<.dropdown label="View options" class="w-64">
  <.dropdown_custom class="grid grid-cols-[auto_1fr_auto] items-center gap-x-2.5 px-3 py-2.5 sm:px-2.5 sm:py-1.5 text-sm font-medium text-foreground-soft">
    <.icon name="hero-map-pin" class="size-4 -ml-0.5" />
    <span>Pin to top</span>
    <.switch name="pin" />
  </.dropdown_custom>
  <.dropdown_custom class="grid grid-cols-[auto_1fr_auto] items-center gap-x-2.5 px-3 py-2.5 sm:px-2.5 sm:py-1.5 text-sm font-medium text-foreground-soft">
    <.icon name="hero-lock-closed" class="size-4 -ml-0.5" />
    <span>Private view</span>
    <.switch name="private" checked />
  </.dropdown_custom>
  <.dropdown_custom class="grid grid-cols-[auto_1fr_auto] items-center gap-x-2.5 px-3 py-2.5 sm:px-2.5 sm:py-1.5 text-sm font-medium text-foreground-soft">
    <.icon name="hero-moon" class="size-4 -ml-0.5" />
    <span>Dark mode</span>
    <.switch name="dark_mode" />
  </.dropdown_custom>
</.dropdown>
```

#### Filter menu

Group options with `dropdown_checkbox_group` for multi-select and `dropdown_radio_group` for single-select. Each `label` renders a header for its group.

```heex
<.form for={@filters} phx-change="filter">
  <.dropdown id="filters" class="w-56">
    <:toggle class="gap-x-1.5 h-9 px-3.5 text-sm font-medium border border-base rounded-base hover:highlight">
      <.icon name="hero-funnel" class="icon" /> Filter
      <.icon
        name="hero-chevron-down"
        class="size-4 in-aria-expanded:rotate-180 transition-transform"
      />
    </:toggle>

    <.dropdown_checkbox_group field={@filters[:owner]} label="Owner">
      <:checkbox value="me" label="Me" />
      <:checkbox value="assigned" label="Assigned to me" />
      <:checkbox value="shared" label="Shared with me" />
    </.dropdown_checkbox_group>

    <.dropdown_separator />

    <.dropdown_checkbox_group field={@filters[:status]} label="Status">
      <:checkbox value="draft" label="Draft" />
      <:checkbox value="archived" label="Archived" />
    </.dropdown_checkbox_group>

    <.dropdown_separator />

    <.dropdown_radio_group field={@filters[:modified]} label="Date modified">
      <:radio value="anytime" label="Anytime" />
      <:radio value="day" label="Last 24 hours" />
      <:radio value="week" label="Last 7 days" />
      <:radio value="month" label="Last 30 days" />
    </.dropdown_radio_group>
  </.dropdown>
</.form>
```

#### Submenu

Pair `dropdown_submenu_trigger` with a sibling `:submenu` slot whose `id` matches. The submenu panel renders as a sibling of the root, so it cannot be clipped by parent overflow.

```heex
<.dropdown label="More" class="w-48">
  <.dropdown_link navigate="/profile">Profile</.dropdown_link>
  <.dropdown_link navigate="/settings">Settings</.dropdown_link>
  <.dropdown_separator />

  <.dropdown_submenu_trigger submenu="more-options">More options</.dropdown_submenu_trigger>

  <:submenu id="more-options" class="w-48">
    <.dropdown_link navigate="/preferences">Preferences</.dropdown_link>
    <.dropdown_link navigate="/integrations">Integrations</.dropdown_link>
    <.dropdown_link navigate="/notifications">Notifications</.dropdown_link>
  </:submenu>
</.dropdown>
```

#### Nested submenus

Submenus can contain their own `dropdown_submenu_trigger` items, opening yet another panel. Each level closes independently with ArrowLeft.

```heex
<.dropdown label="File" class="w-48">
  <.dropdown_button>
    <.icon name="hero-document" class="icon" /> New
  </.dropdown_button>
  <.dropdown_button>
    <.icon name="hero-archive-box-arrow-down" class="icon" /> Save
  </.dropdown_button>
  <.dropdown_separator />

  <.dropdown_submenu_trigger submenu="export">
    <.icon name="hero-arrow-up-tray" class="icon" /> Export as
  </.dropdown_submenu_trigger>

  <:submenu id="export" class="w-44">
    <.dropdown_button>
      <.icon name="hero-document-text" class="icon" /> PDF
    </.dropdown_button>
    <.dropdown_button>CSV</.dropdown_button>
    <.dropdown_submenu_trigger submenu="export-image">
      <.icon name="hero-photo" class="icon" /> Image
    </.dropdown_submenu_trigger>
  </:submenu>

  <:submenu id="export-image" class="w-32">
    <.dropdown_button>PNG</.dropdown_button>
    <.dropdown_button>JPG</.dropdown_button>
    <.dropdown_button>SVG</.dropdown_button>
  </:submenu>
</.dropdown>
```

#### Account menu

Compose a custom toggle, a `dropdown_custom` user card, sectioned links, and a destructive sign-out into one menu.

```heex
<.dropdown class="w-64" placement="bottom-start">
  <:toggle class="flex items-center gap-x-2 rounded-full p-1 hover:highlight aria-expanded:highlight">
    <img src={@user.avatar} alt="" class="size-8 rounded-full" />
    <.icon
      name="hero-chevron-down"
      class="size-4 text-foreground-softer in-aria-expanded:rotate-180 transition-transform"
    />
  </:toggle>

  <.dropdown_custom class="flex items-center gap-3 px-3 py-2 sm:px-2.5">
    <img src={@user.avatar} alt="" class="size-9 rounded-full" />
    <div class="flex flex-col">
      <span class="text-sm font-medium leading-snug">{@user.name}</span>
      <span class="text-xs text-foreground-softer leading-snug">{@user.email}</span>
    </div>
    <.badge color="success" size="sm" class="ml-auto font-bold">PRO</.badge>
  </.dropdown_custom>

  <.dropdown_separator />

  <.dropdown_header>Account</.dropdown_header>
  <.dropdown_link navigate={~p"/profile"}>
    <.icon name="hero-user" class="icon" /> Profile
  </.dropdown_link>
  <.dropdown_link navigate={~p"/security"}>
    <.icon name="hero-lock-closed" class="icon" /> Security
  </.dropdown_link>
  <.dropdown_link navigate={~p"/billing"}>
    <.icon name="hero-credit-card" class="icon" /> Billing
  </.dropdown_link>

  <.dropdown_separator />

  <.dropdown_link navigate={~p"/help"}>
    <.icon name="hero-question-mark-circle" class="icon" /> Help center
  </.dropdown_link>
  <.dropdown_link navigate={~p"/sign-out"} class="text-danger">
    <.icon name="hero-arrow-right-on-rectangle" class="icon" /> Sign out
  </.dropdown_link>
</.dropdown>
```

#### Filter with submenus

A filter panel inside a form, with one submenu per facet. Each change updates a draft through `phx-change`, so the counts on the triggers stay current. Apply submits and closes the panel, Reset clears every item with `Fluxon.clear_dropdown/1`, and `on_close` discards changes that were never applied.

```heex
<.form
  for={@form}
  phx-change="change"
  phx-submit={JS.push("apply") |> Fluxon.close_dropdown("filters")}
>
  <.dropdown id="filters" class="w-60" on_close={JS.push("discard")}>
    <:toggle class="gap-x-1.5 h-9 px-3.5 text-sm font-medium border border-base rounded-base hover:highlight">
      <.icon name="hero-funnel" class="icon" /> Filter
      <.badge :if={@applied_count > 0} size="xs">{@applied_count}</.badge>
    </:toggle>

    <.dropdown_submenu_trigger :for={facet <- @facets} submenu={facet.id}>
      <span class="col-span-2 flex items-center gap-x-2">
        <.icon name={facet.icon} class="icon" /> {facet.label}
        <.badge :if={selected_count(@draft, facet) > 0} size="xs" class="ml-auto">
          {selected_count(@draft, facet)}
        </.badge>
      </span>
    </.dropdown_submenu_trigger>

    <.dropdown_separator />

    <.dropdown_custom class="flex gap-2">
      <.button
        type="button"
        size="sm"
        class="flex-1"
        phx-click={Fluxon.clear_dropdown("filters")}
      >
        Reset
      </.button>
      <.button type="submit" size="sm" variant="solid" class="flex-1">Apply</.button>
    </.dropdown_custom>

    <:submenu :for={facet <- @facets} id={facet.id} class="w-52">
      <.dropdown_checkbox_group :if={facet.kind == :checkbox} field={@form[facet.id]}>
        <:checkbox :for={{value, label, count} <- facet.options} value={value}>
          {label}
          <span class="ml-auto text-xs text-foreground-softer">{count}</span>
        </:checkbox>
      </.dropdown_checkbox_group>
      <.dropdown_radio_group :if={facet.kind == :radio} field={@form[facet.id]} deselectable>
        <:radio :for={{value, label, count} <- facet.options} value={value}>
          {label}
          <span class="ml-auto text-xs text-foreground-softer">{count}</span>
        </:radio>
      </.dropdown_radio_group>
    </:submenu>
  </.dropdown>
</.form>
```

```elixir
# Each change updates the draft, which drives the counts on the submenu triggers.
def handle_event("change", %{"filters" => params}, socket) do
  draft = normalize(params)
  {:noreply, assign(socket, draft: draft, form: to_form(draft, as: :filters))}
end

def handle_event("apply", %{"filters" => params}, socket) do
  applied = normalize(params)

  {:noreply,
   assign(socket,
     applied: applied,
     applied_count: Enum.sum_by(@facets, &selected_count(applied, &1)),
     draft: applied,
     form: to_form(applied, as: :filters)
   )}
end

# Closing the panel without applying discards the draft.
def handle_event("discard", _params, socket) do
  %{applied: applied} = socket.assigns
  {:noreply, assign(socket, draft: applied, form: to_form(applied, as: :filters))}
end
```

#### Row action menu

Compact ellipsis trigger inside a list row, `placement="bottom-end"` so the panel aligns with the row's edge. The standard pattern for table-cell actions.

```heex
<.dropdown placement="bottom-end">
  <:toggle class="size-8 justify-center rounded-base hover:highlight">
    <.icon name="hero-ellipsis-horizontal" class="icon" />
    <span class="sr-only">Actions</span>
  </:toggle>

  <.dropdown_button>
    <.icon name="hero-eye" class="icon" /> View
  </.dropdown_button>
  <.dropdown_button>
    <.icon name="hero-envelope" class="icon" /> Resend email
  </.dropdown_button>
  <.dropdown_separator />
  <.dropdown_button class="text-danger">
    <.icon name="hero-trash" class="icon" /> Void
  </.dropdown_button>
</.dropdown>
```

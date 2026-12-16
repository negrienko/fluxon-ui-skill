# Fluxon.Components.Table

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.table>`, `<.table_body>`, `<.table_head>`, `<.table_row>`.

**Contents**

- API
- Examples: table

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Table.html

A compound table system for displaying structured data with custom cell content and styling.

Table is a pure-markup component family with no client-side state. It composes a semantic `<table>` element from a small set of slot-driven helpers that map directly onto native table elements (`<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`), while applying consistent borders, spacing, and typography from your design tokens. Because each helper renders a real table element rather than styled `<div>`s, the native table semantics and structure of the markup are preserved.

The system is composed of four pieces designed to be used together:

- `table/1`: the outer `<table>` container that sets minimum width and base typography.
- `table_head/1`: a `<thead>` section whose columns are declared through the `:col` slot.
- `table_body/1`: a `<tbody>` wrapper for one or more rows.
- `table_row/1`: a `<tr>` whose cells are declared through the `:cell` slot.

A typical structure looks like this:

```elixir
table
├── table_head
│   └── :col slots (rendered as <th>)
└── table_body
    └── table_row
        └── :cell slots (rendered as <td>)
```

###### Slot attributes pass through to cells

Both `:col` and `:cell` declare `validate_attrs: false`, which means any HTML or Phoenix attribute placed on the slot is forwarded to the rendered `<th>` or `<td>`. This is how you attach `phx-click` to a header for sortable columns, set per-cell `colspan` and `rowspan`, override `class` on a single cell, or wire up `data-*` attributes used by row-level interactions.

#### Usage

Render a basic data table with headers and rows:

```heex
<.table>
  <.table_head>
    <:col>Name</:col>
    <:col>Status</:col>
    <:col>Email</:col>
  </.table_head>

  <.table_body>
    <.table_row>
      <:cell>Alice Smith</:cell>
      <:cell>New</:cell>
      <:cell>alice@example.com</:cell>
    </.table_row>
    <.table_row>
      <:cell>Bob Johnson</:cell>
      <:cell>In Progress</:cell>
      <:cell>bob@example.com</:cell>
    </.table_row>
  </.table_body>
</.table>
```

Each `:col` becomes a `<th>` with consistent padding and a muted label color. Each `:cell` becomes a `<td>` with matching horizontal padding so columns line up vertically. The first and last cells of every row receive an extra inset on `sm` and larger viewports so the column edges align with surrounding content.

#### Rendering Rows from a List

In practice, rows are almost always generated from a server-side collection with `:for`:

```heex
<.table>
  <.table_head>
    <:col>Customer</:col>
    <:col>Plan</:col>
    <:col>Status</:col>
  </.table_head>

  <.table_body>
    <.table_row :for={customer <- @customers}>
      <:cell>{customer.name}</:cell>
      <:cell>{customer.plan}</:cell>
      <:cell>
        <.badge color={customer.status_color}>{customer.status}</.badge>
      </:cell>
    </.table_row>
  </.table_body>
</.table>
```

Wrap the rendering in a [`Phoenix.Component.form/1`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.Component.html#form/1), a streamed assign, or any other source as needed. The component does not impose any specific data shape.

#### Rich Cell Content

Cells accept arbitrary content, not just text. Combine avatars, badges, icons, and multi-line layouts inside a single `:cell` to build dense, scannable rows:

```heex
<.table>
  <.table_head>
    <:col>Lead</:col>
    <:col>Stage</:col>
    <:col>Contact</:col>
    <:col></:col>
  </.table_head>

  <.table_body>
    <.table_row>
      <:cell class="w-full flex items-center gap-2">
        <img src="https://i.pravatar.cc/150?u=1" class="size-9 rounded-full" />
        <div class="flex flex-col gap-0.5">
          <span class="font-semibold">Sarah Johnson</span>
          <span class="text-zinc-400 text-sm/3">Product Manager</span>
        </div>
      </:cell>
      <:cell>
        <.badge color="green">Active</.badge>
      </:cell>
      <:cell>sarah.j@example.com</:cell>
      <:cell>
        <.icon name="hero-ellipsis-horizontal" class="size-5" />
      </:cell>
    </.table_row>
  </.table_body>
</.table>
```

Cells are styled with `whitespace-nowrap` by default so single-line content does not wrap unexpectedly. Override this by passing `whitespace-normal` (or any other Tailwind utility) through the cell's `class` attribute when wrapping is desired.

#### Per-Column and Per-Cell Overrides

Both `:col` and `:cell` accept a `class` attribute that is merged with the component's base styles. Use this to control alignment, width, or visibility per column without reaching for global table CSS:

```heex
<.table>
  <.table_head>
    <:col class="w-12">#</:col>
    <:col>Description</:col>
    <:col class="text-right">Amount</:col>
  </.table_head>

  <.table_body>
    <.table_row :for={{item, index} <- Enum.with_index(@items, 1)}>
      <:cell class="text-foreground-softest">{index}</:cell>
      <:cell>{item.description}</:cell>
      <:cell class="text-right font-mono">{format_money(item.amount)}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

Because both slots forward arbitrary attributes, native HTML attributes such as `colspan`, `rowspan`, `scope`, and `headers` are also accepted on the slot directly.

#### Sortable Columns

Headers can trigger LiveView events by attaching `phx-click` (and any related `phx-value-*`) directly to a `:col` slot. Because the column slot forwards arbitrary attributes, sorting is implemented entirely on the server with no extra wiring:

```heex
<.table>
  <.table_head>
    <:col phx-click="sort" phx-value-column="name" class="cursor-pointer">
      <div class="flex items-center gap-1">
        Lead <.icon name="hero-chevron-up-down" class="size-4 text-zinc-500" />
      </div>
    </:col>
    <:col phx-click="sort" phx-value-column="stage" class="cursor-pointer">
      <div class="flex items-center gap-1">
        Stage <.icon name="hero-chevron-up-down" class="size-4 text-zinc-500" />
      </div>
    </:col>
    <:col>Contact</:col>
  </.table_head>

  <.table_body>
    <.table_row :for={lead <- @leads}>
      <:cell>{lead.name}</:cell>
      <:cell>{lead.stage}</:cell>
      <:cell>{lead.email}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

Handle the event on the LiveView and re-render the table with the new ordering:

```elixir
def handle_event("sort", %{"column" => column}, socket) do
  {:noreply, assign(socket, :leads, sort_leads(socket.assigns.leads, column))}
end
```

Use a different chevron icon (`hero-chevron-up`, `hero-chevron-down`) on the active column to indicate the current direction. Drive the icon choice from a server assign so it stays in sync with the actual ordering.

#### Row Selection

Place a [`Fluxon.Components.Checkbox`](Fluxon.Components.Checkbox.html) in the first column of both the header and each row to build a multi-select pattern. The header checkbox can drive a "select all" action while per-row checkboxes feed back into a form input array:

```heex
<.table>
  <.table_head>
    <:col class="w-8"><.checkbox name="select-all" phx-click="toggle_all" /></:col>
    <:col>Lead</:col>
    <:col>Stage</:col>
    <:col>Contact</:col>
  </.table_head>

  <.table_body>
    <.table_row :for={lead <- @leads}>
      <:cell>
        <.checkbox name="selected_leads[]" value={lead.id} checked={lead.id in @selected} />
      </:cell>
      <:cell>{lead.name}</:cell>
      <:cell>{lead.stage}</:cell>
      <:cell>{lead.email}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

Wrap the table in a `<.form>` element when the selected ids should be submitted along with a bulk action button.

#### Clickable Rows

Rows accept any `phx-*` attribute through `:rest`, which makes it straightforward to navigate or trigger an event when a row is clicked. Combine this with `cursor-pointer` and a hover background utility to communicate that the row is interactive:

```heex
<.table>
  <.table_head>
    <:col>Customer</:col>
    <:col>Status</:col>
    <:col>Last Order</:col>
  </.table_head>

  <.table_body>
    <.table_row
      :for={customer <- @customers}
      class="cursor-pointer hover:highlight"
      phx-click="show_customer"
      phx-value-id={customer.id}
    >
      <:cell>
        <div class="flex items-center gap-2">
          <img src={customer.avatar} class="size-8 rounded-full" />
          <span class="font-medium">{customer.name}</span>
        </div>
      </:cell>
      <:cell><.badge color="green">Active</.badge></:cell>
      <:cell>{customer.last_order_date}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

For direct client-side navigation without a server round trip, use [`Phoenix.LiveView.JS.navigate/2`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html#navigate/2) instead. Adding `tabindex="0"` and a focus style exposes the row to keyboard navigation:

```heex
<.table_row
  :for={project <- @projects}
  tabindex="0"
  class={[
    "group cursor-pointer",
    "hover:highlight",
    "focus:outline-hidden focus-visible:bg-zinc-50"
  ]}
  phx-click={JS.navigate(~p"/projects/#{project.id}")}
>
  <:cell>
    <div class="flex items-center justify-between">
      <span class="font-medium">{project.name}</span>
      <.icon
        name="hero-arrow-right"
        class="size-4 text-zinc-400 opacity-0 group-hover:opacity-100 transition-opacity"
      />
    </div>
  </:cell>
  <:cell><.badge color={project.status_color}>{project.status}</.badge></:cell>
</.table_row>
```

###### Avoid nested interactive controls inside clickable rows

Putting a `<button>`, `<a>`, or other interactive element inside a row that already has `phx-click` produces nested click targets and ambiguous keyboard semantics. When a row needs both a primary navigation action and inline controls (for example a delete button), keep the row non-interactive and place the primary action on a dedicated cell, or stop event propagation on the inner control.

#### Empty States

The component does not render an empty state automatically. Render a single full-width row when the data source is empty so the table keeps its structure:

```heex
<.table>
  <.table_head>
    <:col>Name</:col>
    <:col>Status</:col>
    <:col>Email</:col>
  </.table_head>

  <.table_body>
    <.table_row :if={@customers == []}>
      <:cell colspan="3" class="text-center text-foreground-softer py-8">
        No customers yet.
      </:cell>
    </.table_row>

    <.table_row :for={customer <- @customers}>
      <:cell>{customer.name}</:cell>
      <:cell>{customer.status}</:cell>
      <:cell>{customer.email}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Examples

Invoice line items with right-aligned amounts and a summary row:

```heex
<.table>
  <.table_head>
    <:col>Item</:col>
    <:col class="text-right w-24">Qty</:col>
    <:col class="text-right w-32">Unit Price</:col>
    <:col class="text-right w-32">Total</:col>
  </.table_head>

  <.table_body>
    <.table_row :for={line <- @invoice.lines}>
      <:cell>
        <div class="font-medium">{line.name}</div>
        <div class="text-sm text-foreground-softer">{line.description}</div>
      </:cell>
      <:cell class="text-right">{line.quantity}</:cell>
      <:cell class="text-right font-mono">{format_money(line.unit_price)}</:cell>
      <:cell class="text-right font-mono">{format_money(line.total)}</:cell>
    </.table_row>

    <.table_row class="font-semibold">
      <:cell colspan="3" class="text-right">Total due</:cell>
      <:cell class="text-right font-mono">{format_money(@invoice.total)}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

Streamed user list with avatars, role badges, and a row-level menu:

```heex
<.table>
  <.table_head>
    <:col>User</:col>
    <:col>Role</:col>
    <:col>Joined</:col>
    <:col class="w-12"></:col>
  </.table_head>

  <.table_body id="users" phx-update="stream">
    <.table_row :for={{dom_id, user} <- @streams.users} id={dom_id}>
      <:cell>
        <div class="flex items-center gap-3">
          <img src={user.avatar_url} class="size-9 rounded-full" />
          <div class="flex flex-col">
            <span class="font-medium">{user.name}</span>
            <span class="text-foreground-softer text-sm">{user.email}</span>
          </div>
        </div>
      </:cell>
      <:cell>
        <.badge color={role_color(user.role)}>{user.role}</.badge>
      </:cell>
      <:cell>{Calendar.strftime(user.inserted_at, "%b %d, %Y")}</:cell>
      <:cell>
        <.dropdown>
          <:trigger>
            <.button variant="ghost" size="sm" aria-label="User actions">
              <.icon name="hero-ellipsis-horizontal" class="size-4" />
            </.button>
          </:trigger>
          <.dropdown_item phx-click="edit_user" phx-value-id={user.id}>
            Edit
          </.dropdown_item>
          <.dropdown_item phx-click="remove_user" phx-value-id={user.id} data-confirm="Remove this user?">
            Remove
          </.dropdown_item>
        </.dropdown>
      </:cell>
    </.table_row>
  </.table_body>
</.table>
```

Sortable customer table with a server-driven sort indicator:

```heex
<.table>
  <.table_head>
    <:col phx-click="sort" phx-value-column="name" class="cursor-pointer">
      <div class="flex items-center gap-1">
        Customer
        <.icon name={sort_icon(@sort, :name)} class="size-4 text-zinc-500" />
      </div>
    </:col>
    <:col phx-click="sort" phx-value-column="created_at" class="cursor-pointer">
      <div class="flex items-center gap-1">
        Created
        <.icon name={sort_icon(@sort, :created_at)} class="size-4 text-zinc-500" />
      </div>
    </:col>
    <:col>Plan</:col>
  </.table_head>

  <.table_body>
    <.table_row :for={customer <- @customers}>
      <:cell>{customer.name}</:cell>
      <:cell>{Calendar.strftime(customer.inserted_at, "%b %d, %Y")}</:cell>
      <:cell>{customer.plan}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

Bulk-action table with row selection wrapped in a form:

```heex
<.form for={%{}} phx-submit="archive_selected">
  <.table>
    <.table_head>
      <:col class="w-8">
        <.checkbox name="select-all" phx-click={JS.dispatch("toggle-all", to: "#users")} />
      </:col>
      <:col>User</:col>
      <:col>Status</:col>
    </.table_head>

    <.table_body id="users">
      <.table_row :for={user <- @users}>
        <:cell>
          <.checkbox name="user_ids[]" value={user.id} />
        </:cell>
        <:cell>{user.name}</:cell>
        <:cell>{user.status}</:cell>
      </.table_row>
    </.table_body>
  </.table>

  <.button type="submit" class="mt-4">Archive selected</.button>
</.form>
```


#### Component reference

##### `<.table>`

Renders the outer `<table>` container with base typography and spacing.

Use this as the wrapper for any data table. The container sets a minimum width so the table behaves predictably inside flex and grid parents, applies the design system's text size and foreground color, and aligns text to the start. It does not impose any borders, striping, or hover effects of its own; those concerns are handled by the child components.

Place a `table_head/1` and a `table_body/1` inside this component to declare columns and rows. Any HTML attribute (including `id`, `aria-*`, and `phx-*`) is forwarded to the underlying `<table>` element through the global `:rest` attribute.

#### Attributes

- `class` (`:any`) - Additional CSS classes merged with the table's base typography and width styles. Use this to override the minimum width, swap text colors, or add a wrapper border by composing utilities such as `min-w-0`, `text-base`, or `border` on the element.
  Defaults to `nil`.
- Global attributes are accepted. Arbitrary HTML attributes forwarded to the underlying `<table>` element.

#### Slots

- `inner_block` (required) - The body of the table. Should contain a `table_head/1` for column declarations and a `table_body/1` for row content. Other table-level elements such as `<caption>` or `<colgroup>` may also be placed here when needed.

##### `<.table_body>`

Renders a `<tbody>` wrapper that contains the table's rows.

Use this inside a `table/1` to group one or more `table_row/1` components. The component does not apply any styling of its own and exists primarily to preserve semantic table structure and to give callers a stable place to attach LiveView features such as `id`, `phx-update="stream"`, and `phx-update="ignore"`.

#### Basic Usage

```heex
<.table_body>
  <.table_row>
    <:cell>John Smith</:cell>
    <:cell>john@example.com</:cell>
    <:cell>Active</:cell>
  </.table_row>
</.table_body>
```

#### Streaming Rows

```heex
<.table_body id="users" phx-update="stream">
  <.table_row :for={{dom_id, user} <- @streams.users} id={dom_id}>
    <:cell>{user.name}</:cell>
    <:cell>{user.email}</:cell>
  </.table_row>
</.table_body>
```

#### Attributes

- `class` (`:any`) - Additional CSS classes for the underlying `<tbody>` element. Useful for applying striping with `[&>tr:nth-child(even)]:bg-zinc-50` or restricting hover effects to body rows only.
  Defaults to `nil`.
- Global attributes are accepted. Arbitrary HTML attributes forwarded to the underlying `<tbody>` element. Set `id` and `phx-update="stream"` here when rendering streamed rows.

#### Slots

- `inner_block` (required) - The body content. Typically a series of `table_row/1` entries rendered with `:for`.

##### `<.table_head>`

Renders a `<thead>` section with one `<th>` per `:col` slot.

Use this inside a `table/1` to declare the columns of a table. Each entry in the `:col` slot becomes a header cell with consistent padding, a muted label color, and left-aligned text. Because `:col` declares `validate_attrs: false`, any attribute placed on the slot is forwarded to the rendered `<th>`, which is the recommended way to attach `phx-click` for sortable columns or to set per-column `class` overrides for width and alignment.

#### Basic Usage

```heex
<.table_head>
  <:col>Name</:col>
  <:col>Email</:col>
  <:col>Status</:col>
</.table_head>
```

#### Column Width and Alignment

```heex
<.table_head>
  <:col class="w-12">#</:col>
  <:col>Description</:col>
  <:col class="text-right w-32">Amount</:col>
</.table_head>
```

#### Sortable Columns

```heex
<.table_head>
  <:col phx-click="sort" phx-value-column="name" class="cursor-pointer">
    <div class="flex items-center gap-1">
      Name <.icon name="hero-chevron-up-down" class="size-4" />
    </div>
  </:col>
</.table_head>
```

#### Attributes

- `class` (`:any`) - Additional CSS classes merged with the header's base muted text color and bottom border. Use this to swap the border color, change the header background, or apply sticky positioning with utilities like `sticky top-0 bg-background`.
  Defaults to `nil`.
- Global attributes are accepted. Arbitrary HTML attributes forwarded to the underlying `<thead>` element.

#### Slots

- `col` (required) - Declares a column header. Each slot entry renders as a `<th>` with consistent padding and label styling. The slot does not validate its attributes, so any HTML attribute (`class`, `colspan`, `scope`) or Phoenix binding (`phx-click`, `phx-value-*`) placed on the slot is forwarded to the rendered cell. Passing a `class` here overrides width and alignment for that column.

##### `<.table_row>`

Renders a `<tr>` with one `<td>` per `:cell` slot.

Use this inside a `table_body/1` to render a single row of data. Each entry in the `:cell` slot becomes a body cell with consistent padding, vertical rhythm, and `whitespace-nowrap` so single-line content does not wrap. Rows render with a bottom border that is automatically removed on the last row of the body, keeping the table visually balanced without manual class overrides.

Because `:cell` declares `validate_attrs: false`, any attribute placed on the slot (including `class`, `colspan`, `rowspan`, and `data-*`) is forwarded to the rendered `<td>`. The row itself accepts any `phx-*` binding through `:rest`, which is the recommended way to make a row clickable or navigable.

#### Basic Usage

```heex
<.table_row>
  <:cell>John Smith</:cell>
  <:cell>john@example.com</:cell>
  <:cell>Active</:cell>
</.table_row>
```

#### Rich Cell Content

```heex
<.table_row>
  <:cell class="w-full flex items-center gap-2">
    <img src={@user.avatar} class="size-9 rounded-full" />
    <div class="flex flex-col">
      <span class="font-semibold">{@user.name}</span>
      <span class="text-zinc-400 text-sm">{@user.role}</span>
    </div>
  </:cell>
  <:cell><.badge color="green">Active</.badge></:cell>
</.table_row>
```

#### Clickable Row

```heex
<.table_row
  class="cursor-pointer hover:highlight"
  phx-click="show_customer"
  phx-value-id={@customer.id}
>
  <:cell>{@customer.name}</:cell>
  <:cell>{@customer.email}</:cell>
</.table_row>
```

#### Spanning Cells

```heex
<.table_row>
  <:cell colspan="3" class="text-center text-foreground-softer py-8">
    No results found.
  </:cell>
</.table_row>
```

#### Attributes

- `class` (`:any`) - Additional CSS classes merged with the row's base bottom-border style. Use this to add `cursor-pointer` and a hover background for clickable rows, to apply a different border color, or to highlight rows based on row state with `data-*` variants.
  Defaults to `nil`.
- Global attributes are accepted. Arbitrary HTML attributes forwarded to the underlying `<tr>` element. Includes any `phx-*` binding (`phx-click`, `phx-value-*`), standard HTML attributes (`id`, `tabindex`), and `data-*` attributes used to drive row-level styling.

#### Slots

- `cell` (required) - Declares a body cell. Each slot entry renders as a `<td>` with consistent padding and `whitespace-nowrap`. The slot does not validate its attributes, so any HTML attribute (`class`, `colspan`, `rowspan`, `headers`) or `data-*` binding placed on the slot is forwarded to the rendered cell. Pass `class="whitespace-normal"` to allow content to wrap, or `class="text-right"` to align numeric columns.

## Examples: table

Source: https://fluxonui.com/components/table

Structured data table with header, body, row, and cell slots.

#### Basic

```heex
<.table>
  <.table_head>
    <:col>Name</:col>
    <:col>Email</:col>
    <:col>Role</:col>
  </.table_head>
  <.table_body>
    <.table_row :for={user <- @users}>
      <:cell>{user.name}</:cell>
      <:cell>{user.email}</:cell>
      <:cell>{user.role}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Column layout

Set column widths with `<colgroup>` and align cells via `class` on each `:cell`. Numeric columns read better right-aligned with `font-mono`.

```heex
<.table>
  <colgroup>
    <col class="w-12" />
    <col />
    <col class="w-24" />
    <col class="w-32" />
  </colgroup>
  <.table_head>
    <:col>#</:col>
    <:col>Description</:col>
    <:col class="text-right">Qty</:col>
    <:col class="text-right">Amount</:col>
  </.table_head>
  <.table_body>
    <.table_row :for={{item, idx} <- Enum.with_index(@items, 1)}>
      <:cell class="text-foreground-softest">{idx}</:cell>
      <:cell>{item.name}</:cell>
      <:cell class="text-right font-mono">{item.qty}</:cell>
      <:cell class="text-right font-mono">{item.amount}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Rich content

Cells accept any markup. Compose avatars, badges, and stacked text inside a single `:cell`.

```heex
<.table>
  <.table_head>
    <:col>User</:col>
    <:col>Department</:col>
    <:col>Last login</:col>
    <:col>Status</:col>
  </.table_head>
  <.table_body>
    <.table_row :for={user <- @users}>
      <:cell class="w-full">
        <div class="flex items-center gap-3">
          <img src={user.avatar} class="size-9 rounded-full" />
          <div class="flex flex-col gap-0.5">
            <span class="font-semibold">{user.name}</span>
            <span class="text-foreground-softer text-sm">{user.role}</span>
          </div>
        </div>
      </:cell>
      <:cell>{user.department}</:cell>
      <:cell class="text-foreground-softer">{user.last_login}</:cell>
      <:cell>
        <.badge color={if user.status == "Active", do: "success", else: "warning"}>
          {user.status}
        </.badge>
      </:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Row actions

```heex
<.table>
  <.table_head>
    <:col>Project</:col>
    <:col>Owner</:col>
    <:col>Updated</:col>
    <:col class="w-12 text-right"></:col>
  </.table_head>
  <.table_body>
    <.table_row :for={project <- @projects}>
      <:cell class="font-medium">{project.name}</:cell>
      <:cell>{project.owner}</:cell>
      <:cell class="text-foreground-softer">{project.updated}</:cell>
      <:cell class="text-right">
        <.dropdown placement="bottom-end">
          <:toggle class="size-8 justify-center rounded-base hover:highlight">
            <.icon name="hero-ellipsis-horizontal" class="icon" />
            <span class="sr-only">Project actions</span>
          </:toggle>

          <.dropdown_button>
            <.icon name="hero-pencil" class="icon" /> Edit
          </.dropdown_button>
          <.dropdown_button>
            <.icon name="hero-eye" class="icon" /> View
          </.dropdown_button>
          <.dropdown_button class="text-danger data-highlighted:bg-danger-soft/50">
            <.icon name="hero-trash" class="icon" /> Delete
          </.dropdown_button>
        </.dropdown>
      </:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Selectable rows

Pure CSS row state. Drop a checkbox in the first cell and apply `has-checked:highlight-strong` on the row to tint the selection without any LiveView wiring.

```heex
<.table>
  <colgroup>
    <col class="w-12" />
    <col />
    <col />
    <col />
  </colgroup>
  <.table_head>
    <:col class="pl-4!">
      <div class="flex items-center">
        <.checkbox
          name="select-all"
          onclick="this.closest('table').querySelectorAll('tbody input[type=checkbox]').forEach(c => c.checked = this.checked)"
        />
      </div>
    </:col>
    <:col>Name</:col>
    <:col>Email</:col>
    <:col>Role</:col>
  </.table_head>
  <.table_body>
    <.table_row
      :for={user <- @users}
      class="group has-checked:highlight-strong hover:highlight"
    >
      <:cell class="relative pl-4!">
        <span class="absolute inset-y-0 left-0 hidden w-[2px] bg-primary group-has-checked:block"></span>
        <div class="flex items-center">
          <.checkbox name={"row-#{user.id}"} />
        </div>
      </:cell>
      <:cell class="font-medium">{user.name}</:cell>
      <:cell>{user.email}</:cell>
      <:cell>{user.role}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Clickable rows

Bind `phx-click` on `table_row` for whole-row interactions. Pair with `cursor-pointer` and a hover tint so the affordance is obvious.

```heex
<.table>
  <.table_head>
    <:col>Lead</:col>
    <:col>Stage</:col>
    <:col>Contact</:col>
  </.table_head>
  <.table_body>
    <.table_row
      :for={lead <- @leads}
      id={"lead-#{lead.id}"}
      phx-click={
        Fluxon.open_dialog("lead-details-modal")
        |> JS.push("load-lead", value: %{id: lead.id})
      }
      class="cursor-pointer hover:highlight"
    >
      <:cell class="font-medium">{lead.name}</:cell>
      <:cell>{lead.stage}</:cell>
      <:cell>{lead.contact}</:cell>
    </.table_row>
  </.table_body>
</.table>

<.modal id="lead-details-modal" class="w-[480px]" on_close={JS.push("reset-lead")}>
  <div :if={!@lead} class="animate-pulse space-y-4">
    <%# Skeleton placeholders here while data is loading %>
  </div>

  <div :if={@lead} class="space-y-5 animate-in fade-in duration-200">
    <%# Lead details rendered once @lead is populated %>
  </div>
</.modal>

# In the LiveView:
def handle_event("load-lead", %{"id" => id}, socket) do
  Process.send_after(self(), {:lead_loaded, id}, 800)
  {:noreply, assign(socket, lead: nil)}
end

def handle_event("reset-lead", _, socket) do
  {:noreply, assign(socket, lead: nil)}
end

def handle_info({:lead_loaded, id}, socket) do
  {:noreply, assign(socket, lead: Leads.get!(id))}
end
```

#### Compact layout

Tighten `py-*` on cells and drop the type scale to pack more rows on screen.

```heex
<div class="w-full max-w-2xl overflow-x-auto">
  <.table class="text-sm">
    <.table_head>
      <:col class="py-2">Name</:col>
      <:col class="py-2">Email</:col>
      <:col class="py-2">Role</:col>
      <:col class="py-2">Status</:col>
    </.table_head>
    <.table_body>
      <.table_row :for={
        user <- [
          %{name: "Emma Davis", email: "emma@example.com", role: "Designer", status: "Active"},
          %{name: "Ryan Miller", email: "ryan@example.com", role: "Developer", status: "Busy"},
          %{name: "Sofia Garcia", email: "sofia@example.com", role: "Manager", status: "Away"},
          %{name: "James Wilson", email: "james@example.com", role: "Developer", status: "Active"}
        ]
      }>
        <:cell class="py-2 font-medium">{user.name}</:cell>
        <:cell class="py-2">{user.email}</:cell>
        <:cell class="py-2">{user.role}</:cell>
        <:cell class="py-2">
          <.badge
            size="sm"
            color={
              case user.status do
                "Active" -> "success"
                "Busy" -> "warning"
                "Away" -> "primary"
                _ -> "primary"
              end
            }
          >
            {user.status}
          </.badge>
        </:cell>
      </.table_row>
    </.table_body>
  </.table>
</div>
```

#### Summary row

Use `colspan` on a `:cell` to merge columns. Combine with a `font-semibold` row class for totals.

```heex
<.table>
  <.table_head>
    <:col>Item</:col>
    <:col class="text-right">Qty</:col>
    <:col class="text-right">Unit</:col>
    <:col class="text-right">Total</:col>
  </.table_head>
  <.table_body>
    <.table_row :for={line <- @invoice.lines}>
      <:cell>
        <div class="font-medium">{line.name}</div>
        <div class="text-sm text-foreground-softer">{line.note}</div>
      </:cell>
      <:cell class="text-right font-mono">{line.qty}</:cell>
      <:cell class="text-right font-mono">{line.unit}</:cell>
      <:cell class="text-right font-mono">{line.total}</:cell>
    </.table_row>

    <.table_row class="font-semibold">
      <:cell colspan="3" class="text-right">Total due</:cell>
      <:cell class="text-right font-mono">{@invoice.total}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Empty state

The component does not render an empty state automatically. Span a single full-width row so the table keeps its frame even with no data.

```heex
<.table>
  <.table_head>
    <:col>Name</:col>
    <:col>Email</:col>
    <:col>Role</:col>
    <:col>Status</:col>
  </.table_head>
  <.table_body>
    <.table_row :if={@users == []}>
      <:cell colspan="4" class="text-center py-12">
        <div class="flex flex-col items-center gap-3">
          <.icon name="hero-user-group" class="size-8 text-foreground-softest" />
          <div>
            <h3 class="font-medium text-foreground">No users yet</h3>
            <p class="text-sm text-foreground-softer">
              Invite teammates to start collaborating.
            </p>
          </div>
          <.button size="sm">
            <.icon name="hero-plus" class="icon" /> Add user
          </.button>
        </div>
      </:cell>
    </.table_row>

    <.table_row :for={user <- @users}>
      <:cell>{user.name}</:cell>
      <:cell>{user.email}</:cell>
      <:cell>{user.role}</:cell>
      <:cell>{user.status}</:cell>
    </.table_row>
  </.table_body>
</.table>
```

#### Loading skeleton

Render placeholder rows while data loads. Sized blocks with `animate-pulse` avoid layout shift when real rows arrive.

```heex
<div class="w-full max-w-3xl overflow-x-auto">
  <.table>
    <.table_head>
      <:col>Name</:col>
      <:col>Email</:col>
      <:col>Role</:col>
      <:col>Status</:col>
    </.table_head>
    <.table_body>
      <.table_row :for={_ <- 1..5}>
        <:cell>
          <div class="flex items-center gap-3">
            <div class="size-8 rounded-full bg-sunken animate-pulse"></div>
            <div class="h-4 w-36 bg-sunken rounded animate-pulse"></div>
          </div>
        </:cell>
        <:cell>
          <div class="h-4 w-44 bg-sunken rounded animate-pulse"></div>
        </:cell>
        <:cell>
          <div class="h-4 w-28 bg-sunken rounded animate-pulse"></div>
        </:cell>
        <:cell>
          <div class="h-6 w-16 bg-sunken rounded animate-pulse"></div>
        </:cell>
      </.table_row>
    </.table_body>
  </.table>
</div>
```

#### Sortable columns

Forward `phx-click` through the `:col` slot and drive the chevron icon from a server assign so the indicator stays in sync with the actual ordering.

```heex
<.table>
  <.table_head>
    <:col phx-click="sort" phx-value-column="name" class="cursor-pointer hover:highlight">
      <div class="flex items-center gap-1">
        Name
        <.icon name={sort_icon(@sort, :name)} class="size-3.5 text-foreground-softer" />
      </div>
    </:col>
    <:col phx-click="sort" phx-value-column="email" class="cursor-pointer hover:highlight">
      <div class="flex items-center gap-1">
        Email
        <.icon name={sort_icon(@sort, :email)} class="size-3.5 text-foreground-softer" />
      </div>
    </:col>
    <:col phx-click="sort" phx-value-column="role" class="cursor-pointer hover:highlight">
      <div class="flex items-center gap-1">
        Role
        <.icon name={sort_icon(@sort, :role)} class="size-3.5 text-foreground-softer" />
      </div>
    </:col>
  </.table_head>
  <.table_body>
    <.table_row :for={user <- @users}>
      <:cell class="font-medium">{user.name}</:cell>
      <:cell>{user.email}</:cell>
      <:cell>{user.role}</:cell>
    </.table_row>
  </.table_body>
</.table>

# Pick the chevron icon from server state so the indicator stays in sync
# with the actual ordering.
defp sort_icon(%{column: c, direction: :asc}, c), do: "hero-chevron-up"
defp sort_icon(%{column: c, direction: :desc}, c), do: "hero-chevron-down"
defp sort_icon(_, _), do: "hero-chevron-up-down"
```

#### Inventory dashboard

A composition that combines `colgroup` widths, sortable headers, row selection, status badges, and a per-row action.

```heex
<header class="flex items-center justify-between border-b border-base p-4">
  <div>
    <h3 class="font-semibold">Products</h3>
    <p class="text-sm text-foreground-softer">{length(@products)} items in stock</p>
  </div>

  <div class="flex items-center gap-2">
    <.input name="search" placeholder="Search products">
      <:inner_prefix>
        <.icon name="hero-magnifying-glass" class="size-4 text-foreground-softer" />
      </:inner_prefix>
    </.input>
    <.button variant="outline" size="sm">
      <.icon name="hero-funnel" class="icon" /> Filter
    </.button>
    <.button size="sm">
      <.icon name="hero-plus" class="icon" /> Add product
    </.button>
  </div>
</header>

<.table>
  <colgroup>
    <col class="w-10" />
    <col class="w-28" />
    <col />
    <col class="w-32" />
    <col class="w-32" />
    <col class="w-20" />
    <col class="w-12" />
  </colgroup>
  <.table_head>
    <:col class="pl-4!">
      <div class="flex items-center">
        <.checkbox
          name="select-all"
          onclick="this.closest('table').querySelectorAll('tbody input[type=checkbox]').forEach(c => c.checked = this.checked)"
        />
      </div>
    </:col>
    <:col>SKU</:col>
    <:col phx-click="sort" phx-value-column="product_name">
      <button class="-mx-2 flex cursor-pointer items-center gap-1 rounded-base px-2 py-1 hover:highlight">
        Product
        <.icon name={sort_icon(@sort, :product_name)} class="size-3.5 text-foreground-softest" />
      </button>
    </:col>
    <:col phx-click="sort" phx-value-column="category">
      <button class="-mx-2 flex cursor-pointer items-center gap-1 rounded-base px-2 py-1 hover:highlight">
        Category
        <.icon name={sort_icon(@sort, :category)} class="size-3.5 text-foreground-softest" />
      </button>
    </:col>
    <:col>Status</:col>
    <:col class="text-center" phx-click="sort" phx-value-column="quantity">
      <button class="mx-auto flex cursor-pointer items-center gap-1 rounded-base px-2 py-1 hover:highlight">
        Qty
        <.icon name={sort_icon(@sort, :quantity)} class="size-3.5 text-foreground-softest" />
      </button>
    </:col>
    <:col class="pr-4!"></:col>
  </.table_head>

  <.table_body>
    <.table_row
      :for={product <- @products}
      class="group hover:highlight has-checked:highlight-strong"
    >
      <:cell class="relative pl-4!">
        <span class="absolute inset-y-0 left-0 hidden w-[2px] bg-primary group-has-checked:block">
        </span>
        <div class="flex items-center">
          <.checkbox name={"product-#{product.id}"} />
        </div>
      </:cell>
      <:cell class="font-mono text-foreground-softer text-xs">{product.sku}</:cell>
      <:cell class="font-medium">{product.product_name}</:cell>
      <:cell>{product.category}</:cell>
      <:cell>
        <.badge color={status_color(product.stock_status)} variant="soft">
          {product.stock_status}
        </.badge>
      </:cell>
      <:cell class="text-center font-mono">{product.quantity}</:cell>
      <:cell class="pr-4! text-right">
        <.button variant="ghost" size="icon-sm" aria-label="View product">
          <.icon name="hero-eye" class="icon" />
        </.button>
      </:cell>
    </.table_row>
  </.table_body>
</.table>
```

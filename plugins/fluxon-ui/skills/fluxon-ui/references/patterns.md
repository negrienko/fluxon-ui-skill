# Page patterns with Fluxon UI

These patterns show how to compose Fluxon components into full screens. They are not official templates. They use only the public component API of Fluxon v3.5.0. Before you copy a pattern, read the reference file of each component in it, because a pattern shows only some of the attributes.

All examples assume `use Fluxon` in `html_helpers`, the `<.icon>` function of Phoenix CoreComponents, and verified routes (`~p`).

**Contents**

- Layout rules
- App shell: sidebar, mobile sheet, toaster
- List page: header, filters, table, row actions, empty state
- Form page
- Form in a modal
- Confirmation of a destructive action
- Detail panel in a sheet
- Settings page with tabs
- Feedback states: toast, alert, loading
- Auth screen
- Architecture notes

## Layout rules

- Page background `bg-base`. Cards and panels `bg-surface border border-base rounded-base`. Add `shadow-base` only to floating or raised elements.
- Text has four levels: `text-foreground` for titles and values, `text-foreground-soft` for body text, `text-foreground-softer` for captions, `text-foreground-softest` for hints and disabled text.
- Use one spacing scale in a view. A common set is `gap-2` in a control row, `gap-4` in a form, `gap-6` between page sections, `p-6` in a card.
- Page titles: `text-xl font-semibold text-foreground`. Section titles: `text-base font-semibold`. Captions: `text-sm text-foreground-softer`.
- Limit the content width (`max-w-6xl mx-auto` for lists, `max-w-2xl` for forms). A full-width form is hard to read.
- Match the component `size` to the density. Dense tables and toolbars use `sm`. Forms use the default `md`.
- Each screen has one `solid` primary button.

## App shell: sidebar, mobile sheet, toaster

The sidebar is visible from the `md` breakpoint. Below it, the same navigation opens in a sheet. The toaster sits once in the layout.

```heex
<%!-- lib/my_app_web/components/layouts.ex: def app(assigns) --%>
<div class="min-h-screen bg-base text-foreground">
  <aside class="hidden md:fixed md:inset-y-0 md:flex md:w-64 md:flex-col border-r border-base bg-surface p-4">
    <.link navigate={~p"/"} class="px-2 pb-4 text-base font-semibold">Acme</.link>
    <.sidebar_nav current={@current} />
  </aside>

  <header class="flex items-center gap-3 border-b border-base px-4 py-3 md:hidden">
    <.button
      size="icon"
      variant="ghost"
      aria-label="Open navigation"
      phx-click={Fluxon.open_dialog("mobile-nav")}
    >
      <.icon name="hero-bars-3" class="icon" />
    </.button>
    <span class="font-semibold">Acme</span>
  </header>

  <.sheet id="mobile-nav" placement="left" class="w-72">
    <.sidebar_nav current={@current} />
  </.sheet>

  <main class="md:pl-64">
    <div class="mx-auto max-w-6xl px-4 py-8 sm:px-6 lg:px-8">
      {render_slot(@inner_block)}
    </div>
  </main>

  <.toaster flash={@flash} />
</div>
```

```elixir
attr :current, :atom, required: true

def sidebar_nav(assigns) do
  ~H"""
  <.navlist heading="Workspace">
    <.navlink navigate={~p"/dashboard"} active={@current == :dashboard}>
      <.icon name="hero-home" class="icon" /> Dashboard
    </.navlink>
    <.navlink navigate={~p"/projects"} active={@current == :projects}>
      <.icon name="hero-folder" class="icon" /> Projects
      <.badge class="ml-auto rounded-full">12</.badge>
    </.navlink>
  </.navlist>

  <.navlist heading="Account">
    <.navlink navigate={~p"/settings"} active={@current == :settings}>
      <.icon name="hero-cog-6-tooth" class="icon" /> Settings
    </.navlink>
  </.navlist>
  """
end
```

Notes:

- Stacked `<.navlist>` blocks get their spacing automatically. Do not add margins between them.
- The toaster must be inside the LiveView layout, not in `root.html.heex`.
- For a collapsed icon-only sidebar, wrap each `<.navlink>` in `<.tooltip value="..." placement="right">`. See `components/navlist.md`.
- A user menu in the sidebar footer is a `<.dropdown>` with `<.dropdown_link>` and `<.dropdown_button>` items. See `components/dropdown.md`.

## List page: header, filters, table, row actions, empty state

```heex
<div class="flex flex-col gap-6">
  <div class="flex items-center justify-between gap-4">
    <div>
      <h1 class="text-xl font-semibold text-foreground">Projects</h1>
      <p class="text-sm text-foreground-softer">All projects of your workspace.</p>
    </div>
    <.button variant="solid" color="primary" navigate={~p"/projects/new"}>
      <.icon name="hero-plus" class="icon" /> New project
    </.button>
  </div>

  <.form for={@filter_form} phx-change="filter" class="flex flex-wrap items-end gap-3">
    <.input field={@filter_form[:q]} type="search" placeholder="Search projects..." clearable class="w-64">
      <:inner_prefix>
        <.icon name="hero-magnifying-glass" class="icon" />
      </:inner_prefix>
    </.input>
    <div class="w-44">
      <.select field={@filter_form[:status]} placeholder="Status" clearable options={@status_options} />
    </div>
  </.form>

  <div :if={@projects == []} class="flex flex-col items-center gap-3 rounded-base border border-dashed border-base py-16 text-center">
    <.icon name="hero-folder-open" class="size-8 text-foreground-softest" />
    <p class="font-medium text-foreground">No projects</p>
    <p class="text-sm text-foreground-softer">Create the first project to start.</p>
    <.button navigate={~p"/projects/new"}>New project</.button>
  </div>

  <div :if={@projects != []} class="overflow-x-auto rounded-base border border-base bg-surface">
    <.table>
      <.table_head>
        <:col>Project</:col>
        <:col>Status</:col>
        <:col class="text-right">Budget</:col>
        <:col class="w-12"></:col>
      </.table_head>
      <.table_body>
        <.table_row :for={project <- @projects} id={"project-#{project.id}"} class="hover:highlight">
          <:cell class="font-medium">{project.name}</:cell>
          <:cell>
            <.badge color={status_color(project.status)}>{project.status}</.badge>
          </:cell>
          <:cell class="text-right font-mono">{project.budget}</:cell>
          <:cell class="text-right">
            <.dropdown placement="bottom-end">
              <:toggle class="size-8 justify-center rounded-base hover:highlight">
                <.icon name="hero-ellipsis-horizontal" class="icon" />
                <span class="sr-only">Actions for {project.name}</span>
              </:toggle>
              <.dropdown_link navigate={~p"/projects/#{project}/edit"}>
                <.icon name="hero-pencil" class="icon" /> Edit
              </.dropdown_link>
              <.dropdown_separator />
              <.dropdown_button
                class="text-danger data-highlighted:bg-danger-soft/50"
                phx-click={
                  JS.push("select_project", value: %{id: project.id})
                  |> Fluxon.open_dialog("confirm-delete")
                }
              >
                <.icon name="hero-trash" class="icon" /> Delete
              </.dropdown_button>
            </.dropdown>
          </:cell>
        </.table_row>
      </.table_body>
    </.table>
  </div>
</div>
```

Notes:

- The Fluxon table is not the CoreComponents table. Columns are `<:col>` slots of `<.table_head>`. Cells are `<:cell>` slots of `<.table_row>`.
- Right-align numbers and use `font-mono`.
- One hidden menu for row actions keeps the row calm. Use visible buttons only when a row has one frequent action.
- Sorting and pagination are your code (URL params with `patch`). The table component only renders.
- For a large list, use a LiveView stream. Check `components/table.md` for the stream form before you write it.

## Form page

```heex
<div class="mx-auto max-w-2xl">
  <h1 class="text-xl font-semibold text-foreground">New project</h1>
  <p class="mt-1 text-sm text-foreground-softer">Fields with "Required" are mandatory.</p>

  <.form for={@form} phx-change="validate" phx-submit="save" class="mt-8 flex flex-col gap-5">
    <.input field={@form[:name]} label="Name" sublabel="Required" placeholder="Website redesign" />

    <.textarea field={@form[:description]} label="Description" rows={4} />

    <div class="grid gap-5 sm:grid-cols-2">
      <.select field={@form[:owner_id]} label="Owner" options={@owner_options} searchable />
      <.date_picker field={@form[:due_on]} label="Due date" />
    </div>

    <.number_input field={@form[:budget]} label="Budget" min={0} step={100} />

    <.radio_group field={@form[:visibility]} label="Visibility">
      <:radio value="private" label="Private" />
      <:radio value="team" label="Team" />
    </.radio_group>

    <.checkbox field={@form[:notify]} label="Notify the team" />

    <.separator />

    <div class="flex justify-end gap-3">
      <.button navigate={~p"/projects"}>Cancel</.button>
      <.button type="submit" variant="solid" color="primary" phx-disable-with="Saving...">
        Create project
      </.button>
    </div>
  </.form>
</div>
```

Notes:

- `field` gives the id, name, value and errors. Do not add your own `<label>` or error markup.
- `label`, `sublabel`, `description` and `help_text` build the text around a field. Use `sublabel` for "Required" or "Optional".
- Put the primary button last and on the right. The cancel button uses the default `outline` variant.
- Group related fields under a section title (`text-base font-semibold`) with a `<.separator />` between groups.
- For a card-style choice, `<.radio_group variant="card">` and `<.checkbox variant="card">` exist. See their reference files.

## Form in a modal

```heex
<.button variant="solid" color="primary" phx-click={Fluxon.open_dialog("invite-member")}>
  Invite member
</.button>

<.modal id="invite-member" class="w-full max-w-md">
  <h3 class="text-lg font-semibold text-foreground">Invite member</h3>
  <p class="mt-1 text-sm text-foreground-softer">The person gets an email with a link.</p>

  <.form for={@invite_form} phx-change="validate_invite" phx-submit="invite" class="mt-5 flex flex-col gap-4">
    <.input field={@invite_form[:email]} type="email" label="Email" />
    <.select field={@invite_form[:role]} label="Role" options={[{"Member", "member"}, {"Admin", "admin"}]} />

    <div class="mt-2 flex justify-end gap-3">
      <.button type="button" phx-click={Fluxon.close_dialog("invite-member")}>Cancel</.button>
      <.button type="submit" variant="solid" color="primary">Send invite</.button>
    </div>
  </.form>
</.modal>
```

```elixir
def handle_event("invite", %{"invite" => params}, socket) do
  case Accounts.invite_member(socket.assigns.current_scope, params) do
    {:ok, _invite} ->
      {:noreply,
       socket
       |> Fluxon.close_dialog("invite-member")
       |> Fluxon.send_toast("Invite sent", color: :success)}

    {:error, changeset} ->
      {:noreply, assign(socket, invite_form: to_form(changeset, as: :invite))}
  end
end
```

Notes:

- Set the modal width with `class`. The modal has no size attribute.
- Close the modal from the server only after success, so the errors stay visible.
- For a long form, pin the header and the footer: `class="p-0"` on the modal and a scrolling middle region. See "Scrollable layout" in `components/modal.md`.

## Confirmation of a destructive action

```heex
<.modal id="confirm-delete" class="w-full max-w-md">
  <h3 class="text-base font-semibold text-foreground">Delete project?</h3>
  <p class="mt-1 text-sm text-foreground-softer">
    This deletes the project and its tasks. You cannot undo it.
  </p>

  <div class="mt-6 flex justify-end gap-3">
    <.button phx-click={Fluxon.close_dialog("confirm-delete")}>Cancel</.button>
    <.button
      variant="solid"
      color="danger"
      phx-click={Fluxon.close_dialog("confirm-delete") |> JS.push("delete_project")}
    >
      Delete
    </.button>
  </div>
</.modal>
```

Notes:

- Use one modal for the page, not one for each row. A row action stores the selected id on the server, then opens the modal.
- For a low-risk action, `data-confirm="..."` on the button is enough.
- For an action that the user can undo, skip the dialog. Do the action and send a toast with an "Undo" action. See `components/toast.md`.

## Detail panel in a sheet

```heex
<.table_row
  :for={lead <- @leads}
  id={"lead-#{lead.id}"}
  class="cursor-pointer hover:highlight"
  phx-click={Fluxon.open_dialog("lead-details") |> JS.push("load_lead", value: %{id: lead.id})}
>
  <:cell class="font-medium">{lead.name}</:cell>
  <:cell>{lead.stage}</:cell>
</.table_row>

<.sheet id="lead-details" placement="right" class="w-full max-w-md" on_close={JS.push("reset_lead")}>
  <div :if={!@lead} class="flex justify-center py-16">
    <.loading />
  </div>

  <div :if={@lead} class="flex flex-col gap-5">
    <div>
      <h3 class="text-lg font-semibold text-foreground">{@lead.name}</h3>
      <p class="text-sm text-foreground-softer">{@lead.company}</p>
    </div>
    <.separator />
    <dl class="grid grid-cols-3 gap-y-3 text-sm">
      <dt class="text-foreground-softer">Stage</dt>
      <dd class="col-span-2"><.badge color="info">{@lead.stage}</.badge></dd>
      <dt class="text-foreground-softer">Owner</dt>
      <dd class="col-span-2 text-foreground">{@lead.owner}</dd>
    </dl>
  </div>
</.sheet>
```

Notes:

- The sheet opens at once on the client. The data comes after it. Show a loading state in the sheet until then.
- Use a sheet when the user must keep the list in view. Use a separate page when the detail has its own URL and many sections.

## Settings page with tabs

```heex
<h1 class="text-xl font-semibold text-foreground">Settings</h1>

<.tabs id="settings-tabs" class="mt-6">
  <.tabs_list active_tab="profile">
    <:tab name="profile">Profile</:tab>
    <:tab name="notifications">Notifications</:tab>
  </.tabs_list>

  <.tabs_panel name="profile" active class="pt-6">
    <.form for={@profile_form} phx-submit="save_profile" class="flex max-w-xl flex-col gap-5">
      <.input field={@profile_form[:name]} label="Name" />
      <.input field={@profile_form[:email]} type="email" label="Email" />
      <div><.button type="submit" variant="solid" color="primary">Save</.button></div>
    </.form>
  </.tabs_panel>

  <.tabs_panel name="notifications" class="pt-6">
    <.form for={@prefs_form} phx-change="save_prefs" class="flex max-w-xl flex-col">
      <div class="border-b border-subtle py-4">
        <.switch field={@prefs_form[:email_digest]} label="Weekly digest" description="A summary each Monday." />
      </div>
      <div class="py-4">
        <.switch field={@prefs_form[:mentions]} label="Mentions" description="When a person mentions you." />
      </div>
    </.form>
  </.tabs_panel>
</.tabs>
```

Notes:

- Each `:tab` name must equal one `tabs_panel` name. `active_tab` and the `active` panel must agree.
- A switch means "takes effect now". Save it on change. A checkbox means "part of a form that the user submits".
- When each tab needs its own URL, drive the active tab from the route. See the LiveView section of `components/tabs.md`.
- `variant="segmented"` on `<.tabs_list>` makes a compact view switcher.

## Feedback states: toast, alert, loading

| Situation | Use |
| --- | --- |
| Result of an action, then navigation | `Fluxon.put_toast(socket, "Saved", color: :success)` before `push_navigate` |
| Result of an action, same LiveView | `Fluxon.send_toast(socket, "Saved", color: :success)` |
| Long work with a later result | `Fluxon.send_toast_loading/3`, then `Fluxon.resolve_toast/4` with the returned id |
| A condition of the page that stays (trial ends, sync failed) | `<.alert color="warning" title="...">` in the page |
| A field error | The `field` attribute. No extra markup. |
| A form-level error | `<.error :if={@form_error}>{@form_error}</.error>` above the fields |
| A pending button | `<.button disabled><.loading class="icon" /> Saving...</.button>` or `phx-disable-with` |
| A pending region | `<.loading />` centered in the region, or a skeleton with `animate-pulse` |

```elixir
def handle_event("export", _params, socket) do
  {socket, toast_id} = Fluxon.send_toast_loading(socket, "Preparing the export...")
  {:noreply, start_async(socket, :export, fn -> {toast_id, Reports.export()} end)}
end

def handle_async(:export, {:ok, {toast_id, _file}}, socket) do
  {:noreply, Fluxon.resolve_toast(socket, toast_id, "Export ready", color: :success)}
end
```

Read `references/fluxon-module.md` for the exact options of each toast function before you use one. The v3 release calls the toast component a preview, so its API can change.

## Auth screen

```heex
<div class="flex min-h-screen items-center justify-center bg-base px-4">
  <div class="w-full max-w-sm">
    <h1 class="text-center text-xl font-semibold text-foreground">Sign in</h1>
    <p class="mt-1 text-center text-sm text-foreground-softer">Welcome back.</p>

    <.form for={@form} action={~p"/users/log-in"} class="mt-8 flex flex-col gap-4">
      <.input field={@form[:email]} type="email" label="Email" autocomplete="username" />
      <.input field={@form[:password]} type="password" label="Password" autocomplete="current-password" />
      <.checkbox field={@form[:remember_me]} label="Keep me signed in" />
      <.button type="submit" variant="solid" color="primary" class="w-full">Sign in</.button>
    </.form>

    <p class="mt-6 text-center text-sm text-foreground-softer">
      No account? <.link navigate={~p"/users/register"} class="font-medium text-foreground">Sign up</.link>
    </p>
  </div>
</div>
```

The official auth templates (5 variants) are in the template catalog. See `references/templates.md`.

## Architecture notes

These points keep a Fluxon interface maintainable in a Phoenix project.

- **Function components for sections.** A page that grows past one screen of HEEx becomes a set of function components in `lib/my_app_web/components/`. Give each one `attr` and `slot` declarations. Wrap a repeated Fluxon combination (page header, empty state, stat card) in your own component, so the design stays the same in each page.
- **The database is the source of truth.** A LiveView holds the form, the filters and the selected id. It does not hold a second copy of the domain state. Load in `mount` or `handle_params`, change through the context module, then assign the result.
- **Filters and tabs in the URL.** Use `patch` and `handle_params` for a state that the user wants to share or reload.
- **No slow work in a handler.** Start it with `start_async` or a background job. Show the pending state with a loading toast or `<.loading>`.
- **Client-side open and close.** `Fluxon.open_dialog/1` in `phx-click` opens the overlay without a server round trip. Push the event for the data in the same `JS` chain.
- **Tests.** Fluxon components render plain HTML with stable ids. Give the interactive elements an `id` and assert with `has_element?/2`.

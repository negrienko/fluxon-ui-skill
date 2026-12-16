---
name: fluxon-ui
description: Install Fluxon UI and build Phoenix LiveView interfaces with it. Fluxon UI is the paid component library for Phoenix (Hex package `:fluxon`, sites fluxonui.com and docs.fluxonui.com). Use this skill for any UI work in an Elixir or Phoenix project that has `:fluxon` in mix.exs or where the user wants Fluxon. Typical triggers are a page, form, table, modal, sheet, dropdown, sidebar, dashboard, settings screen, auth screen or toast. A theme, dark mode, or the replacement of CoreComponents or DaisyUI are triggers too. Use it also when the user writes Fluxon component tags such as `<.button>`, `<.modal>`, `<.select>`, `<.navlist>`, `<.date_picker>` or `Fluxon.open_dialog`, even if they do not say the name Fluxon. Use it before you write HEEx in a Fluxon project. The Fluxon API is not on hexdocs.pm and it changes between versions, so do not write it from memory.
---

# Fluxon UI

Fluxon UI is a component library for Phoenix LiveView. It has 28 modules with about 50 function components. It adds a semantic theme system on Tailwind CSS v4 and a thin vanilla JS layer of LiveView hooks. It is a paid product. The package comes from a private Hex repository, so the documentation is not on hexdocs.pm.

This skill holds a full snapshot of the official documentation (Fluxon v3.5.x) in `references/`. The first line of each reference file gives the exact version. Read the reference of a component before you use it. The attribute and slot names are specific, and a wrong name fails silently or breaks the compile.

## Workflow

1. **Find the state of the project.** Look for `:fluxon` in `mix.exs` and for the version in `mix.lock`. Look for `use Fluxon` in `lib/*_web.ex`.
2. **If Fluxon is not installed, install it.** Follow "Get Fluxon" below.
3. **If the installed version is not 3.5.x, prefer the installed code.** Read `deps/fluxon/lib/fluxon/components/*.ex`. The `attr` and `slot` declarations there are the authority. `references/changelog.md` shows what changed between versions.
4. **Design the screen before you write markup.** Pick the page pattern in `references/patterns.md`, then pick the components in the table below.
5. **Read the reference file of each component you use.** One file for each module, with the API and the official examples.
6. **Write the HEEx.** Follow the design rules below.
7. **Verify.** Run `mix compile --warnings-as-errors`. An unknown attribute or slot shows as a compile warning. If you can run the app, look at the page in light and dark mode.

## Get Fluxon

Fluxon needs a license. The license gives two secrets: `FLUXON_KEY_FINGERPRINT` and `FLUXON_LICENSE_KEY`. Ask the user for them if the Hex repository is not configured (`mix hex.repo list` shows `fluxon` when it is). Do not write the license key into a file that goes into git. Read it from the environment.

Requirements: Phoenix 1.7 or later, LiveView 1.0 or later, Tailwind CSS v4 or later.

```sh
mix hex.repo add fluxon https://repo.fluxonui.com \
  --fetch-public-key $FLUXON_KEY_FINGERPRINT \
  --auth-key $FLUXON_LICENSE_KEY
```

```elixir
# mix.exs. The official page shows "~> 3.0.0". This snapshot is 3.5.x.
{:fluxon, "~> 3.5", repo: :fluxon}
```

```elixir
# lib/my_app_web.ex
defp html_helpers do
  quote do
    import Phoenix.HTML
    use Fluxon
    # ...
  end
end
```

```css
/* assets/css/app.css */
@import "tailwindcss";
@source "../css";
@source "../js";
@source "../../lib/my_app_web";
@source "../../deps/fluxon/**/*.*ex";
@import "../../deps/fluxon/priv/static/theme";
```

```javascript
// assets/js/app.js
import { Hooks as FluxonHooks, DOM as FluxonDOM } from 'fluxon';

const liveSocket = new LiveSocket("/live", Socket, {
  params: { _csrf_token: csrfToken },
  hooks: { ...FluxonHooks },
  dom: {
    onBeforeElUpdated(from, to) {
      FluxonDOM.onBeforeElUpdated(from, to);
    },
  },
});
```

Keep the hooks and the `dom` callback that the project already has. Merge, do not replace.

Then resolve the points below. Each one causes a real failure if you skip it.

- **CoreComponents conflicts.** `button`, `error`, `input` and `table` exist in both. In a new project, remove those four functions from `core_components.ex`. In a project that uses CoreComponents, write `use Fluxon, except: [:button, :error, :input, :table]` or `use Fluxon, only: [...]`, and call a conflicting component by its full name: `<Fluxon.Components.Input.input ... />`.
- **`<.icon>` is not a Fluxon component.** The examples use the `icon/1` of Phoenix CoreComponents with Heroicons (`hero-*`). Keep that function.
- **Toasts.** Put `<.toaster flash={@flash} />` once in the app layout (`Layouts.app/1`), not in `root.html.heex`. Remove `<.flash_group>`.
- **`@tailwindcss/forms`.** If the project has this plugin, remove it. It gives the inputs a second outline.
- **Phoenix 1.8 generator defaults.** A new 1.8 app has the daisyUI plugins in `app.css`, colocated hooks in `app.js`, and a `theme_toggle/1` in `layouts.ex`. Fluxon works beside daisyUI, but one design system is better: remove the daisyUI plugins and rewrite the markup that uses daisyUI classes. Merge the colocated hooks with the Fluxon hooks: `hooks: {...colocatedHooks, ...FluxonHooks}`.
- **Generators.** `phx.gen.live`, `phx.gen.html` and `phx.gen.auth` write the CoreComponents form of tables and inputs. Change their output to the Fluxon API.
- **Error translation.** Add `config :fluxon, :translate_function, &MyAppWeb.CoreComponents.translate_error/1`.
- **Body background.** A new Phoenix app sets `bg-white` on `<body>`. Replace it with `bg-base text-foreground antialiased`, or dark mode shows a white page.
- **Docker and CI.** The build needs the Hex repository too. See the Fly.io section of `references/setup.md`.

Full details: `references/setup.md`.

## Design rules

These rules make a screen look like Fluxon and stay correct in each theme.

**Use semantic tokens, not literal colors.** Fluxon components take their colors from CSS variables. A literal color such as `bg-white` or `text-zinc-700` breaks in dark mode and in custom themes. Use the token utilities for your own markup too:

| Purpose | Utilities |
| --- | --- |
| Text, from strong to weak | `text-foreground`, `text-foreground-soft`, `text-foreground-softer`, `text-foreground-softest` |
| Page, card, recessed area | `bg-base`, `bg-surface`, `bg-sunken` |
| Borders | `border-base`, `border-subtle`, `border-input` |
| Brand | `bg-primary`, `text-primary`, `bg-primary-soft`, `text-foreground-primary` (text on primary) |
| Status | `bg-danger`, `text-danger`, `bg-danger-soft`, `border-danger`. The same set exists for `success`, `warning`, `info` |
| Shape | `rounded-base`, `rounded-badge`, `shadow-base` |
| Hover and selection | `hover:highlight`, `highlight-strong` |

The full token list and the theme rules are in `references/theming.md`.

**Use the attributes before you use classes.** Most components have `variant`, `color` and `size`. Colors are `primary`, `info`, `success`, `warning`, `danger`. Sizes go from `xs` to `xl`. Use `class` for layout (width, margin) and for a deliberate exception. The `class` value composes with the defaults, and your class wins a conflict.

**One primary action for each view.** Use `variant="solid" color="primary"` once. Other actions use the default `outline`, or `ghost` in toolbars. Destructive actions use `color="danger"`.

**Icons inside components need `class="icon"`.** This class gives the correct size and spacing in `<.button>`, `<.navlink>`, `<.dropdown_button>` and input affix slots. An icon-only button needs `size="icon"` and an `aria-label`.

**Let form components make the field.** Pass `field={@form[:name]}` and `label`. The component then makes the id, the name, the value, the label and the translated errors. Use `<.label>` and `<.error>` only for a field that you build by hand.

**Give each overlay a stable `id`.** Modals and sheets open and close by id: `Fluxon.open_dialog("id")` in `phx-click`, or `Fluxon.open_dialog(socket, "id")` in a handler. Chain with `JS`: `Fluxon.close_dialog("id") |> JS.push("delete")`.

**Pick the correct overlay.** Modal: a focused task or a confirmation. Sheet: an edge panel for filters, details or mobile navigation. Popover: rich content at a trigger. Dropdown: a menu of actions. Tooltip: a short label.

**Keep the LiveView thin.** Build page sections as function components. Keep the state in the database and in assigns, not in the DOM. Do not block a handler with slow work: start the work, show `<.loading>` or `Fluxon.send_toast_loading`, and update the result later.

## Component picker

| Need | Component | Reference |
| --- | --- | --- |
| Action or link button, segmented buttons | `<.button>`, `<.button_group>` | `components/button.md` |
| Status label, counter | `<.badge>` | `components/badge.md` |
| Inline message in the page | `<.alert>` | `components/alert.md` |
| Notification after an action | `<.toaster>`, `Fluxon.put_toast/3`, `Fluxon.send_toast/3` | `components/toast.md` |
| Spinner | `<.loading>` | `components/loading.md` |
| Data table | `<.table>`, `<.table_head>`, `<.table_body>`, `<.table_row>` | `components/table.md` |
| Sidebar or section navigation | `<.navlist>`, `<.navlink>`, `<.navheading>` | `components/navlist.md` |
| Tabs | `<.tabs>`, `<.tabs_list>`, `<.tabs_panel>` | `components/tabs.md` |
| Collapsible sections | `<.accordion>`, `<.accordion_item>` | `components/accordion.md` |
| Divider | `<.separator>` | `components/separator.md` |
| Styled scroll container | `<.scroll_area>` | `components/scroll-area.md` |
| Dialog | `<.modal>` | `components/modal.md` |
| Edge panel, drawer | `<.sheet>` | `components/sheet.md` |
| Action menu | `<.dropdown>` and its items | `components/dropdown.md` |
| Floating rich content | `<.popover>` | `components/popover.md` |
| Hover label | `<.tooltip>` | `components/tooltip.md` |
| Text field, joined fields | `<.input>`, `<.input_group>` | `components/input.md` |
| Multi-line text | `<.textarea>` | `components/textarea.md` |
| Number with steppers | `<.number_input>` | `components/number-input.md` |
| One or many from a list | `<.select>` | `components/select.md` |
| One from a long or remote list, with search | `<.autocomplete>` | `components/autocomplete.md` |
| Many values as tags | `<.tags_input>` | `components/tags-input.md` |
| Boolean in a form, or many from a short list | `<.checkbox>`, `<.checkbox_group>` | `components/checkbox.md` |
| One from a short list | `<.radio_group>` | `components/radio.md` |
| Setting with immediate effect | `<.switch>` | `components/switch.md` |
| Date, date and time, date range in a dropdown | `<.date_picker>`, `<.date_time_picker>`, `<.date_range_picker>` | `components/date-picker.md` |
| Calendar that is always visible | `<.calendar>`, `<.calendar_range>` | `components/calendar.md` |
| Hand-built label or error | `<.label>`, `<.error>` | `components/form.md` |

All paths are below `references/`. `references/components/INDEX.md` has the same list with one line for each module.

## Reference files

| File | Read it when |
| --- | --- |
| `references/patterns.md` | You design a page: app shell, list page, form, confirmation, detail panel, settings, feedback states. |
| `references/components/<name>.md` | You use a component. Each file has a contents list, the API with all attributes and slots, and the official examples. The large files are `date-picker.md` and `dropdown.md`. Search them with grep for the attribute you need. |
| `references/fluxon-module.md` | You open, close or clear a component from the server or from JS, or you send a toast. |
| `references/setup.md` | You install, deploy, translate errors, or have a setup problem. |
| `references/theming.md` | You change colors, add a theme, or control light and dark mode. |
| `references/templates.md` | The user wants an official template (layouts, dashboards, forms, auth). |
| `references/changelog.md`, `references/whats-new.md` | The project has a different version, or you upgrade. |
| `references/about.md` | The user asks about the product, the plans or support. |

## Templates

Fluxon sells ready templates: 5 layouts, 8 dashboards, 6 forms and 5 auth screens. Their source needs a license. The site shows a placeholder to visitors without a license. Thus this skill does not contain the source. When the user wants one of them, name the template from `references/templates.md`. Ask the user to copy its code from the template page while signed in. Then adapt that code. For all other screens, compose the page from the patterns in `references/patterns.md`.

## Common mistakes

- An attribute name from another library, such as `kind`, `type="primary"` or `color="red"`. Read the reference file.
- `<.modal>` or `<.sheet>` without an `id`, or `show={...}` in place of `open` and `Fluxon.open_dialog`.
- `<.input>` with a hand-written `<label>` and error list when `field` and `label` do the same work.
- Tabs where `active_tab` on `<.tabs_list>` and `active` on `<.tabs_panel>` do not match.
- `<.table>` in the CoreComponents form (`rows={...}` and `<:col :let>`). Fluxon uses `<.table_head>` with `<:col>` and `<.table_row>` with `<:cell>`.
- `Fluxon.send_toast/3` before a `push_navigate/2`. The toast is lost. Use `Fluxon.put_toast/3`.
- Literal gray or white classes in the page markup. Use the tokens.

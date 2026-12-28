# Fluxon changelog

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

**Contents**

- Changelog
- Upgrading to v2.0

## Changelog

Source: https://docs.fluxonui.com/changelog.html

#### v3.6.0 (2026-12-24)

##### Added

- **Modal**, **Sheet**, **Popover**, **Tooltip**, **Dropdown**, **Select**, **Autocomplete**, **Tags input**, **Date picker**: You can now change how they open and close with classes. `duration-75` makes one faster, `duration-0` turns the animation off, and `data-closed:` classes change the effect, like `data-closed:translate-y-8` to slide a modal up. Everything looks the same as before until you add one. If you already had a `duration-*` or `ease-*` class on one of these, it did nothing before and now sets its animation. The new Animation guide has examples to copy.
- **Badge**: `truncate` now works. A label that doesn't fit ends in "…", with a width limit like `max-w-32 truncate` or with `truncate` alone in a flex row. Before, both ends of the text were cut off. Next to an icon, put it on the label: `<span class="truncate">`.

##### Changed

- **Modal**: `placement` can now change after the page loads.

##### Fixed

- **Select**, **Tags input**: Resetting a form now puts these fields back too. Before, the form went back to its old value but the field kept showing the one you had just picked.
- **Date picker**: Resetting a form with a date and time field no longer counts as a change, so a form that saves on change doesn't save again.
- **Number input**: Fixed the field ignoring a number sent by the server if you had typed that same number before resetting the form.
- **Slider**: Resetting a form now moves the slider back. Before, it kept the new value.
- **Autocomplete**: After a form reset, the list now marks the option the field went back to and shows every option again.
- **Date picker**, **Calendar**: With `multiple`, a form reset now goes back to the original dates. Before, the form could send the same date twice or lose some of them.
- **Dropdown**: Fixed menus with a long line, like an e-mail in the header, opening wider than a phone's screen. They now stay 8px inside its edges, like popovers and tooltips. A `max-w-*` class still wins.
- **Radio**, **Checkbox**: Fixed the description drifting away from its label in a card stretched to match a taller one beside it.
- **Scroll area**: Fixed choppy scrolling when there's a lot inside, like a list with hundreds of rows. If something inside the scroll area reads one of its `--scroll-area-overflow-*` variables, let it through with `content_class`, like `content_class="[--scroll-area-overflow-y-start:inherit]"`.
- **Modal**, **Sheet**, **Alert**, **Toast**, **Accordion**, **Date picker**, **Input**, **Select**, **Autocomplete**, **Tags input**: Close buttons, clear buttons and other controls that aren't links now show the arrow cursor, like every other button. Links still show the hand. If you'd rather have the hand on every button, the Button docs have a short CSS rule for it, and it now works on dropdown buttons too.
- **Modal**, **Sheet**: Screen readers announced every one as just "dialog". You can now give them a name with `aria-labelledby`, pointing at the heading inside, or with `aria-label`.

#### v3.5.1 (2026-12-09)

##### Fixed

- **Number input**: The arrow keys and the plus and minus buttons now count from the number you just typed. Clicking into a field and leaving it no longer multiplies decimals in locales like `pt-BR` or `de-DE`, and `Decimal` values show up instead of an empty field. The field now follows `disabled`, `readonly` and errors set after the page loads, only shows errors once it's been used, and respects `phx-debounce` and `form`. Pasting, form resets, digits typed with Japanese, Chinese or Persian keyboards, and clicking into the field in Safari work properly too.
- **Dropdown**, **Select**, **Autocomplete**, **Tags input**: Fixed checkbox and radio items in menus, and custom toggles, options and tags, not updating when the page changed what they show.
- **Select**, **Tags input**: Fixed the highlight jumping back to the first match when the page updated during a search, so Enter could pick the wrong option.
- **Popover**: Fixed popovers that start open showing up in the wrong place, and Escape not putting focus back on the popover's button.
- **Button**: Fixed the faint highlight line on solid buttons poking out past the corners of buttons rounded more than the default, like `rounded-full`.

#### v3.5.0 (2026-11-28)

##### Fixed

- **Dropdown**: Submenus now follow the pointer right away as you move down a menu, instead of lagging behind. A select or date picker inside a submenu no longer gets its list cut off at the submenu's edge. On phones, menus are less padded and a submenu that opens below its row spans the whole row.
- **Select**: Enter now opens a closed select, like Space does. Typing a letter on a closed multiple select no longer replaces what you picked, and the highlight no longer lands on options hidden by an old search. A custom toggle also renders when nothing is selected now, with `nil` for the label and value, so you can show a placeholder there.
- **Dropdown**, **Select**, **Autocomplete**, **Tags input**: A menu wider than its trigger, near the edge of the window, no longer jumps to the side. It stays above or below and slides over just enough to stay on screen.
- **Modal**, **Sheet**: A field with `autofocus` gets focus as soon as the dialog opens, so the first letters you type aren't lost, and on iPhone the keyboard comes up.
- Fixed `ring-inset` in a component's `class` removing its ring color.

#### v3.4.0 (2026-11-12)

##### Added

- **Dropdown**: Menus can now hold checkboxes and radio buttons, for things like "Show completed", a sort order or a set of filters. Picking one keeps the menu open so you can change a few things in a row. They work inside a form or with `phx-click`. Each one shows a checkbox or radio circle by default. Turn it off with `indicator={false}` and draw whatever you like instead, using `in-data-checked:` to show it only while the item is on. [`Fluxon.clear_dropdown/1`](Fluxon.html#clear_dropdown/1) unchecks them all at once, for a Reset button.
  ```heex
  <.dropdown id="filters" label="Filters">
    <.dropdown_checkbox_group field={@form[:status]}>
      <:checkbox value="todo" label="To-do" />
      <:checkbox value="done" label="Done" />
    </.dropdown_checkbox_group>
  </.dropdown>
  ```

##### Fixed

- **Dropdown**: Fixed submenus in menus that open on hover closing as soon as you moved into them, and submenus near the edge of the screen getting squeezed into a thin strip. Open menus also keep their place when LiveView updates the page now, Tab reaches buttons and fields inside the menu, and headers line up with the items around them.
- **ScrollArea**: Pages with a scroll area in their layout send less data every time LiveView updates them.

#### v3.3.0 (2026-11-05)

##### Added

- **ScrollArea**: Added `content_class` for the content wrapper. Use `content_class="block"` when the content should wrap to the area's width, so one long URL can't make everything wider. Also, give a scroll area an `id` if its content changes, or it jumps back to the top on every update.

##### Fixed

- Fixed components breaking under a strict Content Security Policy. Fluxon no longer uses inline styles or event handlers, so it works without `'unsafe-inline'`.
- **Modal, Sheet**: Fixed toasts going inert while a dialog was open when the toaster sits where the docs say, in the app layout. The toast could be seen but its buttons couldn't be clicked or reached by keyboard and screen readers. Now the toaster stays usable above the dialog wherever it sits next to the page.
- **Modal, Sheet, Popover**: Fixed `on_open` and `on_close` also running when another one nested inside opened or closed. Closing the inner modal ran the outer modal's `on_close` while the outer one was still open, so whatever it did (like resetting a form) happened too early.
- **Dropdown**: Fixed submenu items with an icon not lining up with the rest of the menu. The label sat a little to the left of the other items.
- **Tooltip, Popover, DatePicker**: Fixed long tooltips, popovers and wide date pickers crawling across the screen right after they open, mostly on phones. Now they open in the right spot, with a bit of room from the edges.
- **DatePicker**: Fixed month and year pickers ignoring `display_format`. They always showed the short "Oct 2026" or "2026", so there was no way to show the full month name or your own wording, like "Outubro de 2026". Without a `display_format` they keep that short default.

##### Breaking Changes

- **Loading**: The `duration` attribute is gone, every variant now runs at the one default speed. If you pass `duration`, remove it.

#### v3.2.4 (2026-10-08)

##### Fixed

- **DatePicker**: Fixed the date and time picker having no way to edit seconds, even though the docs said it did. Add `show_seconds` to get a seconds field, and the selected time shows the seconds too.
- **Select, TagsInput, Autocomplete**: Fixed screen readers not announcing the option you move to with the arrow keys, and accessibility checkers flagging these fields. Select and TagsInput are now read out with their label too.
- **Select, TagsInput, Autocomplete**: Fixed a few problems with server search. After typing, Enter could pick the wrong option or remove one of your tags, "no results" could show on top of results that arrived a moment later, and the loading indicator could turn off too early. Now the first option that matches what you typed gets highlighted when the results come in, like with regular search.
- **TagsInput**: Fixed typeable fields showing no focus ring while you type, and the typed text sitting slightly off from other fields. The "no results" message in Select, TagsInput and Autocomplete also lines up with the options now.

#### v3.2.3 (2026-09-26)

##### Fixed

- **Calendar, DatePicker, Select, Autocomplete, TagsInput**: Fixed pages with these fields sending a lot more data than they needed to every time the page loaded or updated. A page with several date filters could send megabytes just for the calendars. Pages with many of these fields should load and update noticeably faster now.

#### v3.2.2 (2026-09-21)

##### Fixed

- **DatePicker**: Fixed a crash when picking a month or year from the dropdowns right as the calendar was closing.
- **DatePicker**: Fixed the calendar getting out of step with the page when it updated while the calendar was open. A date you had picked could be lost, the year list could go blank, and a reopened calendar could end up hidden or stuck.

#### v3.2.1 (2026-09-16)

##### Fixed

- **ScrollArea**: Fixed scrollbars showing up or staying hidden at the wrong times, most often right after LiveView updates the page.
- **Select, TagsInput**: Fixed custom labels and tags showing the wrong option after the list of options changed, like when a new option gets added while the field is open.

#### v3.2.0 (2026-09-10)

##### Added

- **Input**: Added the `clearable` attribute, the same one Select, Autocomplete, TagsInput and DatePicker already have.

##### Fixed

- **Textarea**: Fixed auto-growing field keeping the wrong height when its text changes by any means other than typing.
- **Button, Toast**: Fixed ghost and dashed buttons picking up the theme's main color instead of the neutral text color.

#### v3.1.2 (2026-08-27)

##### Fixed

- **Tabs**: Fixed the arrow keys moving the highlight without switching the tab. If your tabs get their content from the server the page below kept showing the old one. Arrow keys, Home and End now work just like a click.
- **Select**: Fixed the list vanishing abruptly instead of fading out when picking an option updates the page, as it does in any form that validates as you go. The fade now plays to the end, the same as when you close the list with Escape.
- **Toast, Modal, Sheet, Dropdown, Popover**: Fixed toasts being unusable while something else is open. Over a modal or sheet they came up greyed out under the dimming and took no clicks at all; over a dropdown or popover, closing a toast closed the panel underneath and lost the work in it. Toasts now sit above everything and are yours to dismiss on their own.
- **Design System**: Panels can no longer come up see-through. The colors behind the surface system leaned on a newer CSS color feature, and on a browser that doesn't have it the panel lost its background entirely — a date picker or sheet you could read the page straight through. Surfaces now start from a plain color every browser understands and only layer the fancier tinting on top where it's available, so the worst case is a panel that looks a little flatter in dark mode instead of one that isn't there. Nothing changes on browsers that already worked.

#### v3.1.1 (2026-08-08)

##### Fixed

- **Tooltip**: Fixed tooltips not being positioned when they sit in markup that updates. They landed on top of their trigger and took the clicks meant for it, and screen readers could no longer reach them.
- **Tooltip**: Fixed two tooltips being on screen at once when you moved the cursor along a row of them. The one you had just left hung around at full strength while the next one appeared, then vanished a moment later for no apparent reason. Moving between triggers now looks like a single tooltip following the cursor. The last one still fades out as before, and a tooltip you opened with the keyboard stays put while you move the mouse elsewhere.
- **Modal, Sheet, DatePicker, Select, Dropdown, Autocomplete, TagsInput, Popover**: Fixed Escape and clicking away closing more than one thing at a time. A date picker, select, or dropdown inside a modal used to take the modal with it, so a single Escape lost the whole form; the same click on a modal's backdrop closed both. Escape now closes just the innermost thing you have open, and a second press closes the modal.
- **Popover, Dropdown, Select, Autocomplete, TagsInput**: Fixed panels closing when you selected text inside them and let go of the mouse past the edge. Dragging the other way, from the page into an open panel, had the same problem. Now the panel stays put and you keep the selection.
- **Modal, Sheet**: Fixed focus not returning to the button that opened the modal after it closed. Focus was being dropped on the page body instead, so keyboard and screen reader users lost their place and had to tab from the top of the page again.
- **DatePicker**: Fixed the field grabbing focus back after you closed the calendar by clicking elsewhere on the page. Focus now stays where the click put it, matching Select and Dropdown.

#### v3.1.0 (2026-07-31)

##### Changed

- **Select, Autocomplete, TagsInput, Dropdown**: Panels with long lists now shrink to fit the space available and only open on the other side once that space gets too small, instead of flipping as soon as the whole list doesn't fit. Set the height per call site with a `max-h-*` class: `max-h-96` for a taller panel, `max-h-none` to use all the space available. Autocomplete's listbox, previously unbounded, now defaults to the same height as the others.

##### Fixed

- **Select, Autocomplete, TagsInput**: Fixed `required` breaking the form it was on. Submitting now moves focus to the field left empty.
- **Switch, Checkbox**: Fixed clicking a switch, or a checkbox card, jumping the page when it sits inside a scrollable pane.
- **Autocomplete, DatePicker**: Fixed the panel sitting flush against the field when it opened upwards, instead of keeping the same gap it uses when opening below.
- **Select, Autocomplete, TagsInput**: Fixed a bug where picking one option would submit a different option's value. Also fixed the highlight trailing behind your cursor on long option lists.
- **Select, Autocomplete, TagsInput**: Fixed search clearing itself while you type. Typing in the search box was reaching the surrounding form and triggering a server update, which wiped the filtered list. Filters now survive unrelated server updates too, and with server-side search the results no longer get filtered a second time on the client.
- **Forms**: Fixed an issue where some form components could echo a value sent by the server back as a change, triggering an extra validation pass in forms with live validation (`phx-change`) — and, when the value was reformatted on the way back, repeating without settling. These components now report a change only when the value changes on the client, not when it's set from the server.
- **Forms**: Fixed an issue where a field's validation error was sometimes not cleared after the value became valid in forms with live validation (`phx-change`).

##### Added

- **DatePicker**: New `clearable` attribute on `<.date_picker>`, `<.date_time_picker>`, and `<.date_range_picker>` that renders a clear button inside the field to reset the selected value.
  ```heex
  <.date_picker name="date" label="Date" clearable placeholder="Select date" />
  <.date_range_picker start_name="from" end_name="to" clearable />
  ```

#### v3.0.0 (2026-07-08)

##### Enhancements

- **ClassMerge**: Significantly improved `merge/1` performance for component-heavy pages. ([#143](https://github.com/fluxonui/fluxon/issues/143))
- **Calendar / DatePicker**: New `today` attribute on `<.calendar>`, `<.date_picker>`, `<.date_time_picker>`, and `<.date_range_picker>` to control which day is treated as "today" (the highlighted current day and the default visible month). Accepts [`Date`](https://hexdocs.pm/elixir/Date.html), [`DateTime`](https://hexdocs.pm/elixir/DateTime.html), [`NaiveDateTime`](https://hexdocs.pm/elixir/NaiveDateTime.html), or ISO 8601 strings. When omitted, the client highlights the browser's local date, so the current day is correct for the user's time zone with no configuration (single-locale and multi-zone apps alike). Set `today` to let the server control the value instead: for static calendars, a first-paint highlight, deterministic rendering (tests, screenshots), or anchoring to a non-clock date (for example a localized today derived from a timezone sent through connect params). Updating `today` after render re-syncs the highlight automatically.
- **Calendar / DatePicker**: New `show_outside_days` attribute on `<.calendar>`, `<.calendar_range>`, `<.date_picker>`, `<.date_time_picker>`, and `<.date_range_picker>` to control whether the day grid pads its leading and trailing cells with days from the previous and next month. Defaults to `true`, the existing fixed six-week grid with outside-month days dimmed and still selectable. Set `show_outside_days={false}` to render only the current month: leading and trailing cells are left blank and full outside-month weeks are dropped, so the grid collapses to four to six rows and its height changes as you navigate. Only applies to `day` granularity.
- **Design System**: New surface system with auto-nesting elevation that fixes dark-mode overlay flatness. Overlay panels (Modal, Sheet, Popover, Dropdown, Select, Autocomplete, TagsInput, DatePicker, Toast) now read their context and render one tier above whatever they open over, so a dropdown inside a modal stays legible with nothing to configure. Derived from the theme's `--background-base` and tunable through the `--surface-step` knob. Apply the `surface` utility to your own panels to join the ladder. The ring color is exposed as `--surface-ring` so colored panels (like semantic toasts) can override it. Also softens dark-mode borders and surface edges.

##### New

- **Toast**: New `<.toaster>` component for server-driven notifications. Place it once in your layout, pass `@flash`, and fire toasts from anywhere with [`Fluxon.put_toast/3`](Fluxon.html#put_toast/3) (rides Phoenix flash, survives `push_navigate/2` and controller redirects) or [`Fluxon.send_toast/3`](Fluxon.html#send_toast/3) (pushes into the current LiveView for HEEx content and callback actions). Toasts stack with a max, auto-dismiss with a paused-on-hover progress bar, support swipe-to-dismiss on touch, and survive WebSocket reconnects. Each toast can carry a single `:action` or several `:actions`. Three types are supported: `:event` (pushes a LiveView event), `:link` (uses `<.link>` semantics with `href` / `navigate` / `patch`), and `:dismiss` (close-only). Actions inherit the toast color but can be individually styled with `:variant` (any Button variant) and `:color`. Loading toasts ([`Fluxon.send_toast_loading/3`](Fluxon.html#send_toast_loading/3) + [`Fluxon.resolve_toast/4`](Fluxon.html#resolve_toast/4)) handle the "show pending → flip to success/error" flow without juggling ids. [`Fluxon.send_toast/2`](Fluxon.html#send_toast/2), [`Fluxon.send_toast_loading/2`](Fluxon.html#send_toast_loading/2), and [`Fluxon.dismiss_toast/1`](Fluxon.html#dismiss_toast/1) also return [`Phoenix.LiveView.JS`](https://hexdocs.pm/phoenix_live_view/1.1.29/Phoenix.LiveView.JS.html) commands so you can fire (or pre-show a spinner for) toasts straight from `phx-click` with no server round-trip.
  > **This component is available as a preview. Its API, behavior, and styling may change in future releases without prior deprecation.**
  ```elixir
  # From a LiveView. Survives push_navigate.
  Fluxon.put_toast(socket, "Changes saved!", color: :success)
  # From a controller. Must pair with redirect.
  conn
  |> Fluxon.put_toast("Welcome aboard!", color: :success)
  |> redirect(to: ~p"/dashboard")
  # Stays in the current LiveView, with a callback action
  Fluxon.send_toast(socket, "Item deleted",
    color: :info,
    action: %{label: "Undo", type: :event, event: "undo", value: %{id: id}})
  # Loading toast that flips to success on completion
  {socket, id} = Fluxon.send_toast_loading(socket, "Uploading...")
  # ...later...
  Fluxon.resolve_toast(socket, id, "Upload complete!", color: :success)
  ```
  ```heex
  <!-- Layout setup (once) -->
  <.toaster flash={@flash} />
  <!-- Client-side fire, no server round-trip -->
  <.button phx-click={Fluxon.send_toast("Copied!", color: :success)}>Copy</.button>
  ```
- **NumberInput**: New `<.number_input>` component for numeric entry. Mirrors `<.input>` for labels, descriptions, helper text, sizes, affix slots, and form-field binding, and adds flanking `-` / `+` stepper buttons with press-and-hold accelerating repeat, modifier-augmented keyboard stepping (`Shift` for `large_step`, `Alt` for `small_step`), `ArrowUp`/`ArrowDown`, `PageUp`/`PageDown`, `Home`/`End`, locale-aware display formatting via `Intl.NumberFormat`, optional `allow_wheel_scrub` (focused + `Alt` held), and `snap_on_step` to snap to step multiples. Internally renders a visible text field for formatted display plus a sibling hidden input that carries the canonical numeric value, so server-side code always receives a clean number regardless of locale.
  ```heex
  <!-- Simple quantity stepper -->
  <.number_input name="quantity" label="Quantity" value={1} min={0} max={99} />
  <!-- Currency with locale formatting -->
  <.number_input
    field={@form[:price]}
    label="Price"
    min={0}
    step={0.01}
    locale="en-US"
    format={%{style: "currency", currency: "USD", minimum_fraction_digits: 2}}
  />
  <!-- Wheel-scrubbable zoom level (focused + Alt) -->
  <.number_input
    name="zoom"
    value={1.0}
    min={0.25}
    max={4}
    step={0.25}
    small_step={0.05}
    large_step={0.5}
    allow_wheel_scrub
    format={%{maximum_fraction_digits: 2}}
  />
  ```
  A few things worth knowing:
    - `step="any"` disables snap-on-step but keyboard arrows still use the default step.
    - `controls="none"` hides the buttons while keeping keyboard stepping.
    - `format` accepts a map of `Intl.NumberFormat` options with `snake_case` keys.
    - Two DOM events: `fluxon:numberinput:change` fires continuously (every tick during a press-and-hold); `fluxon:numberinput:commit` fires when the value settles (blur, pointerup, single keyboard step, single wheel tick). Use `commit` to debounce server-side saves.
- **ScrollArea**: New `<.scroll_area>` component for custom-styled scrollbars that look the same in every browser. On mouse and trackpad, the custom scrollbar replaces the native one. Touch devices keep their native scroll, no JS in the way. Size the area with `class` on the root, and put padding on `viewport_class` so it scrolls with the content. Tweak the bar itself via `scrollbar_class` and `thumb_class`. The `type` attribute controls when the bar shows: `"hover"` (default), `"scroll"`, `"always"`, or `"auto"` (matches the native scrollbar).
  > This component is available as a preview. Its API, behavior, and styling may change in future releases without prior deprecation.
  ```heex
  <.scroll_area class="h-72 w-64 rounded-base border border-base" viewport_class="p-4">
    <p>Long content...</p>
  </.scroll_area>
  <.scroll_area type="always" thumb_class="bg-primary/60">
    <pre>...</pre>
  </.scroll_area>
  ```
- **TagsInput**: New `<.tags_input>` component for picking multiple values that render as dismissible tags. Two modes are available: toggle mode (the default), where the tags sit inside a combobox toggle, and typeable mode (`typeable={true}`), which gives you a regular `<input>` with tags rendered inline. Takes the same option shape as `<.select>` (strings, tuples, keyword lists, atoms, ranges, grouped and nested groups), plus the usual form-field attrs. Selection changes happen in the browser without a server roundtrip, and a hidden `<select multiple>` keeps form submission working.
  ```heex
  <!-- Toggle mode with listbox search -->
  <.tags_input
    field={f[:departments]}
    label="Departments"
    searchable
    clearable
    options={[{"Sales", "sales"}, {"Support", "support"}, {"Engineering", "engineering"}]}
  />
  <!-- Typeable mode with inline tags -->
  <.tags_input
    field={f[:assignees]}
    label="Assignees"
    typeable
    placeholder="Pick assignees..."
    options={@users}
  />
  <!-- Typeable + creatable (Enter commits a typed value not in the options list) -->
  <.tags_input
    field={f[:tags]}
    typeable
    creatable
    options={@tags}
  />
  ```
  A few things worth knowing:
    - `max` quietly blocks further selection. `min` stops removals below the threshold in the browser.
    - `on_search` does server-side search for big datasets, using the same contract as `<.select>`.
    - The `:tag` slot lets you swap in custom tag content (icons, avatars, colors).
    - `:option`, `:header`, `:footer` slots are all there, plus the four affix slots.
    - Keyboard navigation in typeable mode follows React Aria conventions: ArrowLeft from an empty input drops you into the tag grid, Arrow keys move between tags, Delete/Backspace removes the focused tag, and Escape sends focus back to the input.
- **Calendar**: New standalone inline calendar for date selection, no dropdown involved. Use `<.calendar>` for single or multiple date selection, and `<.calendar_range>` for date ranges.
  ```heex
  <!-- Single date selection -->
  <.calendar name="appointment" label="Appointment Date" />
  <!-- Multiple date selection -->
  <.calendar name="holidays[]" label="Company Holidays" multiple />
  <!-- Date range selection -->
  <.calendar_range start_name="check_in" end_name="check_out" label="Stay Period" />
  ```
  Pass `static` for a display-only calendar. No header, no JS hook, no hidden inputs. Selected dates still highlight. Useful for summary cards, confirmation screens, or any read-only view.
  ```heex
  <.calendar name="appointment" value={@appointment_date} static />
  ```
- **DatePicker**: Added a `months` attribute (1..4, default 1) for rendering multiple month grids side-by-side. Useful for date range pickers where seeing several months at once helps users span a stay, trip, or pay period without paging. A single set of prev/next arrows shifts every visible grid by exactly one month. Range selection, keyboard navigation, presets, time picker, and confirm-mode apply/cancel all work across grids. Only takes effect when `granularity` is `"day"` and `navigation` is `"default"` or `"extended"`; other combinations emit a warning and collapse to a single grid.
  ```heex
  <!-- Two-month range picker (hotel-reservation style) -->
  <.date_range_picker start_name="check_in" end_name="check_out" months={2} />
  <!-- Up to four months -->
  <.date_range_picker start_name="start" end_name="end" months={4} />
  ```
- **DatePicker**: Added a `presets` attribute that puts a sidebar of date shortcuts next to the calendar grid. Works for single dates (`{"Today", Date.utc_today()}`) and ranges (`{"This week", start, end}`). Presets follow the min/max limits and disabled dates, so anything out of range gets dimmed and turns off. Works with every close mode, confirm included.
  ```heex
  <.date_picker
    name="date"
    presets={[
      {"Today", Date.utc_today()},
      {"Tomorrow", Date.add(Date.utc_today(), 1)},
      {"A week from now", Date.add(Date.utc_today(), 7)}
    ]}
  />
  <.date_range_picker
    start_name="start"
    end_name="end"
    presets={[
      {"This week", ~D[2026-02-23], ~D[2026-02-28]},
      {"Next week", ~D[2026-03-02], ~D[2026-03-08]}
    ]}
  />
  ```
- **DatePicker**: Added a typeable mode via the `typeable` attribute. Switch it on and the toggle button is replaced with a text input where users can type dates directly. The `input_format` attribute takes any format string built from `dd`, `mm`, and `yyyy` segments separated by a single character (`/`, `.`, `-`). Skip it and the format gets picked from the `locale` attribute.
  ```heex
  <.date_picker name="date" typeable />
  <.date_picker name="date" typeable input_format="dd.mm.yyyy" />
  <.date_picker name="date" typeable input_format="yyyy-mm-dd" />
  <.date_picker name="date" typeable locale="de" /> <!-- uses dd.mm.yyyy -->
  ```
- **DatePicker**: New `hour_cycle` attribute on `<.date_time_picker>` using CLDR values (`"h12"` or `"h23"`). Skip it and the value gets picked from the `locale`. Most non-English locales default to `"h23"` (24-hour), and English locales default to `"h12"` (12-hour with AM/PM). Replaces the older `time_format` attribute (see Deprecations).
  ```heex
  <.date_time_picker name="date" hour_cycle="h23" />
  <.date_time_picker name="date" locale="fr" /> <!-- defaults to h23 -->
  ```
- **Dropdown**: Added submenu support through the `dropdown_submenu_trigger` component and the `:submenu` slot, so you can build nested menus.
  ```heex
  <.dropdown>
    <.dropdown_link navigate={~p"/profile"}>Profile</.dropdown_link>
    <.dropdown_submenu_trigger submenu="more">More Options</.dropdown_submenu_trigger>
    <:submenu id="more">
      <.dropdown_link navigate={~p"/settings"}>Settings</.dropdown_link>
      <.dropdown_link navigate={~p"/preferences"}>Preferences</.dropdown_link>
    </:submenu>
  </.dropdown>
  ```
- **Select**: Options can now be disabled. Pass a keyword list with `disabled: true` (e.g., `[[key: "Label", value: "val", disabled: true]]`). Disabled options look dimmed, can't be picked, and keyboard navigation skips over them.
  ```heex
  <.select
    name="status"
    options={[
      [key: "Active", value: "active"],
      [key: "Pending", value: "pending", disabled: true],
      [key: "Archived", value: "archived"]
    ]}
  />
  ```
- **Select**: Added a `:toggle` slot if you want to fully customize the toggle, plus a `:toggle_label` slot for tweaking how selected options show up while keeping the default toggle styling (affixes, clear button, chevron).
  ```heex
  <!-- `:toggle` replaces the toggle's entire inner contents. No default affixes, clear button, or chevron. -->
  <.select name="tags" multiple options={@tags}>
    <:toggle :let={{label, value}}>
      <span class="chip"><.icon name="hero-tag" /> {label}</span>
    </:toggle>
  </.select>
  <!-- `:toggle_label` only customizes how each selected option is rendered. The default toggle (affixes, clear button, chevron) stays intact. -->
  <.select name="tags" multiple options={@tags}>
    <:toggle_label :let={{label, value}}>
      <span class="badge">{label}</span>
    </:toggle_label>
  </.select>
  ```
- **Popover**: Added an `open` attribute so you can drive the panel state from a LiveView assign, plus `on_open` and `on_close` JS callbacks that run after the enter and leave animations.
  ```heex
  <.popover id="filters" open={@show_filters} on_open={JS.push("filters_opened")}>
    <.button>Filters</.button>
    <:content>...</:content>
  </.popover>
  ```
- **Overlay Components**: Programmatic `open_*`, `close_*`, and `toggle_*` helpers are now available for all overlay components: Dialog, Popover, Select, Autocomplete, Dropdown, DatePicker, TagsInput, and Tooltip. Each helper comes in three forms: a bare `%JS{}` for `phx-click`, a `%Socket{}` form for server-side control, and a JS-chaining form for piping onto an existing `%JS{}` struct. `on_open` and `on_close` JS callbacks were also added to Select, Autocomplete, Dropdown, and Tooltip, matching the existing Popover callbacks.
  ```elixir
  # Client-side (phx-click, phx-mounted, etc.)
  Fluxon.open_popover("my-popover")
  Fluxon.close_select("country-select")
  Fluxon.toggle_dropdown("actions-menu")
  # Server-side (from a handle_event or handle_info)
  Fluxon.open_popover(socket, "my-popover")
  Fluxon.close_dialog(socket, "confirm-dialog")
  # Chained onto an existing JS pipeline
  JS.push("saved") |> Fluxon.close_popover("my-popover")
  ```
- **Loading**: Three new equalizer-style variants: `bars-fade`, `bars-scale`, and `bars-scale-fade`.
  ```heex
  <.loading variant="bars-scale" class="size-6 text-primary" />
  ```
- **Textarea**: Added an `autogrow` attribute that makes the textarea grow and shrink as the content changes, clamped between `min_rows` and `max_rows`.
  ```heex
  <.textarea
    name="message"
    label="Message"
    autogrow
    min_rows={2}
    max_rows={8}
    placeholder="Type your message..."
  />
  ```
- **Calendar & DatePicker**: The `locale` attribute now drives every locale-aware bit of behavior. It translates navigation labels, month names, weekday headers, time picker labels, and confirmation buttons. It also picks the default `week_start` (Monday for most European locales, Saturday for Arabic, and so on), the default `display_format` (`%d.%m.%Y` for German, `%Y-%m-%d` for Swedish), and the default `input_format` for typeable mode. 37 locales are supported, including regional ones like `en-GB`, `en-AU`, `en-CA`, `es-MX`, `fr-CA`, and `zh-TW`. If you set `week_start`, `display_format`, or `input_format` directly, your value wins over the locale default.
  ```heex
  <.date_picker name="date" locale="en-GB" typeable />
  <.date_picker name="date" locale="de" />
  <.date_time_picker name="date" locale="fr" />
  <.date_picker name="date" locale="de" week_start={0} /> <!-- override locale default -->
  ```

##### Enhancements

- **Autocomplete**: Options can now be disabled, same way as Select. Pass a keyword list with `disabled: true` (e.g., `[[key: "Label", value: "val", disabled: true]]`). Disabled options look dimmed, can't be picked, and keyboard navigation skips over them.
  ```heex
  <.autocomplete
    name="status"
    options={[
      [key: "Active", value: "active"],
      [key: "Archived", value: "archived", disabled: true]
    ]}
  />
  ```
- **Theme**: Colors were tuned for better contrast, calmer soft tones, and more uniform borders on Button, Badge, and Alert. Soft-foreground colors now come from the base semantic tokens, so overriding `--primary`, `--info`, `--danger`, `--success`, or `--warning` cascades through the soft variants on its own. Nested soft components inside a colored alert or toast get an elevated surface tint so they don't blend into the parent. Disabled form controls now share the same opacity across the board.
  ```css
  :root {
    --primary: oklch(0.55 0.18 250);
    /* soft, soft-foreground, and primary-border tokens follow automatically */
  }
  ```
- **Button & Tabs**: Tweaked icon sizing and spacing so they line up better with typical design system proportions.
- **Checkbox & Radio**: Default indicator size dropped from 18px to 16px (`size-4`) so it pairs more naturally with `text-sm` labels and matches typical form control sizes.
- **Select**: The listbox now scrolls to the selected option when it opens.
- **DatePicker**: `<.date_range_picker>` now supports `close="auto"`, which closes the calendar once both dates are picked.
- **Calendar & DatePicker**: New `allow_deselect` attribute (defaults to `true`). Set it to `false` to stop users from clearing the selection by clicking an already-selected date. Useful when the field is required.
  ```heex
  <!-- Date must always be selected -->
  <.calendar name="required_date" value={Date.utc_today()} allow_deselect={false} />
  <!-- At least one date must remain selected -->
  <.calendar name="dates[]" multiple allow_deselect={false} />
  ```
- **Loading**: Added a `label` attribute for an accessible name. When set, the component renders with `role="status"` and an `aria-label`, giving screen readers something meaningful to announce.
- **Accordion**: A lot has changed here. The CSS-only expand/collapse animation is smoother now (no more flicker on rapid toggles). Open state is driven from the server and re-syncs from `expanded` on every LiveView patch. There's a per-item `disabled` attribute. An optional `:indicator` slot for swapping out the chevron. Attributes on the `:header` slot now forward onto the trigger button (`phx-click`, `phx-value-*`, etc.).
  ```heex
  <.accordion multiple>
    <.accordion_item expanded>
      <:header phx-click={JS.push("section_opened")}>Profile</:header>
      <:panel>Profile content</:panel>
    </.accordion_item>
    <.accordion_item disabled>
      <:header>Coming soon</:header>
      <:panel>Locked content</:panel>
    </.accordion_item>
    <.accordion_item>
      <:header>Plus / Minus</:header>
      <:indicator>
        <.icon name="hero-plus" class="size-4 group-data-expanded/accordion-item:hidden" />
        <.icon name="hero-minus" class="size-4 hidden group-data-expanded/accordion-item:block" />
      </:indicator>
      <:panel>Custom indicator</:panel>
    </.accordion_item>
  </.accordion>
  ```

##### Bug Fixes

- **Select**: Fixed the clear button losing its event handlers after a LiveView DOM patch.
- **Select**: Fixed the highlight jumping to an invalid spot when you deselect in multiple mode.
- **Select**: Fixed highlight glitches with cascading or dependent selects when options change on the fly via LiveView.

##### Deprecations

- **DatePicker**: `time_format` is deprecated. Use `hour_cycle` instead. The old `"12"` and `"24"` values still work but log a warning.
- **Select**: `search_no_results_text` is deprecated. Use `no_results_text` instead. The old name still works but logs a warning.
- **Design System**: `bg-accent` / `--background-accent` is deprecated in favor of `highlight`, `highlight-strong`, `bg-sunken`, and `bg-control`. The token still works for backward compatibility and will be removed in a future major version.

##### Breaking Changes

- **Select / DatePicker**: The toggle wrapper element used to render with `data-part="root"`. It's now `data-part="field-root"`. If you've got custom CSS targeting `[data-part=root]` inside a Select or DatePicker, switch the selector to `[data-part=field-root]`.
- **Calendar & DatePicker**: `week_start` now defaults to whatever the locale uses, instead of always defaulting to `0` (Sunday). This only affects components with a non-English `locale` and no explicit `week_start`. Those will pick up the locale's natural week start day (so Monday for most European locales, for example). Components on the default `locale="en"` or with `week_start` set explicitly aren't affected. To get the old behavior, pass `week_start={0}`.
- **Calendar & DatePicker**: `display_format` now defaults to the locale's typical date format instead of always `"%b %-d, %Y"`. Same caveat as above: it only matters when you use a non-English `locale` without setting `display_format` yourself. Pass `display_format="%b %-d, %Y"` to keep the old behavior.
- **DatePicker**: The `inline` attribute is gone. Use the new `<.calendar>` component for inline calendar rendering. To migrate: swap `<.date_picker inline />` for `<.calendar />`, and `<.date_range_picker inline />` for `<.calendar_range />`.
- **Select**: Enter only selects a highlighted option when the listbox is already open. Before, Enter would open it. This frees Enter up for native form submission. Use Space to open the listbox.
- **Tooltip**: Default `delay` went from `0` (instant) to `200` (200ms) so tooltips don't flicker on quick hovers. Once a tooltip has been shown, subsequent tooltips on nearby elements open instantly until 500ms passes with no visible tooltip (a warmup effect). Set `delay={0}` if you want them to fire instantly.
- **Accordion**: The `icon` boolean attribute on `accordion_item` is gone. To hide the chevron, pass an empty `:indicator` slot. To customize it, fill the slot with whatever you want.
- **Accordion**: The `animation_duration` attribute on `accordion` is gone. Animation duration is now CSS-controlled, so override it with a custom `class` if you need to.
- **Accordion**: The trigger element changed from `data-part="header"` to `data-part="trigger"`. If you've got custom CSS targeting `[data-part=header]` inside an Accordion, switch the selector to `[data-part=trigger]`.
- **Dropdown**: The custom `:toggle` slot is now a self-contained, accessible button instead of a wrapper around your own interactive element. The slot is rendered inside a focusable `role="button"` element that owns the trigger wiring (`tabindex`, `aria-haspopup`, `aria-controls`, `aria-expanded`, and the disabled state), so the toggle stays a single focusable control. Put the trigger content directly in the slot and style it with the slot's `class`. The content must be non-interactive: a nested `<button>` or link now creates a second focusable control inside the toggle. To migrate, move the inner element's classes onto `:toggle class` and drop the wrapping element.
  ```heex
  <!-- Before -->
  <:toggle>
    <button class="flex items-center gap-2 rounded-lg px-3 py-2 hover:bg-accent">
      <img src={@avatar} class="size-6 rounded-full" /> Account
      <.icon name="hero-chevron-down" />
    </button>
  </:toggle>
  <!-- After -->
  <:toggle class="flex items-center gap-2 rounded-lg px-3 py-2 hover:bg-accent">
    <img src={@avatar} class="size-6 rounded-full" /> Account
    <.icon name="hero-chevron-down" />
  </:toggle>
  ```
- **Dropdown**: The toggle element changed from `data-part="button"` to `data-part="toggle"`. If you've got custom CSS or JS targeting `[data-part=button]` inside a Dropdown, switch the selector to `[data-part=toggle]`.
- **Modal**: The `container_class` attribute is gone. If you need to style the outer container, use `class` on the root or target the relevant `data-part` with a selector.
- **Modal, Sheet, Popover, Dropdown, Select, Autocomplete, TagsInput**: The `animation`, `animation_enter`, and `animation_leave` attributes are gone across the board. Animations are now driven internally (by Motion One for Modal and Sheet, and by the shared transition utility for the floating components), and for Modal and Sheet are picked from the `placement`. Custom enter/leave animations are no longer supported on any of these components. Templates that still pass these attributes won't compile.
- **Modal**: The `full-left`, `full-right`, `full-top`, and `full-bottom` placements are gone. They were edge-to-edge full panels, which is exactly what `<.sheet>` already does. Migrate by switching to `<.sheet>` with the matching placement: `placement="full-left"` becomes `<.sheet placement="left">`, `full-right` becomes `right`, `full-top` becomes `top`, `full-bottom` becomes `bottom`.
- **Sheet**: `class` and `backdrop_class` defaults are now `nil` (used to be `""`). Visible behavior doesn't change.

#### v2.3.1 (2025-11-14)

##### Bug Fixes

- **Popover & Tabs**: Fixed an issue where clicking links inside popovers containing tabs would trigger an aria-hidden accessibility warning.
- **Modal & Sheet**: Fixed an issue where nested modals would both close when clicking the "X (close)" button on the inner modal and body overflow would remain locked after closing all modals.
- Fixed an issue where dialog close events were being logged to the console.

#### v2.3.0 (2025-10-28)

##### New

- **DatePicker**: Added `disabled_dates` attribute for flexible date disabling beyond min/max constraints. Supports disabling specific dates, date ranges, and pattern-based matching including weekends, weekdays, day of month, ISO weeks, recurring annual dates, entire months, and years.
  ```heex
  <.date_picker
    name="availability"
    disabled_dates={[
      :weekends,              # No weekends
      {:weekday, 3},          # No Wednesdays
      {:day, 15},             # No 15th of any month
      {:month_day, 12, 25},   # No Christmas
      {:month, 4},            # No April dates
      {:week, 33}             # No ISO week 33
    ]}
  />
  ```

#### v2.2.1 (2025-10-26)

##### Bug Fixes

- **Loading**: Fixed an issue where multiple loading components on the same page caused duplicate ID errors in SVG animations. Each loading component instance now generates unique animation IDs.

#### v2.2.0 (2025-10-22)

##### Enhancements

- **DatePicker**: Added `granularity` attribute with support for `day`, `month`, and `year` modes. The calendar now renders month or year grids when using non-day granularity, with automatic date normalization and display format adjustments.
- **Select & Autocomplete**: Improved rendering of multi-level nested optgroups with proper visual indentation for deeply nested option groups.
- **Checkbox & Switch**: Added `checked_value` and `unchecked_value` attributes to support custom form values. Components now allow specifying what values are submitted when checked or unchecked (e.g., `"1"`/`"0"`, `"yes"`/`"no"`). Defaults to `"true"`/`"false"` for backward compatibility.

##### Bug Fixes

- **Theme**: Fixed an issue where semantic color backgrounds were semi-transparent, causing underlying UI elements to show through when used as positioned overlays. Alert and other semantic components now use solid backgrounds.
- **Input**: Fixed an issue where hidden inputs were visually rendering as text inputs. Hidden inputs now render without any additional markup or styling.

##### Breaking Changes

- **Select**: The native select now only renders a placeholder option when the `placeholder` attribute is explicitly provided. Previously, an empty placeholder option was always included even when no placeholder was specified. To maintain the previous behavior of always showing an empty option, pass `placeholder=""` (empty string) to the native select component.

#### v2.1.0 (2025-08-31)

##### New

- **Usage Rules**: Added support for [usage_rules](https://github.com/ash-project/usage_rules).

##### Enhancements

- **Button**: Improved icon spacing consistency across all button sizes for better visual alignment.

##### Bug Fixes

- **DatePicker**: Fixed time input spinner arrows appearing in Firefox which caused broken state when interacting with them. The spinners are now hidden consistently across all browsers.
- **Dropdown, Select, Tooltip, Popover, DatePicker, Autocomplete**: Fixed an issue where floating elements would appear in the wrong position when used inside modals or sheets, especially after scrolling.

##### Breaking Changes

- **DatePicker**: The time input fields (`time-hour`, `time-minute`, `time-second`) are no longer submitted with the form data. If you were relying on these separate time fields in your form submissions, you'll need to update your code to use the main datetime field instead.

#### v2.0.0 (2025-08-19)

##### Theming

This release introduces a theming system for **Fluxon UI** built on semantic colors and design tokens, replacing hardcoded color values with a token-based architecture that adapts to light and dark modes.

The Fluxon UI theming system is based on CSS custom properties (design tokens) that provide semantic meaning to colors. Instead of using specific TailwindCSS color names like `blue-500` or `red-600`, Fluxon UI components now use semantic colors (`primary`, `info`, `success`, `warning`, `danger`) that convey intent and meaning. This approach utilizes meaningful color names that convey purpose instead of specific hues, backed by CSS custom properties for colors, backgrounds and borders. The design system integrates with TailwindCSS, utilizing its utility-first approach while providing semantic theming capabilities across all Fluxon UI components.

**Theme Customization**

The theming system supports customization through CSS custom properties. When you override theme tokens, all Fluxon UI components automatically adapt to use the new colors, borders, shadows, and other design elements:

```css
:root {
  /* Custom primary color - purple theme */
  --primary: light-dark(#7c3aed, #a855f7);

  /* Custom background colors */
  --background-base: light-dark(#fafafa, #0a0a0a);

  /* Custom semantic colors */
  --success: #10b981;
  --warning: #f59e0b;
}
```

##### New

- **Button**: Added a new `surface` variant, which provides a bordered, subtle background ideal for contained secondary actions.
- **Button**: Added icon-only sizes (`icon-xs`, `icon-sm`, `icon-md`, `icon`, `icon-lg`, `icon-xl`) for creating square buttons with centered icons.
- **Button**: New `button_group` component to visually group multiple buttons together.
- **Badge**: Introduced a full set of variants: `solid`, `soft`, `surface` (default), `outline`, `dashed`, and `ghost`.
- **Badge**: Added more sizing options with new `xs`, `sm` (default), `md`, `lg`, and `xl` sizes.
- **Checkbox**: Added support for the indeterminate state, which displays a dash icon to indicate that the checkbox is neither checked nor unchecked.
- **Switch**: Added support for the `rest` attribute, allowing additional HTML attributes to be passed directly to the underlying input element.
- **Select**: Added support for multiple affix slots (`inner_prefix`, `inner_suffix`, `outer_prefix`, `outer_suffix`).
- **Select**: Added `xs` size.
- **Autocomplete**: Added support for multiple affix slots (`inner_prefix`, `inner_suffix`, `outer_prefix`, `outer_suffix`).
- **Autocomplete**: Added `xs` and `xl` sizes.
- **Input**: Added support for multiple affix slots (`inner_prefix`, `inner_suffix`, `outer_prefix`, `outer_suffix`).
- **Input**: Added `xs` size.
- **Input**: New `input_group` component to visually group multiple inputs together.
- **DatePicker**: Added support for multiple affix slots (`inner_prefix`, `inner_suffix`, `outer_prefix`, `outer_suffix`).
- **DatePicker**: Added `xs` size.
- **Tabs**: Added size support with `xs`, `sm`, and `md` (default) options.
- **Popover**: Added programmatic control support with [`Fluxon.open_popover/1`](Fluxon.html#open_popover/1) and [`Fluxon.close_popover/1`](Fluxon.html#close_popover/1) functions for client-side popover management.
- **Form Components**: Added support for the `form` attribute on all form components (Autocomplete, Checkbox, Radio, Select, Switch), allowing form inputs to be associated with forms anywhere in the document.

##### Enhancements

- **Form Components & Tabs**: Adjusted default height sizes to be more compact. The default `md` size is now 36px (previously 40px) while maintaining a 4px linear scale across all sizes.
- **Button**: The component now automatically renders as a link (`<a>`) if `href`, `navigate`, or `patch` attributes are provided.
- **Button**: Added support for the `disabled` attribute on link buttons. When a button with `href`, `navigate`, or `patch` is disabled it becomes non-interactive, preventing navigation or patching actions.
- **Modal & Sheet**: Fixed an issue where dialogs were pushing down page content instead of overlaying it. Dialogs now properly use fixed positioning to prevent layout shifts.

##### Breaking Changes

- **Alert**: The `variant` attribute has been removed to standardize on the `color` attribute. Alerts now use `color` to define their appearance, accepting `primary`, `danger`, `warning`, `success`, and `info`.
- **Button**: Variants have been updated for consistency. `variant="primary"` is now `variant="solid" color="primary"`, and `variant="secondary"` is now `variant="soft" color="primary"`.
- **Badge**: The `pill` variant is replaced by `class="rounded-full"`, and the `flat` variant is now `soft`. The default variant has been renamed to `surface`.
- **Badge**: Direct support for all TailwindCSS colors has been removed. Badges now use a semantic color palette: `primary`, `danger`, `warning`, `success`, and `info`. For custom colors, you can use the `class` attribute to apply custom background, text, and border styles.
- **Forms**: The default size `base` has been renamed to `md` across all form components (`Select`, `Switch`, `Autocomplete`, `Input`, `DatePicker`) to ensure consistent sizing options.
- **Input**: The `inner_prefix` and `inner_suffix` slots no longer require manual padding adjustments. The component now handles this automatically.
- **Switch**: The `color` attribute now only accepts semantic colors: `primary`, `danger`, `success`, `warning`, and `info`.

#### v1.2.0 (2025-07-03)

##### New

- **Gettext**: Added built-in support for translating validation errors across all form components. You can now configure a translation function to handle Phoenix validation error messages with Gettext or custom translation logic. See the [Error Translation guide](gettext.html) for setup instructions.

#### v1.1.4 (2025-06-13)

##### Bug Fixes

- **Select**: Fixed an issue where the search input would lose focus after making a selection in multiple selection mode with search enabled ([#82](https://github.com/fluxonui/fluxon/issues/82))

#### v1.1.3 (2025-06-12)

##### Enhancements

- **Select**: Added server-side search support. The Select component now supports server-side filtering by setting the `on_search` attribute to a LiveView event name.
- **Dropdown**: Added better dark mode support for highlighted dropdown items ([#78](https://github.com/fluxonui/fluxon/issues/78))
- **Accordion**: Added support for additional HTML attributes to be applied to the accordion container and accordion item. ([#72](https://github.com/fluxonui/fluxon/issues/72))

##### Bug Fixes

- **DatePicker**: Fixed an issue where datetime strings were not properly parsed when provided as values to the DatePicker component ([#71](https://github.com/fluxonui/fluxon/issues/71))
- **DatePicker**: Fixed an issue in the DatePicker component where selecting a date in the datetime picker caused subtle visual jitter ([#63](https://github.com/fluxonui/fluxon/issues/63))

#### v1.1.2 (2025-05-12)

##### Enhancements

- **DatePicker**: Prevent the time inputs from displaying spin buttons in Firefox ([#70](https://github.com/fluxonui/fluxon/issues/70))

#### v1.1.1 (2025-04-17)

##### Bug Fixes

- **DatePicker**: Fixed an issue in the DatePicker component where calendar grid cells were expanding to an incorrect height in Safari. Fix [#63](https://github.com/fluxonui/fluxon/issues/63).

#### v1.1.0 (2025-04-14)

##### Tailwind CSS v4

Components have been updated to support Tailwind CSS v4. This involved refactoring internal utility classes and state variant syntax to align with the latest version. As a result, this release is fully compatible with Phoenix 1.8. For more details on setup, see the [installation guide](https://fluxonui.com/getting-started/installation).

##### Enhancements

- **DatePicker**: The toggle button now defaults to `w-full`, ensuring it expands to the full width of its container for a more consistent layout.
- **Dropdown**: Menu items (buttons and links) now correctly apply `cursor-pointer` by default, enhancing visual feedback for interactivity.
- **Dropdown**: Icons within menu items no longer apply a default text color. They now inherit color directly from the parent item, simplifying style customization and ensuring visual consistency.
- **Autocomplete**: Added a new `debounce` attribute to the Autocomplete component. This integer attribute, defaulting to 200 milliseconds, controls the delay before triggering the `on_search` event for server-side searches.

##### Bug Fixes

- **Autocomplete**: Fixed an issue where the autocomplete's clear button did not properly clear the input value.

##### Deprecations

- The `skip_conflicts: true` option for component imports is now deprecated. Please use the `:only` and `:except` options for more explicit control over imported components. Refer to the [installation guide](https://fluxonui.com/getting-started/installation#component-conflicts) for updated usage.

#### v1.0.25 (2025-03-31)

##### Enhancements

- **Select, Autocomplete, DatePicker**: The positioning of the floating elements has been changed from `absolute` to `fixed`. This prevents listbox from being clipped by parent elements with `overflow: hidden`.
- **Modal, Sheet**: The components now prevent unintended closure when dragging from inside to outside the dialog. This enhancement improves usability by allowing users to interact with dialog content, such as text selection, without accidentally closing the dialog when the mouse is released outside its boundaries.

#### v1.0.24 (2025-03-26)

##### Bug Fixes

- **Select**: Fixed an issue where the select component was emitting duplicate "change" events when in searchable mode.

#### v1.0.23 (2025-03-25)

##### Enhancements

- **Autocomplete**: Added support for clearing the autocomplete selection with a new clear button. The `clearable` attribute can now be used to enable this feature. When enabled, a clear button appears next to the input field when a selection is made. Clicking the button clears the current selection.
- **Dropdown**: Added support for disabled dropdown items. The Dropdown component now respects `disabled`, `data-disabled`, and `aria-disabled` attributes on menu items. Keyboard navigation and mouse interactions will skip over disabled items.
- **Autocomplete, Select**: Added support for custom header and footer content in the Select and Autocomplete components. Users can now include additional elements like action buttons or filters at the top and bottom of the listbox using the new `:header` and `:footer` slots. These slots accept a `class` attribute for custom styling.
- **Select**: The "Clear selection" button is now keyboard accessible with `tabindex="0"`, allowing users to interact with it using keyboard navigation.

#### v1.0.22 (2025-03-13)

##### Enhancements

- **Autocomplete**: Search event payload now includes the input element's ID. This enhancement allows developers to more easily identify which specific autocomplete instance triggered a search event in multi-input scenarios. The `id` property is now available in the event payload alongside the existing `query` property when handling autocomplete search events.
- **Dropdown**: Added automatic closing of the dropdown menu when a menu item is clicked. This behavior improves usability by closing the menu after a selection is made, particularly useful for button-type menu items that don't trigger page navigation.

##### Bug Fixes

- **Autocomplete, DatePicker**: Fixed an issue where the fields were triggering premature validations during phx-change events. It now prevents validation from occurring before user interaction with the field. Fix [#51](https://github.com/fluxonui/fluxon/issues/51).
- **Autocomplete**: Fixed an issue where the component's selection state was not properly cleared when the input was emptied. Now, when the input value is cleared (e.g., using Cmd+Backspace), the component correctly resets its internal selection state. This ensures that the component's state remains consistent with the empty input, preventing potential conflicts between the displayed value and the internal selection.
- **DatePicker**: Fixed an issue where changing the field value via LiveView did not update the DatePicker selection. The component now synchronizes correctly with LiveView updates, ensuring accurate highlighting in the calendar. Fix [#54](https://github.com/fluxonui/fluxon/issues/54).
- **DatePicker**: Fixed an issue where the AM/PM select was not correctly updating to "PM" when a time after 12:00 PM was set.

## Upgrading to v2.0

Source: https://docs.fluxonui.com/v2-0.html

This guide provides instructions for upgrading your application to Fluxon v2.0. This release introduces a new theming system and includes several breaking changes designed to improve consistency and customization across the component library.

#### Theming System

Fluxon v2.0 introduces a token-based theming system that replaces hardcoded color values throughout the component library. This system is now required for components to function correctly, as TailwindCSS depends on these definitions to process the new color tokens.

Import the theme stylesheet in your `app.css`:

```css
@import "../../deps/fluxon/priv/static/theme";
```

This file provides the color definitions (primary, danger, warning, success, info), design tokens for spacing, borders, and shadows, along with light/dark mode support.

Instead of using raw TailwindCSS colors like `blue-500` or `green-600`, components now reference contextual names that adapt to your theme configuration. For details on how this works, see the [colors documentation](https://fluxonui.com/getting-started/colors). The [themes guide](https://fluxonui.com/getting-started/themes) covers customization options.

#### Breaking Changes

This section details the breaking changes for each component and how to update your code.

##### Alert

The `variant` attribute has been removed to standardize on the `color` attribute. Alerts now use `color` to define their appearance, accepting `primary`, `danger`, `warning`, `success`, and `info`.

```diff
- <.alert variant="error">
+ <.alert color="danger">
```

##### Badge

- The `variant="flat"` is now `variant="soft"`. The default variant has been renamed to `surface`.
- The `pill` variant is removed. Use the `class="rounded-full"` instead.
- Direct support for all TailwindCSS colors has been removed. Badges now use a semantic color palette: `primary`, `danger`, `warning`, `success`, and `info`. For custom colors, you can use the `class` attribute to apply custom background, text, and border styles.
  The following color replacements should be made:
    - `green` → `success`
    - `blue` → `info`
    - `yellow` → `warning`
    - `red` → `danger`
  For other colors, apply classes directly:
  ```diff
  - <.badge color="violet">
  + <.badge class="bg-violet-100/50 text-violet-700 border-violet-200/90">
  ```
  For the pill variant:
  ```diff
  - <.badge variant="pill">
  + <.badge class="rounded-full">
  ```

##### Button

- The component now automatically renders as a link (`<a>`) if `href`, `navigate`, or `patch` attributes are provided. You should remove any `as="link"` attributes.
  ```diff
  - <.button as="link" navigate={~p"/account"}>
  + <.button navigate={~p"/account"}>
  ```
- Button colors have been updated to use the semantic color palette. The following replacements should be made:
    - `green` → `success`
    - `blue` → `info`
    - `yellow` → `warning`
    - `red` → `danger`
  ```diff
  - <.button color="green">
  + <.button color="success">
  ```

##### Forms

The default size `base` has been renamed to `md` across all form components (`Select`, `Switch`, `Autocomplete`, `Input`, `DatePicker`) to ensure consistent sizing options.

##### Input

The `inner_prefix` and `inner_suffix` slots no longer require manual padding adjustments. The component now handles this automatically.

```diff
- <.input field={f[:username]} class="pl-8">
+ <.input field={f[:username]}>
    <:inner_prefix>
      <.icon name="u-at-sign" />
    </:inner_prefix>
  </.input>
```

##### Switch

The `color` attribute now only accepts semantic colors: `primary`, `danger`, `success`, `warning`, and `info`. The following replacements should be made:

- `green` → `success`
- `blue` → `info`
- `yellow` → `warning`
- `red` → `danger`

```diff
- <.switch color="green">
+ <.switch color="success">
```

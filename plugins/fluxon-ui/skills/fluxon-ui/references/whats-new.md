# Fluxon release posts

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

**Contents**

- v3.0.0
- v2.0.0
- v1.1.0
- v1.0.21
- v1.0.16
- v1.0.11
- v1.0.10
- v1.0.6
- v1.0.2

## v3.0.0

Source: https://fluxonui.com/whats-new/v3-0-0

[What's new](https://fluxonui.com/whats-new)

  July 8, 2026  ·  v3.0.0

### Fluxon 3 is here

Five new components, a typeable date picker, localization across 37 locales, and a long list of polish on the components you already use.

  May 18th, 2026    v3.0.0

#### Fluxon 3 is here

This is the biggest Fluxon release so far. Five new components, localization, a reworked dark mode, and a good amount of new features and bug fixes. It ended up being 277 commits on the v3 branch. That is a lot, but about 200 of them were just small tweaks. Spacing, colors, little UX things you probably would not notice on their own.

You'll also notice the Fluxon website got a full refresh. I went back through all the examples, added a bunch of new ones, and there are a few new dashboard and layout templates too.

I will focus on the big stuff here. The new components are [Scroll Area](https://fluxonui.com/components/scroll-area), [Calendar](https://fluxonui.com/components/calendar), [Number Input](https://fluxonui.com/components/number-input), [Tags Input](https://fluxonui.com/components/tags-input), and [Toast](https://fluxonui.com/components/toast). There is also a typeable [Date Picker](https://fluxonui.com/components/date-picker) now, plus dates and times that follow the user's locale.

##### New components

###### Scroll Area

Scroll Area swaps the native scrollbar for a custom one that looks the same in every browser, on both mouse and trackpad. On touch devices it leaves the native scroll alone, so momentum scrolling still feels right.

The `type` attribute controls when the bar shows up: `hover` (the default), `scroll`, `always`, or `auto`. Put padding on `viewport_class` so it scrolls with the content, and width and height on the root.

###### Calendar

The Calendar is a standalone, always-visible component for picking dates. `<.calendar>` handles single and multiple dates, and `<.calendar_range>` handles ranges. There's also a `static` attribute that makes it read-only (no header, no inputs, but the selected days still highlight).

December 2026 Sun Mon Tue Wed Thu Fri Sat 29 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9 December 2026 Sun Mon Tue Wed Thu Fri Sat 29 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9

###### Number Input

Number Input is a new component for numeric values. It has plus and minus buttons on the sides, keyboard arrows, modifier keys for bigger or smaller steps (`Shift`, `Alt`), `Home`/`End`, `PageUp`/`PageDown`, and an optional `Alt` + mouse wheel scrubbing mode.

Formatting goes through `Intl.NumberFormat`, so locale-aware display (currency, percent, fraction digits) works out of the box. Behind the scenes it shows a formatted text field and keeps a hidden input with the raw number next to it, so the server always gets a clean value no matter the locale.

Quantity Price

###### Tags Input

Tags Input is a multi-value field where the selected values show up as tags you can dismiss. It sits somewhere between [Select](https://fluxonui.com/components/select) and [Autocomplete](https://fluxonui.com/components/autocomplete). The goal is the same, pick from a set of options, mostly what changes is the UX. It has two modes: toggle mode (the default), where the tags sit inside a Select-style toggle, and typeable mode, where they render inline next to a normal text input.

It takes the same option shape as `<.select>`: strings, tuples, keyword lists, atoms, ranges, and nested groups all work.

LiveView Elixir Phoenix LiveView Elixir Ecto OTP Tailwind PostgreSQL Loading... Phoenix LiveView Elixir Ecto OTP Tailwind PostgreSQL

###### Toast

This is probably the most exciting addition in this release. It's still experimental, so it ships in **preview**. I haven't had the time to really stress-test it yet, so expect some bugs, and the API, the styling, and a few behaviors can still change a fair bit before it settles.

###### Semantic colors

Each color tints the background and adds a leading icon. Pick the one that matches what the message means.

Default Info Success Warning Error

###### Action buttons

A toast can carry one or more action buttons. Each one's `position:` says where it goes. The default is `:below` (stacked under the title), and `:inline` puts it on the same row as the title. Clicking an action pushes a named event back to the LiveView and dismisses the toast (unless you pass `dismiss: false`).

User added Deploy ready

  Backdrop

  Sheet dialog

BS Bob Smith Active Editor at Acme Email bob.smith@example.com Handle @bobsmith Joined May 18, 2026 Local time UTC −03:00 Close Send message

###### Multi-step progress

For longer-running work like uploads or background jobs, you can start a toast with `Fluxon.send_toast_loading/3` and update it as things move along with `Fluxon.resolve_toast/4`. It reuses the same toast id, so the user sees one notification that changes its title, content, and color instead of a stack of separate ones.

You can also pass `content:` with any HEEx fragment to render your own markup inside the toast (a progress bar, a step counter, an avatar, whatever you need).

Upload 12 photos Deploy to staging

##### New features

Plenty also landed on the components you already use. The ones I think are worth calling out:

###### Typeable Date Picker

Setting `typeable` on `<.date_picker>` swaps the toggle button for a text input where you type the date directly. The `input_format` attribute takes any format built from `dd`, `mm`, and `yyyy` segments, separated by `/`, `.`, or `-`. Skip it and the format comes from the `locale` attribute.

Default December 2026 Sun Mon Tue Wed Thu Fri Sat 29 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9 dd.mm.yyyy December 2026 Sun Mon Tue Wed Thu Fri Sat 29 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9 ISO yyyy-mm-dd December 2026 Sun Mon Tue Wed Thu Fri Sat 29 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9

###### Localization

The Calendar and the Date Picker now ship with more than 35 locales, including regional ones like `en-GB`, `en-AU`, `en-CA`, `es-MX`, `fr-CA`, and `zh-TW`. Set the `locale` attribute and it translates the month names, the weekday headers, the navigation labels, the time picker labels, and the confirmation buttons.

It also picks sensible defaults for each locale: the week start (Monday for most European locales, Saturday for Arabic), the display format (`%d.%m.%Y` for German, `%Y-%m-%d` for Swedish), the hour cycle on the date time picker (the new `hour_cycle` attribute, 12h for English, 24h for most others), and the typeable input format. Set any of these yourself and your value wins over the locale default.

German (de) Dezember 2026 Mo Di Mi Do Fr Sa So 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9 10 French (fr) décembre 2026 lun mar mer jeu ven sam dim 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9 10

###### Date Picker presets

The Date Picker now has a `presets` attribute that adds a sidebar of date shortcuts next to the calendar grid. Pass `{label, date}` tuples for single dates, or `{label, start, end}` tuples for ranges. Presets respect `min`/`max` and disabled dates, so anything out of range gets dimmed and ignored.

Pick a date Today Tomorrow In a week In a month December 2026 Sun Mon Tue Wed Thu Fri Sat 29 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9

###### Multi-month date range picker

The Date Range Picker can now show several months next to each other through the new `months` attribute (1 to 4, default 1). It helps with longer ranges like hotel stays or travel windows, where seeing two or three months at once means less flipping back and forth.

One set of previous and next arrows shifts every visible grid by a single month. The layout also adapts to the screen: one grid on phones, up to two on tablets, three on smaller desktops, and four on wide displays. So even with `months=4` set, you still get a usable picker on a small screen.

Stay period December 2026 January 2027 Sun Mon Tue Wed Thu Fri Sat 29 30 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6 7 8 9 Sun Mon Tue Wed Thu Fri Sat 27 28 29 30 31 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 1 2 3 4 5 6

###### Custom toggle for Select

Two new slots landed on `<.select>`: `:toggle`, if you want to replace the default toggle completely, and `:toggle_label`, if you want to keep the default toggle styling (affixes, chevron, clear button) and only change how the selected values render.

Paired with the existing `:option` slot, you can keep the list and the toggle in sync. A common case is a status or priority picker, where each option shows a colored dot next to its name, both in the dropdown and after you select it.

Status Backlog In Progress In Review Done Cancelled Backlog In Progress In Review Done Cancelled Loading... Backlog In Progress In Review Done Cancelled

###### Dropdown submenus

Dropdowns can nest now. The new `dropdown_submenu_trigger` opens a sibling menu through a `:submenu` slot, matched by id, and submenus can nest as deep as you need. Keyboard navigation, focus, and outside-click handling all work the way you'd expect from a nested menu.

Document actions Rename Duplicate Move to Share Delete Inbox Projects Archive Copy link Email Send to Slack Discord Telegram

###### Programmatic control for every overlay

Popover got server-side control in v2, and in v3 that spread to the whole family. Every overlay now has `open_*`, `close_*`, and `toggle_*` helpers: Dialog, Popover, Select, Autocomplete, Dropdown, Date Picker, Tags Input, and Tooltip. Each helper comes in three shapes, so you use the same function whether you're wiring a `phx-click`, driving state from the server, or chaining onto an existing JS pipeline.

```heex
# Bare %JS{} for phx-click
<.button phx-click={Fluxon.open_popover("filters")}>Filters</.button>

# From a LiveView event handler, straight on the socket
def handle_event("apply_filters", _, socket) do
  {:noreply, Fluxon.close_popover(socket, "filters")}
end

# Chained onto an existing JS command
JS.push("saved") |> Fluxon.close_popover("filters")
```

The Popover itself also picked up an `open` attribute so you can drive its state from an assign, plus `on_open` and `on_close` JS callbacks that run after the enter and leave animations. Those same callbacks now live on Select, Autocomplete, Dropdown, and Tooltip too.

##### Theme refinements

The theme tokens got a solid round of tuning. Borders are calmer and more consistent across Button, Badge, and Alert. The semantic colors (primary, info, success, warning, danger) were redone with raw OKLCH values for better contrast, and disabled form controls now use the same opacity everywhere.

Dark mode got the most work this release, mostly around depth. When panels stack, a dropdown inside a modal, a popover inside a sheet, a listbox over a dark page, they used to land on nearly the same flat gray and blur together. v3 fixes that with a new system: every panel sits on an elevation ladder, and each layer you stack sits one visible step lighter than the one beneath it. It's automatic, nothing to set up, and the borders and edges got softer along the way.

Every built-in overlay rides the ladder now, and you can add the `surface` utility to put your own panels on it too. It shows the most when panels nest, like a select opened inside a modal:

Before, the listbox blends into the modal Move file to Projects Inbox Projects Archive After, the listbox lifts above it Move file to Projects Inbox Projects Archive

That's the bigger stuff. There's more I didn't give its own section: textarea `autogrow`, an `allow_deselect` option on Calendar and Date Picker, `close="auto"` on the range picker, disabled options in `<.select>` and `<.autocomplete>`, three new equalizer-style loading variants, smoother animations all around, and a bunch of bug fixes across the components.

The [full changelog](https://docs.fluxonui.com/changelog.html) has the complete list, including the deprecations and breaking changes you'll want to know about before upgrading.

## v2.0.0

Source: https://fluxonui.com/whats-new/v2-0-0

[What's new](https://fluxonui.com/whats-new)

  Aug 19, 2025  ·  v2.0.0

### Semantic theming system

A token-based theming architecture, standardized component variants, and new grouping components.

  Aug 19th, 2025    v2.0.0

#### Fluxon 2.0 is here!

Fluxon v2.0 introduces a comprehensive theming system built on semantic colors and design tokens. This release replaces hardcoded color values with a token-based architecture that adapts to light and dark modes, brings consistency across all components, and adds new grouping components.

The biggest change is how colors work. Instead of using specific Tailwind color classes throughout your codebase, components now reference semantic tokens that you control through CSS variables. This makes theming straightforward and maintainable.

##### How the Theming System Works

Fluxon components now use semantic color tokens (`text-primary`, `text-success`, `bg-accent`, etc.) instead of specific Tailwind colors (`text-blue-500`, `bg-red-600`, etc.). This means components use meaningful names that convey purpose rather than appearance.

The theming system requires adding a theme import to your `app.css` file alongside the existing Fluxon source:

```css
@import "tailwindcss" source(none);
@source "../css";
@source "../js";
@source "../../lib/my_app_web";
@source "../../deps/fluxon/**/*.*ex";
@import "../../deps/fluxon/priv/static/theme";
```

This theme file contains all the CSS custom properties that define colors, backgrounds, borders, and other design tokens. You can override any of these variables to customize your theme:

```css
:root {
  /* Override primary color */
  --primary: #8b5cf6;

  /* Customize backgrounds */
  --background-base: #fafafa;

  /* Adjust semantic colors */
  --success: #10b981;
  --danger: #ef4444;
}
```

The system leverages TailwindCSS 4's theme variables to provide these semantic tokens. Every Fluxon component automatically adapts to your custom theme variables.

Try the interactive demo below to see how different theme configurations affect components:

--primary: Blue Purple Teal --foreground: Neutral Warm Cool --background-base: White Cream Sky --surface: Same Subtle Tinted --border-base: Soft Medium Strong --radius-base: None Small Large --shadow-base: None Subtle Brutal Share this project Manage who has access to this project. Profile Settings Notifications Link to project This link will be used to access the project. Invite team members Requires a valid email address. foobar foobar@acmeinc.com Editor Viwer Editor Remove Copy link Cancel Save

##### Standardized Component APIs

All components have been updated to follow consistent patterns. Every interactive component now supports the same variant system and sizing scale.

**Variants:** Components share six variants - `solid`, `soft`, `surface`, `outline`, `dashed`, and `ghost`. Each variant works with all five semantic colors: `primary`, `info`, `success`, `warning`, and `danger`.

**Sizes:** The sizing system has been unified across all components. Whether you're using a button, input, badge, or any other component, you get the same size options: `xs`, `sm`, `md` (default), `lg`, and `xl`.

##### New Components

This release introduces two new grouping components that help organize related UI elements.

###### Button Groups

The `button_group` component visually connects related buttons into a single unit. This is particularly useful for toolbars, text formatting controls, and multi-action interfaces.

###### Input Groups

Similar to button groups, the `input_group` component combines multiple inputs into a cohesive unit. This works well for credit card forms, dimension inputs, or any scenario where multiple inputs are logically related.

    cm

 x

    cm

 x

    cm

##### Component Enhancements

###### Icon Button Sizes

Buttons now include dedicated icon sizes (`icon-xs`, `icon-sm`, `icon-md`, `icon-lg`, `icon-xl`) that create perfectly square buttons with centered icons. These eliminate the need for manual padding adjustments when creating icon-only buttons.

###### Programmatic Popover Control

Popovers can now be controlled programmatically using `Fluxon.open_popover/1` and `Fluxon.close_popover/1`. This enables building complex workflows like multi-step onboarding, guided tours, or chained interactions without relying on hover or click triggers.

 Step 1 of 4

##### Welcome to Fluxon!

Let's get you set up with the perfect configuration for your project.

 Step 2 of 4

##### Project Type

What kind of application are you building?

 Step 3 of 4

##### Choose Your Theme

Select a theme that matches your brand

 Step 4 of 4

##### You're All Set!

Review your configuration and get started

 Setup Type: Quick Start

 Project Type: Web App

 Theme: Modern Light

###### Form Component Improvements

All form components now support the `form` attribute, allowing inputs to be associated with forms anywhere in the document. Components also support multiple affix slots (`inner_prefix`, `inner_suffix`, `outer_prefix`, `outer_suffix`) for adding icons, labels, or actions to inputs.

Check the [migration guide](https://docs.fluxonui.com/v2-0.html) for detailed upgrade instructions and the [full changelog](https://docs.fluxonui.com/changelog.html) for a complete list of changes. Learn more about the [semantic color system](https://fluxonui.com/getting-started/colors) and [theming guide](https://fluxonui.com/getting-started/themes).

## v1.1.0

Source: https://fluxonui.com/whats-new/v1-1-0

[What's new](https://fluxonui.com/whats-new)

  Apr 14, 2025  ·  v1.1.0

### TailwindCSS 4 and Phoenix 1.8 support

Full compatibility with TailwindCSS 4 and Phoenix 1.8, plus refined conflict resolution and new dashboard templates.

  Apr 14th, 2025    v1.1.0

#### TailwindCSS 4 and Phoenix 1.8 Support

Excited to announce Fluxon v1.1! This release brings full compatibility with TailwindCSS 4 and Phoenix 1.8, along with updated installation instructions and improved ways to handle component conflicts. Plus, there are some cool new dashboards to check out.

##### TailwindCSS 4 and Phoenix 1.8 Support

All Fluxon components have been revised and updated to work seamlessly with TailwindCSS 4, which comes bundled with Phoenix 1.8. This means you can use Fluxon in your latest Phoenix projects without compatibility worries or extra configuration steps.

While this update primarily focuses on TailwindCSS 4 compatibility, it works perfectly with Phoenix 1.7 as well, provided you've updated to TailwindCSS 4. The key requirement is TailwindCSS 4, not necessarily Phoenix 1.8.

##### Updated Installation Process

TailwindCSS 4 changed how it processes classes, so the installation process has changed too. Instead of configuring `tailwind.config.js`, you'll now add Fluxon to your `app.css` file using the new `@source` directive:

```css
@import "tailwindcss" source(none);
@source "../css";
@source "../js";
@source "../../lib/phx_app_web";
@source "../../deps/fluxon/**/*.*ex";
```

This approach aligns with TailwindCSS 4's source file detection and ensures all Fluxon component classes are properly processed. For complete setup instructions, check out the [installation guide](https://fluxonui.com/getting-started/installation).

##### Improved Component Conflict Resolution

The `skip_conflicts: true` option when importing Fluxon has been deprecated. Now you can use the more explicit `only` and `except` options for better control over component imports:

```elixir
# Import all Fluxon components except those that conflict with CoreComponents
use Fluxon, except: [:button, :error, :input, :table]

# Or import only specific Fluxon components
use Fluxon, only: [:dropdown, :modal, :sheet]
```

This gives you precise control over which components you want to use and helps avoid conflicts with Phoenix's CoreComponents more effectively.

##### New Dashboard Templates

This release also includes two new dashboard layouts that showcase Fluxon components working together. These templates provide an excellent starting point for new projects and demonstrate how to combine various Fluxon elements into cohesive, functional interfaces.

## v1.0.21

Source: https://fluxonui.com/whats-new/v1-0-21

[What's new](https://fluxonui.com/whats-new)

  Mar 6, 2025  ·  v1.0.21

### Date picker, autocomplete, and docs

New autocomplete and date picker components alongside a major documentation overhaul.

  Mar 7th, 2025    v1.0.21

#### Date Picker, Autocomplete, and Documentation

After months of work, I'm excited to release the biggest Fluxon UI update since the initial release. This version introduces two major new components: **Date Picker** and **Autocomplete**, along with **documentation for all components**.

##### Date Picker Component

By far the most complex component in the Fluxon UI catalog, and I dare there will be another more complex than that in the future.

Although it's the same component under the hood, the Date Picker component comes in three variations:

- **[Date Picker](https://fluxonui.com/components/date-picker):** For selecting single and multiple dates
- **[Date Time Picker](https://fluxonui.com/components/date-time-picker):** For selecting single date and time
- **[Date Range Picker](https://fluxonui.com/components/date-range-picker):** For selecting date ranges

The biggest highlight here is that the component was built all from scratch. You read it right, that sounds crazy, but trying to use any existing datepicker library out there would eventually lead to similar or maybe even more work in the end, not to mention it would add a new dependency, bigger bundle size and more. Doing it from scratch allowed me to have full control over the component behavior, shape it to Fluxon UI's aesthetic and fully integrate it with Phoenix and LiveView.

In the end it resulted in a fully accessible and simple to use component:

```heex
<.date_picker
  field={f[:birth_date]}
  label="Birth Date"
  placeholder="Select your birth date"
/>
```

Check out the [Date Picker](https://fluxonui.com/components/date-picker), [Date Time Picker](https://fluxonui.com/components/date-time-picker) and [Date Range Picker](https://fluxonui.com/components/date-range-picker) component pages for more examples and information.

##### Autocomplete Component

The Autocomplete is the brother of the existing Select component. Both offer the same goal of selecting a value from a list, but they differ in the way they are used and the UX they provide.

Like the component name suggests, the Autocomplete component is built on top of an input field that is used to filter the options. One of the big features of the component is that it supports server-side (LiveView) filtering, which means it's a good choice if you are dealing with a large number of options.

```heex
<.autocomplete
  field={f[:user_id]}
  label="Select User"
  placeholder="Search users..."
  options={@users}
  on_search="search_users"
/>
```

Check out the [Autocomplete](https://fluxonui.com/components/autocomplete) component page for more examples and information.

##### Documentation

Looking back, not having proper documentation from the start was one of my biggest mistakes with Fluxon UI. Today, I'm happy to announce that the documentation is now available at [https://docs.fluxonui.com](https://docs.fluxonui.com).

Documentation is an ongoing effort. I'll continue to add more examples, improve existing content, and expand the API reference as Fluxon UI evolves.

## v1.0.16

Source: https://fluxonui.com/whats-new/v1-0-16

[What's new](https://fluxonui.com/whats-new)

  Jan 9, 2025  ·  v1.0.16

### Clearable select component

Added a clearable variant to the select component for optional values.

  Jan 9th, 2025    v1.0.16

#### Adding "clearable" to select component

This release introduces a new **clearable** feature for the Select component. It provides a way to clear the selected options (single and multiple) and improves the overall user experience.

This feature can be enabled by adding the `clearable` attribute to the select component:

```heex
<.select
  field={f[:country]}
  placeholder="Select a country"
  label="Country"
  options={[{"Germany", "de"}, {"Japan", "jp"}, {"Australia", "au"}]}
  clearable
/>
```

The clearable feature includes the following behaviors:

- **Clear Icon:** A "x" icon is displayed when there are selected options - clicking it clears all selections in both single and multiple select modes
- **Option Unselect:** Single option selects can now be unselected by clicking the selected option
- **Backspace Key:** Pressing backspace when the select is focused will clear all selections, similarly to clicking the clear icon

When unselecting a single option, an empty option (`<option value="">`) is selected under the hood, sending an empty string in the form data. This behavior matches how multiple select handles empty states by sending the (`[""]`) array.

Additionally, keyboard navigation has been improved. When opening the select using keyboard navigation, it will now start from the selected option instead of defaulting to the first or last position. This makes navigation more intuitive, especially with long option lists.

##### Bug Fixes

- **Fixed:** Stacked dialogs (sheet and modal) no longer lose their z-index reference when receiving LiveView patches

## v1.0.11

Source: https://fluxonui.com/whats-new/v1-0-11

[What's new](https://fluxonui.com/whats-new)

  Dec 22, 2024  ·  v1.0.11

### Improved modal and sheet

Refined modal and sheet components with better focus management and animations.

  Dec 22nd, 2024    v1.0.11

#### Improved Modal and Sheet Components

This release focuses on improving modal and sheet components along with fixing Safari-specific issues, with particular attention to focus management and interaction smoothness.

Key improvements in this release:

- **Enhanced:** Modal and sheet components now handle content overflow more gracefully with automatic scrolling, preventing screen overflow issues
- **Enhanced:** Opening modals and sheets no longer causes page shifting, regardless of the gutter stable setting
- **Enhanced:** Select component now shows a clear outline when focused or active, improving accessibility
- **Enhanced:** Focus management in modals and sheets now prioritizes elements with autofocus attributes
- **Fixed:** Date and time input fields now render correctly in Safari browsers
- **Fixed:** Focus trap behavior when modals or sheets contain no focusable elements

Check out the [modal docs →](https://fluxonui.com/components/modal) and [sheet docs →](https://fluxonui.com/components/sheet) for more details about these components.

## v1.0.10

Source: https://fluxonui.com/whats-new/v1-0-10

[What's new](https://fluxonui.com/whats-new)

  Dec 18, 2024  ·  v1.0.10

### Checkbox and radio card variants

New card-style variants for checkbox and radio inputs.

  Dec 18th, 2024    v1.0.10

#### Checkbox and Radio Card Variants

This release introduces card variants for Checkbox and Radio components, providing an alternative layout for selection controls. These variants maintain the same component API as their standard counterparts while offering enhanced visual presentation.

Email notifications Receive daily digest emails about your account activity Push notifications Get instant alerts right in your browser SMS alerts Receive important updates via text message Basic Plan $9/month Perfect for individuals and small projects Pro Plan $29/month Advanced features for growing teams Enterprise Custom pricing Custom solutions for large organizations

To use the card variant, simply add the `variant="card"` attribute to any of the following components:

```heex
<.checkbox variant="card">
<.checkbox_group variant="card">
<.radio_group variant="card">
```

By default, the card variants hide their input controls for a cleaner appearance. You can display these controls by setting the `control` attribute to either `"left"` or `"right"`, determining their position within the card.

The card variants support custom content through their respective slots (`<:checkbox>` and `<:radio>`), enabling various layout and styling possibilities. Here are two examples demonstrating custom implementations:

Tags Select the tags you want to apply to your project Modern Minimalist Vintage Retro Elegant Classic Contemporary Industrial Rustic Bohemian

The same customization options are available for radio buttons:

😡 Very Dissatisfied 😕 Dissatisfied 😐 Neutral 🙂 Satisfied 😍 Very Satisfied

I've also added a new comprehensive form layout example that showcases these new card variants in action: [Job Application form example →](https://fluxonui.com/templates/forms/job-application)

Also, check the [checkbox docs →](https://fluxonui.com/components/checkbox#card-variant) and the [radio docs →](https://fluxonui.com/components/radio#card-variant) for more details.

## v1.0.6

Source: https://fluxonui.com/whats-new/v1-0-6

[What's new](https://fluxonui.com/whats-new)

  Dec 12, 2024  ·  v1.0.6

### Enhanced select component

Expanded select component with new options and behaviors.

  Dec 12th, 2024    v1.0.6

#### Enhanced Select Component

The Select component is one of the most sophisticated components in the Fluxon UI library. Based on valuable user feedback, this release brings several meaningful improvements and fixes to enhance its functionality.

Here are the key updates to the Select component:

- **Enhanced:** Better handling of large option lists - the dropdown now automatically adjusts its height to fit the screen
- **Enhanced:** Search box remains fixed at the top while options scroll beneath it, improving search usability
- **Enhanced:** Smarter positioning - the dropdown now compresses up to 150px height when space is limited, rather than flipping to the top (see video below)
- **Fixed:** Error message now displays with consistent styling across form components
- **Fixed:** The `value` attribute now works correctly in combination with the `field` attribute
- **Fixed:** Selected values properly reset when options are updated
- **Fixed:** Outline styling in the native variant aligns with the design system

The video below demonstrates the improved select positioning when screen space is limited:

Additional improvements in this release include:

- Improved alignment between error messages and their icons
- Enhanced focus-trap behavior for nested dialogs
- Added a new `hide_close_button` option for both modal and sheet components

## v1.0.2

Source: https://fluxonui.com/whats-new/v1-0-2

[What's new](https://fluxonui.com/whats-new)

  Nov 22, 2024  ·  v1.0.2

### Popover

Introduced the popover component for contextual content overlays.

  Nov 22nd, 2024    v1.0.2

#### Popover

The Popover component is now available as part of our overlay components collection. It builds on the same principles as the Dropdown but serves a different purpose - while Dropdowns are specialized for navigation menus, Popovers expects any type of content.

Built with the same attention to detail as other Fluxon components, it includes automatic positioning, smooth transitions, and keyboard navigation.

 [Check the popover docs →](https://fluxonui.com/components/popover)

Other changes

- Fixed select component padding to match input components
- Fixed switch label click behavior
- Added custom placeholder text attribute for the searchable select component

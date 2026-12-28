# Fluxon setup

Snapshot of Fluxon v3.6.0. If the project has a different version, the code in `deps/fluxon` is the authority.

**Contents**

- Installation
- Troubleshooting
- Overview and Content Security Policy
- Error translation with Gettext
- Deploying to Fly.io

## Installation

Source: https://fluxonui.com/getting-started/installation

Set up Fluxon in your project.

#### Prerequisites

Before installing Fluxon, ensure you have the following prerequisites:

Phoenix v1.7 or later LiveView v1.0 or later Tailwind CSS v4 or later

#### Setting up your project

1. ### Add the Hex Repository

  Fluxon is available as a Hex package. Follow these steps to integrate it into your Phoenix project:

    1. Obtain the `FLUXON_KEY_FINGERPRINT` and `FLUXON_LICENSE_KEY` from your account dashboard.
    2. Add the repository using the following command:

      ```sh
      mix hex.repo add fluxon https://repo.fluxonui.com \
        --fetch-public-key $FLUXON_KEY_FINGERPRINT \
        --auth-key $FLUXON_LICENSE_KEY
      ```
2. ### Install Fluxon

  Once the repository is added, add Fluxon to your project dependencies:

  ```elixir
  {:fluxon, "~> 3.6.0", repo: :fluxon}
  ```

  Run `mix deps.get` to install the package.
3. ### Configure Your Project

  Several files need to be updated to fully integrate Fluxon into your project:

    1. Update the `lib/[app_name]_web.ex` file to include the Fluxon module.

      ```elixir
      defp html_helpers do
        quote do
          import Phoenix.HTML
          use Fluxon
          # ...
        end
      end
      ```
    2. Update `assets/css/app.css` to allow TailwindCSS to process the Fluxon component classes and import the Fluxon theme system.

      ```css
      @import "tailwindcss";
      @source "../css";
      @source "../js";
      @source "../../lib/myapp_web";
      @source "../../deps/fluxon/**/*.*ex";
      @import "../../deps/fluxon/priv/static/theme";
      ```
    3. Update the `assets/js/app.js` file to include the Fluxon hooks and the `onBeforeElUpdated` function.

      ```javascript
      import 'phoenix_html';
      import { Socket } from 'phoenix';
      import { LiveSocket } from 'phoenix_live_view';
      import { Hooks as FluxonHooks, DOM as FluxonDOM } from 'fluxon';
      const liveSocket = new LiveSocket("/live", Socket, {
        longPollFallbackMs: 2500,
        params: {_csrf_token: csrfToken},
        hooks: { ...FluxonHooks },
        dom: {
          onBeforeElUpdated(from, to) {
            FluxonDOM.onBeforeElUpdated(from, to);
          },
        },
      });
      ```

#### CoreComponents Conflicts

Some Fluxon components share names with Phoenix's CoreComponents, which results in function definition conflicts. This section explains how to handle these conflicts in different scenarios.

##### Using Only Fluxon Components

If you're starting a brand new Phoenix project and plan to use only Fluxon components, you can remove the conflicting functions from the CoreComponents module:

```elixir
def button(assigns)
def error(assigns)
def input(assigns)
def table(assigns)
```

##### Mixing Components

If you are already using CoreComponents in your project, you have two options to import Fluxon components while avoiding conflicts:

You can use the `except` option to import all Fluxon components except those that conflict with CoreComponents:

```elixir
defp html_helpers do
  quote do
    import Phoenix.HTML
    use Fluxon, except: [:button, :error, :input, :table]
    # ...
  end
end
```

Or use the `only` option to import just the specific Fluxon components you need:

```elixir
defp html_helpers do
  quote do
    import Phoenix.HTML
    use Fluxon, only: [:dropdown, :modal, :sheet]
    # ...
  end
end
```

##### Direct Access

When you need to use a Fluxon component that conflicts with CoreComponents, you can access it directly through the `Fluxon.Components` module:

```heex
<Fluxon.Components.Input.input name="full_name" />
<Fluxon.Components.Button.button variant="solid">
  Click me
</Fluxon.Components.Button.button>
```

#### DaisyUI Compatibility

Starting with Phoenix 1.8, DaisyUI will be included by default. This addition won't affect Fluxon's functionality - you can continue using Fluxon components as before, even with DaisyUI installed.

While it's technically possible to use both libraries simultaneously, they follow different design principles and philosophies. Fluxon maintains its own design system and component library, independent of DaisyUI.

## Troubleshooting

Source: https://fluxonui.com/getting-started/installation/troubleshooting

Common issues and how to resolve them.

#### Enforcing light or dark mode

By default, TailwindCSS determines the color scheme based on the system's `prefers-color-scheme` setting. As a result, Fluxon components automatically switch between light and dark styles based on your system preferences.

However, you may want to enforce a specific color scheme regardless of system settings. To achieve this, you first need to configure TailwindCSS to use the `selector` strategy for dark mode implementation:

```css
@custom-variant dark (&:where(.dark, .dark *));
```

Or if you're using TailwindCSS v3.4 or later, you can use the `darkMode` option in the TailwindCSS config:

```javascript
module.exports = {
  darkMode: "selector",
};
```

With this configuration, dark styles will only be applied when a `dark` class is present in the HTML element. This gives you full control over the color scheme:

- **To enforce light mode:** simply use the configuration above without adding any classes
- **To enforce dark mode:** use the configuration above and add the `dark` class to your HTML element (`<html class="dark">`)

Note that new Phoenix applications set the `bg-white` class on the `<body>` tag by default. This can interfere with dark mode of the Fluxon components, especially if your system preferences are set to dark mode. To resolve this, you can either add a `dark:bg-zinc-900` class (or similar dark background color), or use the strategy above to enforce light mode.

#### Duplicated input outlines

If you notice that Fluxon input components have double outlines, this is likely caused by the `require("@tailwindcss/forms")` TailwindCSS plugin.

Since Fluxon form elements are styled independently and don't rely on this plugin, having both will result in conflicting styles. To resolve this, simply remove it from your `tailwind.config.js` file.

```javascript
plugins: [
  require('@tailwindcss/forms'),
  // ...
]
```

#### JavaScript dependency import issues

If you encounter an error when importing the `fluxon` JavaScript dependency, it's likely related to your bundler configuration. Phoenix applications use ESBuild by default to bundle JavaScript assets.

Phoenix configures ESBuild to look for JavaScript dependencies in the `./deps` directory, where the Fluxon package is installed. Ensure your bundler configuration includes this path in its module resolution settings.

#### Antialiased text

For improved font rendering, consider adding the `antialiased` class to your `<body>` tag. While this is a subtle enhancement and ultimately a matter of preference, it can make text appear smoother and more polished across your application.

## Overview and Content Security Policy

Source: https://docs.fluxonui.com/overview.html

Fluxon UI is a component library for Phoenix LiveView that provides a collection of UI components designed specifically for building modern, responsive web applications. The library emphasizes four core principles:

- **♿ Accessible**: Components are built with accessibility at their core, featuring full keyboard navigation, focus management, and WAI-ARIA compliance.
- **✨ Consistent**: All components share a cohesive design language for a professional and unified interface.
- **🚀 Lightweight**: Built with minimal JavaScript overhead, optimized for Phoenix LiveView applications.

#### Components

Fluxon UI provides a comprehensive set of components organized into three main categories:

##### 🧱 Base Components

| Component | Description |
| --- | --- |
| [`Accordion`](Fluxon.Components.Accordion.html) | Vertically stacked interactive headings that reveal or hide associated content |
| [`Alert`](Fluxon.Components.Alert.html) | Display important messages and feedback to users |
| [`Badge`](Fluxon.Components.Badge.html) | Small status descriptors for UI elements |
| [`Button`](Fluxon.Components.Button.html) | Interactive button elements with various styles and states |
| [`Loading`](Fluxon.Components.Loading.html) | Loading indicators and spinners |
| [`Navlist`](Fluxon.Components.Navlist.html) | Vertical navigation component |
| [`ScrollArea`](Fluxon.Components.ScrollArea.html) | Themeable scrollbar wrapper for overflowing content |
| [`Separator`](Fluxon.Components.Separator.html) | Visual divider between content |
| [`Table`](Fluxon.Components.Table.html) | Data table with sorting and filtering capabilities |
| [`Tabs`](Fluxon.Components.Tabs.html) | Tabbed interface for organizing content |

##### 🔲 Overlay Components

| Component | Description |
| --- | --- |
| [`Dropdown`](Fluxon.Components.Dropdown.html) | Floating menu triggered by a button |
| [`Modal`](Fluxon.Components.Modal.html) | Dialog windows for important content and actions |
| [`Popover`](Fluxon.Components.Popover.html) | Floating content panels triggered by user interaction |
| [`Sheet`](Fluxon.Components.Sheet.html) | Slide-out panel from any edge of the screen |
| [`Toast`](Fluxon.Components.Toast.html) | Transient notifications driven from the server |
| [`Tooltip`](Fluxon.Components.Tooltip.html) | Short informative message that appears on hover |

##### 📝 Form Components

| Component | Description |
| --- | --- |
| [`Autocomplete`](Fluxon.Components.Autocomplete.html) | Text input with autocomplete suggestions |
| [`Calendar`](Fluxon.Components.Calendar.html) | Inline calendar for date and range selection |
| [`Checkbox`](Fluxon.Components.Checkbox.html) | Binary selection input |
| [`DatePicker`](Fluxon.Components.DatePicker.html) | Date selection with calendar interface |
| [`Form`](Fluxon.Components.Form.html) | Form wrapper with validation and submission handling |
| [`Input`](Fluxon.Components.Input.html) | Text input field with various types |
| [`NumberInput`](Fluxon.Components.NumberInput.html) | Numeric field with stepper buttons and locale-aware formatting |
| [`Radio`](Fluxon.Components.Radio.html) | Single selection from multiple options |
| [`Select`](Fluxon.Components.Select.html) | Dropdown selection input |
| [`Switch`](Fluxon.Components.Switch.html) | Toggle switch for binary options |
| [`TagsInput`](Fluxon.Components.TagsInput.html) | Multi-value input rendering each value as a dismissible tag |
| [`Textarea`](Fluxon.Components.Textarea.html) | Multi-line text input |

#### Installation

See the [Installation guide](https://fluxonui.com/getting-started/installation) for details on how to add and configure Fluxon to your application.

#### Content Security Policy

Fluxon components render no inline `style` attributes and no inline event handlers, so they work under a Content Security Policy whose `style-src` and `script-src` leave out `'unsafe-inline'`. There is nothing to configure.

Two components carry a per-instance number for CSS to use: the slider's positions and an autogrowing textarea's `max_rows`. They arrive as data attributes, which CSS reads with `attr()` in browsers that support it (Chrome, Edge and Firefox) and the component's JavaScript sets everywhere else. In Safari this means a slider places its thumbs, and an autogrowing textarea that starts out longer than `max_rows` takes its height limit, once JavaScript has loaded.

#### Button Cursor

Buttons show the arrow cursor and links show the hand, like in Tailwind CSS v4. If you'd rather have the hand on every button, add this to your `app.css`:

```css
@layer base {
  button:not(:disabled),
  [role="button"]:not(:disabled) {
    cursor: pointer;
  }
}
```

The [Button docs](Fluxon.Components.Button.html#module-cursor) explain what it covers and how to change a single button.

#### Error Translation

Fluxon UI provides built-in support for translating validation error messages. All form components automatically handle translation of Phoenix validation errors when configured.

See the [Gettext guide](gettext.html) for detailed setup instructions and examples.

## Error translation with Gettext

Source: https://docs.fluxonui.com/gettext.html

Fluxon UI can translate two kinds of text: the validation errors shown by form components, and the few texts the components bring themselves, like "Loading...". Both go through one translation function that you configure, using Gettext or your own logic.

#### Configuration

To enable translation, configure a translation function in your application config:

```elixir
# config/config.exs
config :fluxon, :translate_function, &MyAppWeb.CoreComponents.translate_error/1
```

#### Phoenix with Gettext

If you're using Phoenix with Gettext, the translation function is typically located in your `CoreComponents` module:

```elixir
# lib/my_app_web/components/core_components.ex
defmodule MyAppWeb.CoreComponents do
  def translate_error({msg, opts}) do
    if count = opts[:count] do
      Gettext.dngettext(MyAppWeb.Gettext, "errors", msg, msg, count, opts)
    else
      Gettext.dgettext(MyAppWeb.Gettext, "errors", msg, opts)
    end
  end
end
```

Then configure Fluxon to use it:

```elixir
# config/config.exs
config :fluxon, :translate_function, &MyAppWeb.CoreComponents.translate_error/1
```

That's it! All Fluxon form components will automatically use your configured translation function to translate validation error messages.

#### Component texts

Some components bring short texts of their own. Most are names that only screen readers read, like the one on a modal's close button. They are in English until you translate them, and they go through the same function as the errors.

| Text | Where |
| --- | --- |
| `Loading...` | Select, Autocomplete and Tags input, while a search runs |
| `Error occurred while searching. Please try again.` | The same three, when a search fails |
| `Clear selection` | The clear button of Select, Autocomplete and Tags input |
| `Clear input` | The clear button of Input |
| `Remove %{label}` | The remove button of each tag in Tags input |
| `List of options` | The list of Autocomplete |
| `Close modal` | The close button of Modal |
| `Close sheet` | The close button of Sheet |
| `Close notification` | The close button of a toast |
| `Notifications` | The area where toasts appear |
| `close` | The close button of Alert |
| `Tabs` | The list of tabs |

With the function above, add them to the `errors` domain of each language:

```
# priv/gettext/es/LC_MESSAGES/errors.po
msgid "Loading..."
msgstr "Cargando..."

msgid "Close modal"
msgstr "Cerrar ventana"

msgid "Remove %{label}"
msgstr "Quitar %{label}"
```

`mix gettext.extract` doesn't find these texts, since they aren't in your code. Add them to `priv/gettext/errors.pot` as well, so `mix gettext.merge` keeps them.

Your function always receives a `{message, bindings}` tuple, the same shape as a validation error. A text without a translation stays in English. If you wrote your own function, make sure it returns the messages it doesn't know as they are.

Two groups of texts work differently:

- Placeholders and empty messages, like `search_input_placeholder` and `no_results_text`, are attributes. Pass them already translated.
- Date picker, Calendar and Number input come with their own translations. Set their `locale` attribute.

## Deploying to Fly.io

Source: https://docs.fluxonui.com/fly.html

This guide explains how to configure your Fluxon application for deployment on Fly.io.

#### Dockerfile

Your Dockerfile needs to be configured to access the Fluxon repository during the build process. Add the following `RUN` command before your dependency installation:

```dockerfile
RUN --mount=type=secret,id=FLUXON_LICENSE_KEY \
    mix hex.repo add fluxon https://repo.fluxonui.com \
    --fetch-public-key "SHA256:zF8zWamOWgokeJdiIYgRl91ZBmQYnyXlxIOp3ralbos" \
    --auth-key "$(cat /run/secrets/FLUXON_LICENSE_KEY)"

# Your existing deps installation
RUN mix deps.get --only $MIX_ENV
```

#### Deployment

##### Local Deployment

For local deployments using `fly deploy`, you'll need to set up your license key as an environment variable:

```sh
# Set license key
export FLUXON_LICENSE_KEY="your-license-key"

# Deploy with the license key as a build secret
fly deploy --build-secret FLUXON_LICENSE_KEY=$FLUXON_LICENSE_KEY
```

##### GitHub Actions

To deploy using GitHub Actions, you'll need to configure your repository secrets and workflow:

1. Add `FLUXON_LICENSE_KEY` to your repository secrets at: `https://github.com/[user]/[repo]/settings/secrets/actions`
2. Configure your workflow (`.github/workflows/fly.yml`):

```yaml
name: Fly Deploy
on:
  push:
    branches:
      - main
jobs:
  deploy:
    name: Deploy app
    runs-on: ubuntu-latest
    concurrency: deploy-group
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: |
          flyctl deploy --remote-only \
            --build-secret FLUXON_LICENSE_KEY="${{ secrets.FLUXON_LICENSE_KEY }}"
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

###### Security Note

Never commit your Fluxon license key directly in your repository. Always use environment variables or secrets management.

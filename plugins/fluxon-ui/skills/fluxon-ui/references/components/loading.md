# Fluxon.Components.Loading

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

Components in this module: `<.loading>`.

**Contents**

- API
- Examples: loading

## API

Source: https://docs.fluxonui.com/Fluxon.Components.Loading.html

Provides `<.loading>` component for inline loading indicators built from animated SVG.

The loading component renders a single inline SVG sized and colored through Tailwind utilities on the standard `class` attribute. Each variant uses a CSS keyframe animation defined in the design system, so the indicator runs without JavaScript and remains in sync with the document's frame rate.

#### Usage

Render the indicator with no attributes for the default rotating ring at `size-5`:

```heex
<.loading />
```

Pick a variant that matches the context, then layer Tailwind utilities for size and color:

```heex
<.loading variant="dots-bounce" class="size-6 text-primary" />
```

#### Variants

Each variant draws a different shape and applies its own keyframe animation. The visual family (ring, dots, bars) sets the overall character, and the suffix describes the motion.

```heex
<.loading variant="ring" />
<.loading variant="ring-bg" />
<.loading variant="dots-bounce" />
<.loading variant="dots-fade" />
<.loading variant="dots-scale" />
<.loading variant="bars-fade" />
<.loading variant="bars-scale" />
<.loading variant="bars-scale-fade" />
```

| Variant | Shape | Motion | Use Case |
| --- | --- | --- | --- |
| `ring` | Open arc | Rotates | Default indicator for buttons and inline status |
| `ring-bg` | Open arc over full ring | Rotates over a faint track | Same as `ring` when the background needs more contrast |
| `dots-bounce` | Three horizontal dots | Bounce vertically in sequence | Casual or playful surfaces, chat or assistant interfaces |
| `dots-fade` | Three horizontal dots | Fade in and out in sequence | Subtle background tasks where motion should not draw the eye |
| `dots-scale` | Three horizontal dots | Scale in and out in sequence | Mid-emphasis indicator when the dots-fade pattern feels too quiet |
| `bars-fade` | Three wide bars | Fade in sequence | Processing indicators in dense layouts (tables, list rows) |
| `bars-scale` | Five thin bars | Scale vertically in sequence | Audio or media contexts where an equalizer reads as natural |
| `bars-scale-fade` | Three full-height bars | Combined scale and fade | High-emphasis loading states that need a richer rhythm |

#### Sizing

The default size is `size-5`. Override it by passing any Tailwind sizing utility through `class`; the SVG scales proportionally because every variant uses a `0 0 24 24` view box.

```heex
<.loading class="size-3" />
<.loading class="size-5" />
<.loading class="size-8" />
<.loading class="size-12" />
```

| Size class | Pixel size | Use Case |
| --- | --- | --- |
| `size-3` | 12 px | Inside compact badges or input affixes |
| `size-4` | 16 px | Inline with body text or button labels |
| `size-5` | 20 px | Default, suitable for most buttons and form rows |
| `size-6` | 24 px | Section-level loading regions |
| `size-8`+ | 32 px and up | Page-level loading states centered in empty regions |

#### Color

The indicator draws with `currentColor`, so any Tailwind `text-*` utility in `class` sets the visible color. The default tone is `text-foreground-soft`, which sits between primary text and muted text on both light and dark themes.

```heex
<.loading class="text-foreground" />
<.loading class="text-primary" />
<.loading class="text-success" />
<.loading class="text-danger" />
<.loading class="text-white" />
```

Inside a colored solid button, set the color to match the foreground of the surrounding surface so the indicator stays legible:

```heex
<.button variant="solid" color="primary" disabled>
  <.loading class="size-4 text-white" /> Saving
</.button>
```

#### Accessible name

By default the indicator is decorative: it renders with `aria-hidden` and carries no accessible name. This is the right choice when adjacent visible text already describes the pending task, for example a button that reads "Saving..." or a status row labeled "Syncing latest changes". The animation is redundant with that text, so hiding it keeps the output uncluttered.

When the indicator stands alone with no surrounding text, pass `label` so it renders as a status region with an accessible name:

```heex
<.loading label="Loading results" class="size-8" />
```

Use `label` for standalone, page-level, or overlay loaders. Omit it whenever a visible caption already communicates what is loading.

#### Examples

##### Loading button

Combine with [`Fluxon.Components.Button`](Fluxon.Components.Button.html) to show in-flight form submissions or async actions. Disabling the button while the request is pending prevents duplicate submits:

```heex
<.button type="submit" variant="solid" color="primary" disabled={@saving}>
  <.loading :if={@saving} class="size-4 text-white" />
  {if @saving, do: "Saving...", else: "Save changes"}
</.button>
```

##### Centered page loader

Use a larger size on a flex container to fill an empty region while data loads. Because no visible caption accompanies it, pass `label` to give the standalone loader a name:

```heex
<div class="flex min-h-[400px] items-center justify-center">
  <.loading variant="ring-bg" class="size-10" label="Loading" />
</div>
```

##### Overlay over an existing section

Stack the indicator above content that is being refreshed without unmounting the underlying markup:

```heex
<div class="relative">
  <div
    :if={@refreshing}
    class="absolute inset-0 flex items-center justify-center bg-background/70 backdrop-blur-sm"
  >
    <.loading class="size-6" />
  </div>
  <.table rows={@rows}>
    <!-- ... -->
  </.table>
</div>
```

##### Inline status next to a label

Pair with body text inside list rows or status panels:

```heex
<div class="flex items-center gap-2 text-sm text-foreground-soft">
  <.loading variant="dots-fade" class="size-4" />
  Syncing latest changes
</div>
```

##### Streamed LiveView state

Toggle the indicator off when the corresponding stream finishes loading on the server:

```heex
<div :if={@status == :loading} class="flex items-center gap-2">
  <.loading variant="bars-scale" class="size-5 text-primary" />
  <span>Crunching numbers</span>
</div>
```


#### Component reference

##### `<.loading>`

Renders an animated SVG loading indicator.

Use this component anywhere a task is in flight and the user is waiting for a result: inside buttons during form submission, in section overlays while data refreshes, or as a centered page-level placeholder. The variant chooses the visual treatment, while `class` controls size and color through standard Tailwind utilities.

#### Attributes

- `class` (`:any`) - Extra Tailwind classes appended to the rendered `<svg>` element. Use sizing utilities (`size-4`, `size-6`, ...) and text-color utilities (`text-primary`, `text-white`, ...) to override the defaults. Without overrides the SVG renders at `size-5` with the `text-foreground-soft` color token.
  Defaults to `nil`.
- `label` (`:string`) - Sets an accessible name for the indicator and renders it as a status region. Provide a label for standalone loaders, page-level placeholders, or overlays where no adjacent visible text describes the pending task. When omitted (the default), the indicator renders as decorative with `aria-hidden`, which is the right choice when nearby text already communicates what is loading. Defaults to `nil`.
  Defaults to `nil`.
- `variant` (`:string`) - The visual style of the indicator. Defaults to `"ring"`.
    - `ring`: rotating open arc. Default, suitable for most inline loading states.
    - `ring-bg`: rotating arc layered over a faint full ring. Use when the indicator sits on a busy or low-contrast background and the open ring needs a track behind it.
    - `dots-bounce`: three horizontal dots that bounce vertically in sequence. Use on casual or conversational surfaces where the playful motion fits the tone.
    - `dots-fade`: three horizontal dots that fade in and out in sequence. Use for passive background tasks where the indicator should not draw the eye.
    - `dots-scale`: three horizontal dots that grow and shrink in sequence. Use as a mid-emphasis alternative to `dots-fade` when the indicator should feel more present.
    - `bars-fade`: three wide bars that fade in sequence. Use as a compact processing indicator inside dense layouts like tables or list rows.
    - `bars-scale`: five thin bars that scale vertically in sequence. Use in audio, recording, or media playback contexts where an equalizer pattern reads as natural.
    - `bars-scale-fade`: three full-height bars that scale and fade together. Use when the loading state is the focal point of the surface and needs a richer rhythm.
  Defaults to `"ring"`. Must be one of `"ring"`, `"ring-bg"`, `"dots-bounce"`, `"dots-fade"`, `"dots-scale"`, `"bars-fade"`, `"bars-scale"`, or `"bars-scale-fade"`.

## Examples: loading

Source: https://fluxonui.com/components/loading

Animated indicator for in-flight tasks, with ring, dot, and bar variants.

#### Basic

```heex
<.loading />
```

#### Variants

Each variant draws a different shape and uses its own keyframe animation. Rings work as general spinners, dots fit casual or passive contexts, bars suit processing or media.

```heex
<.loading variant="ring" />
<.loading variant="ring-bg" />
<.loading variant="dots-bounce" />
<.loading variant="dots-fade" />
<.loading variant="dots-scale" />
<.loading variant="bars-fade" />
<.loading variant="bars-scale" />
<.loading variant="bars-scale-fade" />
```

#### Sizes

The SVG scales proportionally with any Tailwind sizing utility on `class`.

```heex
<.loading class="size-3" />
<.loading class="size-5" />
<.loading class="size-8" />
<.loading class="size-12" />
```

#### Colors

The indicator paints with `currentColor`, so any `text-*` utility sets the visible color.

```heex
<.loading class="size-6 text-foreground" />
<.loading class="size-6 text-primary" />
<.loading class="size-6 text-success" />
<.loading class="size-6 text-warning" />
<.loading class="size-6 text-danger" />
```

#### Inside a button

Pair with `<.button>` and a disabled flag to reflect in-flight submissions and prevent duplicate sends.

```heex
<.button variant="solid" color="primary" disabled>
  <.loading class="size-4 text-white" /> Saving
</.button>

<.button variant="outline" disabled>
  <.loading variant="dots-fade" class="size-4" /> Loading
</.button>
```

#### Click-driven transitions

Toggle `data-loading` with `JS.toggle_attribute/1`, then drive the swap entirely in CSS with Tailwind's `in-data-loading:` variant. Click each button to play the animation.

```heex
<.button
  variant="solid"
  color="primary"
  class="overflow-hidden relative"
  phx-click={JS.toggle_attribute({"data-loading", "true"})}
>
  <span class="block transition-transform duration-300 in-data-loading:translate-y-[200%]">
    Save changes
  </span>
  <.loading class="absolute left-1/2 top-1/2 size-4 -translate-x-1/2 -translate-y-1/2 text-white opacity-0 transition-opacity duration-300 in-data-loading:opacity-100" />
</.button>

<.button
  variant="outline"
  class="relative"
  phx-click={JS.toggle_attribute({"data-loading", "true"})}
>
  <span class="transition-opacity duration-200 in-data-loading:opacity-0">
    Submit
  </span>
  <.loading
    variant="dots-fade"
    class="absolute left-1/2 top-1/2 size-4 -translate-x-1/2 -translate-y-1/2 opacity-0 transition-opacity duration-300 in-data-loading:opacity-100"
  />
</.button>

<.button
  variant="soft"
  color="info"
  class="relative"
  phx-click={JS.toggle_attribute({"data-loading", "true"})}
>
  <span class="transition duration-300 in-data-loading:scale-0">
    Subscribe
  </span>
  <.loading
    variant="ring-bg"
    class="absolute left-1/2 top-1/2 size-4 -translate-x-1/2 -translate-y-1/2 scale-0 transition duration-300 in-data-loading:scale-100"
  />
</.button>
```

#### Inline status

```heex
<div class="flex items-center gap-2 text-sm text-foreground-soft">
  <.loading variant="dots-fade" class="size-4" /> Syncing latest changes
</div>
```

#### Loading overlay

While a server-side `handle_event` is in flight, Phoenix adds a `phx-click-loading` class to the source element. Tailwind's `group-has-*` variant on the wrapper picks that up to fade in an overlay, with no client state and no JS. Click **Refresh now** to see it live.

```heex
<div class="group relative ...">
  <%!-- card content --%>
  <.button phx-click="refresh_report" variant="solid" color="primary">
    Refresh now
  </.button>

  <div class="pointer-events-none absolute inset-0 flex items-center justify-center gap-3 bg-background/80 opacity-0 backdrop-blur-sm transition-opacity duration-200 group-has-[.phx-click-loading]:pointer-events-auto group-has-[.phx-click-loading]:opacity-100">
    <.loading variant="ring-bg" class="size-6 text-primary" />
    <span class="text-sm font-medium text-foreground">Refreshing</span>
  </div>
</div>
```

```elixir
def handle_event("refresh_report", _params, socket) do
  # Refresh the report; the overlay stays visible until this returns
  {:noreply, socket}
end
```

#### Chat typing indicator

`dots-bounce` reads as conversational. Pair it with a label inside chat or assistant surfaces.

```heex
<div class="inline-flex items-center gap-2 rounded-full bg-background-soft px-3 py-1.5 text-sm text-foreground-soft">
  <.loading variant="dots-bounce" class="size-4 text-primary" /> Assistant is typing
</div>
```

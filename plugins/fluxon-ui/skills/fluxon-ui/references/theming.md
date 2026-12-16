# Fluxon theming

Snapshot of Fluxon v3.5.1. If the project has a different version, the code in `deps/fluxon` is the authority.

**Contents**

- Colors and semantic tokens
- Themes
- Customizing components

## Colors and semantic tokens

Source: https://fluxonui.com/getting-started/colors

Learn how Fluxon UI's semantic color system works.

Starting with Fluxon v2, Fluxon UI uses semantic design tokens instead of hardcoded color values for consistent, maintainable theming across all components. This replaces all the specific color classes used in v1.

#### Tailwind Utilities

Fluxon extends Tailwind CSS with custom utility classes that use semantic color tokens. Instead of using specific color values like `bg-blue-500`, you'll use semantic utilities that describe the purpose of the color, such as `bg-primary` for primary actions, `text-foreground` for main text, or `bg-surface` for card backgrounds.

These utilities work just like regular Tailwind classes but reference semantic CSS variables instead of fixed colors. This means the actual color values automatically adapt based on the current theme.

#### How It Works

When you use a semantic utility class like `bg-primary`, Tailwind generates CSS that references a CSS variable:

```css
.bg-primary {
  background-color: var(--primary);
}

.text-foreground {
  color: var(--foreground);
}
```

These CSS variables are defined by default in Fluxon's `theme.css` file (imported during [installation](https://fluxonui.com/getting-started/installation)) but can be customized to match your brand colors. The actual color values can change based on the active theme.

```css
:root {
  /* Semantic tokens reference actual color values */
  --primary: var(--color-blue-500);
  --foreground: var(--color-zinc-700);
  --background-base: var(--color-white);
  --surface: var(--color-zinc-50);
  --border-base: var(--color-zinc-200);
}
```

Components then use these semantic tokens through Tailwind classes:

```heex
<!-- Primary button using semantic colors -->
<button class="bg-primary text-foreground-primary hover:opacity-90">
  Click me
</button>

<!-- Card with semantic surface and border colors -->
<div class="bg-surface border border-base rounded-base">
  <h3 class="text-foreground">Card Title</h3>
  <p class="text-foreground-soft">Card description text</p>
</div>

<!-- Alert using semantic danger colors -->
<div class="bg-danger-soft text-danger border border-danger">
  Error message here
</div>
```

#### Color Tokens Reference

Below is the complete list of semantic color tokens available in Fluxon UI.

| Token | Tailwind Class |
| --- | --- |
| Brand |  |
| --primary Primary brand color used in call-to-action buttons, active navigation, links, selected items, and key interactive elements. | bg-primary text-primary border-primary |
| --primary-soft Soft variant of the primary color for subtle highlights, badges, and gentle emphasis backgrounds. | bg-primary-soft text-primary-soft border-primary-soft |
| Content |  |
| --foreground Primary text color for headings, body text, and main content. Highest contrast for optimal readability. | text-foreground |
| --foreground-soft Slightly muted text color for secondary content, captions, and supporting text. | text-foreground-soft |
| --foreground-softer More muted text color for placeholder text, form labels, and tertiary content. | text-foreground-softer |
| --foreground-softest Most muted text color for disabled states, subtle hints, and background text. | text-foreground-softest |
| --foreground-primary Text color designed for use on primary colored backgrounds, ensuring proper contrast. | text-foreground-primary |
| Background |  |
| --background-base Main application background color for page layout, content areas, and foundation layer. | bg-base |
| --background-sunken Recessed well that sits just below the page in dark mode. Used for segmented tracks, inset regions, and grouped control backgrounds. | bg-sunken |
| --background-control Raised control fill that sits one step above the page in dark mode, so inputs, outline buttons, and key caps read as lifted. | bg-control |
| --surface Surface background color for cards, panels, modal dialogs, and elevated components above the base layer. | bg-surface |
| --background-input Background color for form inputs, text areas, select fields, and interactive form elements in default state. | bg-input |
| --background-input-disabled Background color for disabled form inputs, read-only fields, and inactive form elements. | bg-input-disabled |
| --background-switch Background color for the unchecked track of switch and toggle controls. | bg-switch |
| --background-tooltip Background color for tooltips and small floating informational labels. | bg-tooltip |
| Border |  |
| --border-base Primary border color for form inputs, cards, table borders, dividers, and UI elements needing clear boundaries. | border-base |
| --border-subtle Subtle border color for inner dividers, gentle separators, and elements that need quiet visual separation. | border-subtle |
| --border-input Specific border color for form inputs, text fields, and interactive form elements. | border-input |
| Semantic Colors |  |
| --danger Danger color for error states, destructive actions, delete buttons, form validation errors, and critical alerts. | bg-danger text-danger |
| --danger-soft Soft variant of the danger color for subtle error backgrounds and highlights. | bg-danger-soft text-danger-soft |
| --danger-foreground Text color designed for use on danger colored backgrounds, ensuring readability. | text-foreground-danger |
| --danger-soft-foreground Text color designed for use on danger-soft backgrounds, ensuring proper contrast and readability. | text-foreground-danger-soft |
| --danger-border Border color for invalid form inputs, error containers, and elements in error states. | border-danger |
| --success Success color for completed actions, valid form states, success notifications, and positive feedback indicators. | bg-success text-success |
| --success-soft Soft variant of the success color for subtle success backgrounds and highlights. | bg-success-soft text-success-soft |
| --success-foreground Text color designed for use on success colored backgrounds, ensuring readability. | text-foreground-success |
| --success-soft-foreground Text color designed for use on success-soft backgrounds, ensuring proper contrast and readability. | text-foreground-success-soft |
| --success-border Border color for valid form inputs, success containers, and elements in successful states. | border-success |
| --warning Warning color for caution states, pending actions, form validation warnings, and alerts requiring attention. | bg-warning text-warning |
| --warning-soft Soft variant of the warning color for subtle warning backgrounds and highlights. | bg-warning-soft text-warning-soft |
| --warning-foreground Text color designed for use on warning colored backgrounds, ensuring readability. | text-foreground-warning |
| --warning-soft-foreground Text color designed for use on warning-soft backgrounds, ensuring proper contrast and readability. | text-foreground-warning-soft |
| --warning-border Border color for warning form inputs, caution containers, and elements in warning states. | border-warning |
| --info Info color for informational messages, help text, neutral notifications, and general information indicators. | bg-info text-info |
| --info-soft Soft variant of the info color for subtle informational backgrounds and highlights. | bg-info-soft text-info-soft |
| --info-foreground Text color designed for use on info colored backgrounds, ensuring readability. | text-foreground-info |
| --info-soft-foreground Text color designed for use on info-soft backgrounds, ensuring proper contrast and readability. | text-foreground-info-soft |
| --info-border Border color for informational containers, help sections, and elements in informational states. | border-info |
| Focus States |  |
| --focus Primary focus outline color for interactive elements. Border uses this color directly, ring uses a semi-transparent version for the glow effect. | border-focus ring-focus |
| --focus-danger Danger state focus outline color for error states and invalid form inputs. Provides visual feedback when dangerous actions are focused. | border-focus-danger ring-focus-danger |
| Layout |  |
| --radius-base Base border radius used consistently across buttons, cards, inputs, and UI components to maintain visual harmony. | rounded-base |
| --radius-badge Border radius used for badges and other small pill-shaped elements that need a tighter corner curve than the base radius. | rounded-badge |
| --shadow-base Base shadow for cards, dropdowns, modals, and elevated components to create subtle depth and visual hierarchy. | shadow-base |

For information on theme switching, dark mode, and creating custom themes, see the [Themes guide](https://fluxonui.com/getting-started/themes).

## Themes

Source: https://fluxonui.com/getting-started/themes

Learn how to control themes and create custom color schemes.

Fluxon UI supports automatic light/dark mode detection, manual theme control, and custom theme creation. All themes use the same [semantic color tokens](https://fluxonui.com/getting-started/colors) for consistency.

#### Automatic Theme Detection

By default, Fluxon UI automatically detects and follows the user's system theme preference. This works through CSS `color-scheme` and `light-dark()` functions.

```css
:root {
  color-scheme: light dark;

  /* Automatically switches based on system preference */
  --primary: light-dark(var(--color-zinc-900), var(--color-white));
  --background-base: light-dark(var(--color-white), var(--color-zinc-900));
}
```

This automatic behavior requires no JavaScript and works out of the box.

#### Manual Theme Control

For applications that need explicit theme control, you can use the `data-theme` attribute to override automatic detection.

```
[data-theme='light'] {
  color-scheme: light;
}

[data-theme='dark'] {
  color-scheme: dark;
}
```

Control the theme by setting the attribute on the HTML element:

```heex
<!-- Force light theme -->
<html data-theme="light">

<!-- Force dark theme -->
<html data-theme="dark">
```

#### Forcing Specific Themes

To completely disable automatic theme switching and always use a specific theme, set the `color-scheme` property on `:root`:

```css
/* Always use light theme, ignore system preference */
:root {
  color-scheme: light;
}

/* Always use dark theme, ignore system preference */
:root {
  color-scheme: dark;
}
```

#### Creating Custom Themes

Create entirely new themes by defining all semantic tokens with the `data-theme` selector. Custom themes override the default light/dark behavior.

```css
[data-theme='pastel'] {
  color-scheme: light;

  /* Brand */
  --primary: oklch(0.66 0.14 290); /* Soft lavender */
  --primary-soft: color-mix(in oklab, var(--primary) 12%, var(--background-base) 88%);

  /* Foreground */
  --foreground: oklch(0.38 0.06 290); /* Dusty purple */
  --foreground-soft: oklch(0.50 0.05 290); /* Muted purple */
  --foreground-softer: oklch(0.62 0.04 290); /* Soft purple */
  --foreground-softest: oklch(0.76 0.03 290); /* Pale purple */
  --foreground-primary: oklch(0.98 0.012 290); /* Cloud white */

  /* Backgrounds */
  --background-base: oklch(0.985 0.008 300); /* Dreamy white */
  --surface: oklch(0.97 0.012 300); /* Silk surface */
  --background-sunken: oklch(0.95 0.016 300); /* Recessed mist */
  --background-control: oklch(0.98 0.010 300); /* Lifted control */
  --background-input: oklch(0.97 0.010 300);
  --background-input-disabled: oklch(0.93 0.014 300);
  --background-switch: oklch(0.86 0.028 300);
  --background-tooltip: var(--primary);

  /* Borders */
  --border-base: oklch(0.85 0.028 300); /* Gentle border */
  --border-subtle: oklch(0.91 0.018 300);
  --border-input: oklch(0.81 0.038 300);

  /* Danger */
  --danger: oklch(0.68 0.15 18); /* Soft rose */
  --danger-foreground: oklch(0.99 0.005 18);
  --danger-border: oklch(0.78 0.10 18);
  --danger-soft: color-mix(in oklab, var(--danger) 14%, var(--background-base) 86%);
  --danger-soft-foreground: oklch(0.44 0.17 18);

  /* Success */
  --success: oklch(0.72 0.13 158); /* Mint green */
  --success-foreground: oklch(0.99 0.005 158);
  --success-border: oklch(0.80 0.09 158);
  --success-soft: color-mix(in oklab, var(--success) 14%, var(--background-base) 86%);
  --success-soft-foreground: oklch(0.44 0.13 158);

  /* Warning */
  --warning: oklch(0.84 0.13 82); /* Butter yellow */
  --warning-foreground: oklch(0.34 0.08 82);
  --warning-border: oklch(0.80 0.14 82);
  --warning-soft: color-mix(in oklab, var(--warning) 16%, var(--background-base) 84%);
  --warning-soft-foreground: oklch(0.42 0.12 82);

  /* Info */
  --info: oklch(0.74 0.12 238); /* Sky blue */
  --info-foreground: oklch(0.99 0.005 238);
  --info-border: oklch(0.82 0.09 238);
  --info-soft: color-mix(in oklab, var(--info) 14%, var(--background-base) 86%);
  --info-soft-foreground: oklch(0.46 0.14 238);

  /* Focus */
  --focus: oklch(0.74 0.13 290);
  --focus-danger: oklch(0.70 0.16 18);

  /* Layout */
  --radius-base: var(--radius-sm);
  --radius-badge: var(--radius-md);
  --shadow-base: 0 2px 8px -1px oklch(0.66 0.14 290 / 0.10);
}
```

##### Applying Custom Themes

Use custom themes by setting the `data-theme` attribute:

```heex
<!-- Apply pastel theme -->
<html data-theme="pastel">

<!-- Apply cappuccino theme -->
<html data-theme="cappuccino">
```

#### Example Custom Themes

Apply some custom themes that will effectively demonstrate the theme system.

Default Light

Default Dark

Midnight

Forest

Pastel

Cappuccino

For detailed information about the semantic color system and token reference, see the [Colors guide](https://fluxonui.com/getting-started/colors).

## Customizing components

Source: https://fluxonui.com/getting-started/customizing

A guide to customizing Fluxon components.

Fluxon components come with a polished design out of the box, and most include different variants. However, these pre-designed options might not fully meet every project's specific design requirements. To address this, Fluxon components are built to be customizable, allowing developers to adapt them to their unique visual needs.

#### The Foundation: Tailwind CSS

Fluxon components are styled using [Tailwind CSS](https://tailwindcss.com/). This choice aligns with the Phoenix framework, which includes Tailwind CSS by default. Additionally, Tailwind CSS has become widely adopted within the Elixir community, making it a natural fit for Fluxon UI.

#### Customization Approach

Fluxon components can be customized using the `class` attribute. This attribute is accepted by most Fluxon components and allows for the application of additional Tailwind CSS classes to modify their appearance.

It's important to note that the classes passed through the `class` attribute do not replace the default classes. Instead, they compose on top of the existing classes. This approach allows developers to refine and extend the component's appearance rather than completely redefining it.

To better understand how this works, let's consider the button component:

```heex
<.button>Default button</.button>
```

Adding custom styles:

```heex
<.button class="font-bold">
  Bold button
</.button>
```

In this example, a `font-bold` class has been added to create a bold button variant. This new class works together with the default classes, refining the button's appearance.

For more complex customizations, multiple Tailwind classes can be combined:

```heex
<.button class={[
  "font-bold rounded-full px-10",
  "text-[#e65c00] border-[#e65c00]",
  "shadow-none shadow-orange-500/40",
  "border-2"
]}>
  Bold button
</.button>
```

This method provides detailed control over various aspects of the component's design, from typography to borders and shadows, while still building upon the component's base styles.

#### Handling Class Conflicts

When customizing Fluxon components, it's important to understand how the library handles potential class conflicts. The rule is straightforward: **custom classes provided via the class attribute will take precedence over the default component classes.**

```heex
<.badge>Default badge</.badge>

<.badge class="p-3">
  Default badge
</.badge>
```

In this example above, the badge component has a default padding class of `px-2 py-0.5`. When a custom class of `p-3` is provided, this new padding definition will completely replace the default padding.

This system ensures that you have the flexibility to customize components to your exact specifications while still benefiting from Fluxon's default styling where desired.

# Design Token Specification

Version: 0.1 | Date: 2026-02-22

---

## Overview

Design tokens are the single source of truth for every visual decision in Generative UX. They are defined in **W3C DTCG JSON format**, organized into **three tiers**, compiled to CSS custom properties and utility classes, and automatically produce a machine-readable **class allowlist** consumed by `UIConstraints.allowed_classes` and the Design Theme Validator Agent.

---

## Three-tier hierarchy

```
Tier 1 — Primitive
  Raw, context-free values: colors, spacing steps, radii, type scales.
  No semantic meaning. Never used directly in GenerativeComponent HTML.

        ↓  references

Tier 2 — Semantic
  Named roles: surface, text, border, action, feedback.
  Reference primitives. Vary per theme (light / dark).
  Generate surface-* / text-* / border-* utility classes.

        ↓  references

Tier 3 — Component
  Per-component design decisions: btn-*, input-*, card-*.
  Reference semantics. Generate component-scoped utility classes.
  Changes here affect only that component type.
```

An agent-generated `GenerativeComponent` HTML body MUST only use **Tier 2 + Tier 3 utility classes**. Raw primitive token names are never valid HTML class names.

---

## Folder structure

```
/design-system/
  tokens/
    primitive/
      color.json
      spacing.json
      radius.json
      typography.json
      elevation.json
      duration.json
    semantic/
      surface.json
      text.json
      border.json
      action.json
    component/
      button.json
      input.json
      card.json
    themes/
      light.json        ← semantic value overrides for light mode
      dark.json         ← semantic value overrides for dark mode
  build/
    style-dictionary.config.mjs
    plugins/
      allowlist.plugin.mjs   ← auto-generates allowlist.json
  dist/
    tokens.css          ← all CSS custom properties
    utilities.css       ← all generated utility classes
    allowlist.json      ← auto-generated class allowlist (consumed by Validator)
  themes/
    light.css           ← scoped theme overrides (.theme-light)
    dark.css            ← scoped theme overrides (.theme-dark)
```

---

## Format: W3C DTCG

Each token is an object with at minimum `$value` and `$type`. Tokens may carry `$description` for documentation. Cross-tier references use `{path.to.token}` syntax (resolved at build time by Style Dictionary).

```json
{
  "token-name": {
    "$value": "...",
    "$type": "color | dimension | fontWeight | duration | shadow | ...",
    "$description": "Optional doc string"
  }
}
```

---

## Tier 1 — Primitive tokens

### `tokens/primitive/color.json`

```json
{
  "color": {
    "gray": {
      "50": { "$value": "#f9fafb", "$type": "color" },
      "100": { "$value": "#f3f4f6", "$type": "color" },
      "200": { "$value": "#e5e7eb", "$type": "color" },
      "300": { "$value": "#d1d5db", "$type": "color" },
      "400": { "$value": "#9ca3af", "$type": "color" },
      "500": { "$value": "#6b7280", "$type": "color" },
      "600": { "$value": "#4b5563", "$type": "color" },
      "700": { "$value": "#374151", "$type": "color" },
      "800": { "$value": "#1f2937", "$type": "color" },
      "900": { "$value": "#111827", "$type": "color" }
    },
    "blue": {
      "50": { "$value": "#eff6ff", "$type": "color" },
      "500": { "$value": "#3b82f6", "$type": "color" },
      "600": { "$value": "#2563eb", "$type": "color" },
      "700": { "$value": "#1d4ed8", "$type": "color" }
    },
    "green": {
      "50": { "$value": "#f0fdf4", "$type": "color" },
      "500": { "$value": "#22c55e", "$type": "color" },
      "600": { "$value": "#16a34a", "$type": "color" }
    },
    "red": {
      "50": { "$value": "#fef2f2", "$type": "color" },
      "500": { "$value": "#ef4444", "$type": "color" },
      "600": { "$value": "#dc2626", "$type": "color" }
    },
    "yellow": {
      "400": { "$value": "#facc15", "$type": "color" },
      "500": { "$value": "#eab308", "$type": "color" }
    },
    "white": { "$value": "#ffffff", "$type": "color" },
    "black": { "$value": "#000000", "$type": "color" }
  }
}
```

### `tokens/primitive/spacing.json`

```json
{
  "spacing": {
    "xs": { "$value": "4px", "$type": "dimension" },
    "sm": { "$value": "8px", "$type": "dimension" },
    "md": { "$value": "16px", "$type": "dimension" },
    "lg": { "$value": "24px", "$type": "dimension" },
    "xl": { "$value": "32px", "$type": "dimension" },
    "2xl": { "$value": "48px", "$type": "dimension" },
    "3xl": { "$value": "64px", "$type": "dimension" }
  }
}
```

### `tokens/primitive/radius.json`

```json
{
  "radius": {
    "sm": { "$value": "4px", "$type": "dimension" },
    "md": { "$value": "8px", "$type": "dimension" },
    "lg": { "$value": "16px", "$type": "dimension" },
    "xl": { "$value": "24px", "$type": "dimension" },
    "full": { "$value": "9999px", "$type": "dimension" }
  }
}
```

### `tokens/primitive/typography.json`

```json
{
  "font": {
    "size": {
      "xs": { "$value": "12px", "$type": "dimension" },
      "sm": { "$value": "14px", "$type": "dimension" },
      "md": { "$value": "16px", "$type": "dimension" },
      "lg": { "$value": "20px", "$type": "dimension" },
      "xl": { "$value": "24px", "$type": "dimension" },
      "2xl": { "$value": "32px", "$type": "dimension" }
    },
    "weight": {
      "normal": { "$value": "400", "$type": "fontWeight" },
      "medium": { "$value": "500", "$type": "fontWeight" },
      "semibold": { "$value": "600", "$type": "fontWeight" },
      "bold": { "$value": "700", "$type": "fontWeight" }
    },
    "line-height": {
      "tight": { "$value": "1.25", "$type": "number" },
      "normal": { "$value": "1.5", "$type": "number" },
      "relaxed": { "$value": "1.75", "$type": "number" }
    },
    "family": {
      "sans": {
        "$value": "Inter, system-ui, sans-serif",
        "$type": "fontFamily"
      },
      "mono": { "$value": "JetBrains Mono, monospace", "$type": "fontFamily" }
    }
  }
}
```

### `tokens/primitive/elevation.json`

```json
{
  "elevation": {
    "none": { "$value": "none", "$type": "shadow" },
    "sm": {
      "$value": "0 1px 2px rgba(0,0,0,0.08)",
      "$type": "shadow"
    },
    "md": {
      "$value": "0 4px 6px rgba(0,0,0,0.10), 0 1px 3px rgba(0,0,0,0.08)",
      "$type": "shadow"
    },
    "lg": {
      "$value": "0 10px 15px rgba(0,0,0,0.12), 0 4px 6px rgba(0,0,0,0.08)",
      "$type": "shadow"
    }
  }
}
```

### `tokens/primitive/duration.json`

```json
{
  "duration": {
    "instant": { "$value": "0ms", "$type": "duration" },
    "fast": { "$value": "100ms", "$type": "duration" },
    "normal": { "$value": "200ms", "$type": "duration" },
    "slow": { "$value": "400ms", "$type": "duration" }
  }
}
```

---

## Tier 2 — Semantic tokens

Semantic tokens reference primitives using `{color.gray.50}` syntax. They are the values that **change between themes**.

### `tokens/semantic/surface.json`

```json
{
  "surface": {
    "primary": {
      "$value": "{color.gray.50}",
      "$type": "color",
      "$description": "Main screen/page background"
    },
    "secondary": {
      "$value": "{color.gray.100}",
      "$type": "color",
      "$description": "Recessed or grouped background"
    },
    "elevated": {
      "$value": "{color.white}",
      "$type": "color",
      "$description": "Cards, modals, popovers"
    },
    "overlay": {
      "$value": "{color.gray.200}",
      "$type": "color",
      "$description": "Hover states on interactive surfaces"
    },
    "inverse": {
      "$value": "{color.gray.900}",
      "$type": "color",
      "$description": "Dark surface used on light themes for contrast"
    },
    "error": {
      "$value": "{color.red.50}",
      "$type": "color",
      "$description": "Error state background"
    },
    "success": {
      "$value": "{color.green.50}",
      "$type": "color",
      "$description": "Success state background"
    },
    "warning": {
      "$value": "{color.yellow.400}",
      "$type": "color",
      "$description": "Warning state background"
    }
  }
}
```

### `tokens/semantic/text.json`

```json
{
  "text": {
    "primary": {
      "$value": "{color.gray.900}",
      "$type": "color",
      "$description": "Default body text"
    },
    "secondary": {
      "$value": "{color.gray.600}",
      "$type": "color",
      "$description": "Supporting / dimmed text"
    },
    "disabled": {
      "$value": "{color.gray.400}",
      "$type": "color",
      "$description": "Disabled or placeholder text"
    },
    "inverse": {
      "$value": "{color.white}",
      "$type": "color",
      "$description": "Text on dark surfaces"
    },
    "action": {
      "$value": "{color.blue.600}",
      "$type": "color",
      "$description": "Interactive links and actions"
    },
    "error": {
      "$value": "{color.red.600}",
      "$type": "color",
      "$description": "Error message text"
    },
    "success": {
      "$value": "{color.green.600}",
      "$type": "color",
      "$description": "Success message text"
    },
    "warning": {
      "$value": "{color.yellow.500}",
      "$type": "color",
      "$description": "Warning message text"
    }
  }
}
```

### `tokens/semantic/border.json`

```json
{
  "border": {
    "default": {
      "$value": "{color.gray.200}",
      "$type": "color",
      "$description": "Default separator or outline"
    },
    "strong": {
      "$value": "{color.gray.400}",
      "$type": "color",
      "$description": "High-contrast border"
    },
    "focus": {
      "$value": "{color.blue.500}",
      "$type": "color",
      "$description": "Keyboard focus ring"
    },
    "error": {
      "$value": "{color.red.500}",
      "$type": "color",
      "$description": "Error-state border"
    },
    "success": {
      "$value": "{color.green.500}",
      "$type": "color",
      "$description": "Success-state border"
    }
  }
}
```

### `tokens/semantic/action.json`

```json
{
  "action": {
    "primary": {
      "bg": { "$value": "{color.blue.600}", "$type": "color" },
      "bg-hover": { "$value": "{color.blue.700}", "$type": "color" },
      "text": { "$value": "{color.white}", "$type": "color" }
    },
    "secondary": {
      "bg": { "$value": "{color.gray.100}", "$type": "color" },
      "bg-hover": { "$value": "{color.gray.200}", "$type": "color" },
      "text": { "$value": "{color.gray.800}", "$type": "color" }
    },
    "destructive": {
      "bg": { "$value": "{color.red.600}", "$type": "color" },
      "bg-hover": { "$value": "{color.red.700}", "$type": "color" },
      "text": { "$value": "{color.white}", "$type": "color" }
    }
  }
}
```

---

## Tier 3 — Component tokens

Component tokens reference semantics. They define all visual decisions scoped to one component type. Every component token generates a corresponding utility class.

### `tokens/component/button.json`

```json
{
  "btn": {
    "primary": {
      "bg": { "$value": "{action.primary.bg}", "$type": "color" },
      "bg-hover": { "$value": "{action.primary.bg-hover}", "$type": "color" },
      "text": { "$value": "{action.primary.text}", "$type": "color" },
      "radius": { "$value": "{radius.md}", "$type": "dimension" },
      "px": { "$value": "{spacing.md}", "$type": "dimension" },
      "py": { "$value": "{spacing.sm}", "$type": "dimension" },
      "min-h": {
        "$value": "44px",
        "$type": "dimension",
        "$description": "Mobile touch target minimum"
      }
    },
    "secondary": {
      "bg": { "$value": "{action.secondary.bg}", "$type": "color" },
      "bg-hover": { "$value": "{action.secondary.bg-hover}", "$type": "color" },
      "text": { "$value": "{action.secondary.text}", "$type": "color" },
      "radius": { "$value": "{radius.md}", "$type": "dimension" },
      "px": { "$value": "{spacing.md}", "$type": "dimension" },
      "py": { "$value": "{spacing.sm}", "$type": "dimension" },
      "min-h": { "$value": "44px", "$type": "dimension" }
    },
    "destructive": {
      "bg": { "$value": "{action.destructive.bg}", "$type": "color" },
      "bg-hover": {
        "$value": "{action.destructive.bg-hover}",
        "$type": "color"
      },
      "text": { "$value": "{action.destructive.text}", "$type": "color" },
      "radius": { "$value": "{radius.md}", "$type": "dimension" },
      "px": { "$value": "{spacing.md}", "$type": "dimension" },
      "py": { "$value": "{spacing.sm}", "$type": "dimension" },
      "min-h": { "$value": "44px", "$type": "dimension" }
    }
  }
}
```

### `tokens/component/input.json`

```json
{
  "input": {
    "surface": {
      "bg": { "$value": "{color.white}", "$type": "color" },
      "border": { "$value": "{border.default}", "$type": "color" },
      "border-focus": { "$value": "{border.focus}", "$type": "color" },
      "border-error": { "$value": "{border.error}", "$type": "color" },
      "text": { "$value": "{text.primary}", "$type": "color" },
      "placeholder": { "$value": "{text.disabled}", "$type": "color" },
      "radius": { "$value": "{radius.md}", "$type": "dimension" },
      "px": { "$value": "{spacing.sm}", "$type": "dimension" },
      "py": { "$value": "{spacing.sm}", "$type": "dimension" },
      "min-h": { "$value": "44px", "$type": "dimension" }
    }
  }
}
```

### `tokens/component/card.json`

```json
{
  "card": {
    "surface": {
      "bg": { "$value": "{surface.elevated}", "$type": "color" },
      "border": { "$value": "{border.default}", "$type": "color" },
      "radius": { "$value": "{radius.lg}", "$type": "dimension" },
      "p": { "$value": "{spacing.lg}", "$type": "dimension" },
      "shadow": { "$value": "{elevation.md}", "$type": "shadow" }
    }
  }
}
```

---

## Theme overrides

The semantic tier defines default (light) values. Dark mode is expressed as value overrides in separate JSON files. The build system merges theme overrides on top of the semantic baseline.

### `tokens/themes/dark.json`

```json
{
  "surface": {
    "primary": { "$value": "{color.gray.900}", "$type": "color" },
    "secondary": { "$value": "{color.gray.800}", "$type": "color" },
    "elevated": { "$value": "{color.gray.700}", "$type": "color" },
    "overlay": { "$value": "{color.gray.600}", "$type": "color" },
    "inverse": { "$value": "{color.gray.50}", "$type": "color" }
  },
  "text": {
    "primary": { "$value": "{color.gray.50}", "$type": "color" },
    "secondary": { "$value": "{color.gray.300}", "$type": "color" },
    "disabled": { "$value": "{color.gray.600}", "$type": "color" }
  },
  "border": {
    "default": { "$value": "{color.gray.700}", "$type": "color" },
    "strong": { "$value": "{color.gray.500}", "$type": "color" }
  }
}
```

`tokens/themes/light.json` is empty (the semantic baseline IS the light theme).

---

## Utility class generation

The build step generates utility classes from Tier 2 and Tier 3 tokens. The naming convention maps token path to class name:

| Token path               | Generated utility class | CSS property                                |
| ------------------------ | ----------------------- | ------------------------------------------- |
| `surface.primary`        | `.surface-primary`      | `background-color: var(--surface-primary)`  |
| `surface.elevated`       | `.surface-elevated`     | `background-color: var(--surface-elevated)` |
| `surface.error`          | `.surface-error`        | `background-color: var(--surface-error)`    |
| `text.primary`           | `.text-primary`         | `color: var(--text-primary)`                |
| `text.secondary`         | `.text-secondary`       | `color: var(--text-secondary)`              |
| `text.error`             | `.text-error`           | `color: var(--text-error)`                  |
| `text.success`           | `.text-success`         | `color: var(--text-success)`                |
| `text.action`            | `.text-action`          | `color: var(--text-action)`                 |
| `border.default`         | `.border-default`       | `border-color: var(--border-default)`       |
| `border.focus`           | `.border-focus`         | `border-color: var(--border-focus)`         |
| `spacing.xs` → padding   | `.p-xs`                 | `padding: var(--spacing-xs)`                |
| `spacing.sm` → padding   | `.p-sm`                 | `padding: var(--spacing-sm)`                |
| `spacing.md` → padding   | `.p-md`                 | `padding: var(--spacing-md)`                |
| `spacing.lg` → padding   | `.p-lg`                 | `padding: var(--spacing-lg)`                |
| `spacing.xl` → padding   | `.p-xl`                 | `padding: var(--spacing-xl)`                |
| `spacing.sm` → padding-x | `.px-sm`                | `padding-left/right: var(--spacing-sm)`     |
| `spacing.md` → padding-x | `.px-md`                | `padding-left/right: var(--spacing-md)`     |
| `spacing.sm` → padding-y | `.py-sm`                | `padding-top/bottom: var(--spacing-sm)`     |
| `spacing.md` → padding-y | `.py-md`                | `padding-top/bottom: var(--spacing-md)`     |
| `radius.sm`              | `.rounded-sm`           | `border-radius: var(--radius-sm)`           |
| `radius.md`              | `.rounded-md`           | `border-radius: var(--radius-md)`           |
| `radius.lg`              | `.rounded-lg`           | `border-radius: var(--radius-lg)`           |
| `radius.full`            | `.rounded-full`         | `border-radius: var(--radius-full)`         |
| `font.size.sm`           | `.text-sm`              | `font-size: var(--font-size-sm)`            |
| `font.size.md`           | `.text-md`              | `font-size: var(--font-size-md)`            |
| `font.size.lg`           | `.text-lg`              | `font-size: var(--font-size-lg)`            |
| `font.size.xl`           | `.text-xl`              | `font-size: var(--font-size-xl)`            |
| `elevation.sm`           | `.shadow-sm`            | `box-shadow: var(--elevation-sm)`           |
| `elevation.md`           | `.shadow-md`            | `box-shadow: var(--elevation-md)`           |
| `btn.primary`            | `.btn-primary`          | Full button ruleset from component tokens   |
| `btn.secondary`          | `.btn-secondary`        | Full button ruleset                         |
| `btn.destructive`        | `.btn-destructive`      | Full button ruleset                         |
| `input.surface`          | `.input-surface`        | Full input ruleset                          |
| `card.surface`           | `.card-surface`         | Full card ruleset                           |

### Fixed layout utility classes (not derived from tokens)

These are defined statically in `utilities.css` alongside the generated classes:

| Class             | CSS                                                          |
| ----------------- | ------------------------------------------------------------ |
| `.stack-v`        | `display: flex; flex-direction: column`                      |
| `.stack-h`        | `display: flex; flex-direction: row`                         |
| `.stack-v-center` | `display: flex; flex-direction: column; align-items: center` |
| `.stack-h-center` | `display: flex; flex-direction: row; align-items: center`    |
| `.stack-wrap`     | `flex-wrap: wrap`                                            |
| `.hidden`         | `display: none`                                              |
| `.full-width`     | `width: 100%`                                                |

---

## Auto-generated class allowlist

The build plugin (`build/plugins/allowlist.plugin.mjs`) reads the compiled utility class names and writes `dist/allowlist.json`:

```json
{
  "version": "0.1",
  "generatedAt": "2026-02-22T00:00:00Z",
  "classes": [
    "surface-primary",
    "surface-secondary",
    "surface-elevated",
    "surface-overlay",
    "surface-inverse",
    "surface-error",
    "surface-success",
    "surface-warning",
    "text-primary",
    "text-secondary",
    "text-disabled",
    "text-inverse",
    "text-action",
    "text-error",
    "text-success",
    "text-warning",
    "text-sm",
    "text-md",
    "text-lg",
    "text-xl",
    "border-default",
    "border-strong",
    "border-focus",
    "border-error",
    "border-success",
    "p-xs",
    "p-sm",
    "p-md",
    "p-lg",
    "p-xl",
    "px-sm",
    "px-md",
    "px-lg",
    "py-sm",
    "py-md",
    "py-lg",
    "rounded-sm",
    "rounded-md",
    "rounded-lg",
    "rounded-full",
    "shadow-sm",
    "shadow-md",
    "btn-primary",
    "btn-secondary",
    "btn-destructive",
    "input-surface",
    "card-surface",
    "stack-v",
    "stack-h",
    "stack-v-center",
    "stack-h-center",
    "stack-wrap",
    "hidden",
    "full-width"
  ]
}
```

This file is the canonical source for:

- `UIConstraints.allowed_classes` populated by the Edge Gateway on startup.
- The Design Theme Validator Agent's token compliance check (category `token`).

---

## Build pipeline

The build is driven by [Style Dictionary](https://amzn.github.io/style-dictionary/). Install and run:

```bash
npm install --save-dev style-dictionary
node design-system/build/style-dictionary.config.mjs
```

### `build/style-dictionary.config.mjs`

```js
import StyleDictionary from "style-dictionary";
import { allowlistPlugin } from "./plugins/allowlist.plugin.mjs";

StyleDictionary.registerTransform({
  /* ... */
});

export default {
  source: [
    "tokens/primitive/**/*.json",
    "tokens/semantic/**/*.json",
    "tokens/component/**/*.json",
  ],
  platforms: {
    css: {
      transformGroup: "css",
      prefix: "",
      buildPath: "dist/",
      files: [
        { destination: "tokens.css", format: "css/variables" },
        { destination: "utilities.css", format: "generativeux/utilities" },
      ],
    },
    "css-light": {
      source: ["tokens/themes/light.json"],
      transformGroup: "css",
      buildPath: "themes/",
      files: [
        {
          destination: "light.css",
          format: "css/variables",
          options: { selector: ".theme-light" },
        },
      ],
    },
    "css-dark": {
      source: ["tokens/themes/dark.json"],
      transformGroup: "css",
      buildPath: "themes/",
      files: [
        {
          destination: "dark.css",
          format: "css/variables",
          options: { selector: ".theme-dark" },
        },
      ],
    },
    allowlist: {
      transformGroup: "js",
      buildPath: "dist/",
      files: [
        { destination: "allowlist.json", format: "generativeux/allowlist" },
      ],
    },
  },
};
```

---

## Initial application setup

The Generative UX framework does **not** ship a design system. Every application supplies its own compiled design system via a **`DesignSystemManifest`** registered with `DesignTokenProvider` at startup. The framework reads only the manifest — never a hardcoded path.

`DesignTokenProvider` is a dedicated provider focused solely on design system concerns. `ConfigProvider` handles only application configuration (feature flags, environment, gateway endpoints, etc.) and does not know about tokens or CSS.

### `DesignSystemManifest` interface

```ts
// Defined by the framework in: html-runtime/types.ts
export interface DesignSystemManifest {
  /** Unique identifier for this design system (e.g. 'acme-v2'). */
  id: string;

  /** Version string, used for cache-busting and telemetry. */
  version: string;

  /** URLs (or file:// paths in Electron) to compiled CSS artifacts. */
  css: {
    tokens: string; // CSS custom properties
    utilities: string; // Generated utility classes
    themes: {
      light: string;
      dark: string;
    };
  };

  /**
   * The auto-generated class allowlist from `dist/allowlist.json`.
   * Populated at build time; supplied in-memory here — no file I/O at runtime.
   */
  allowlist: string[];

  /**
   * Allowed HTML tag names. Merged into UIConstraints.allowed_tags.
   * If omitted, the framework default tag list is used.
   */
  allowedTags?: string[];
}
```

### 1. Application defines its manifest

Each application creates its own manifest module that imports the build outputs:

```ts
// <app>/design-system/manifest.ts
import allowlistData from "./dist/allowlist.json";

import type { DesignSystemManifest } from "@generative-ux/html-runtime";

export const designSystem: DesignSystemManifest = {
  id: "acme-design-system",
  version: "1.0.0",
  css: {
    tokens: "/acme-ds/dist/tokens.css",
    utilities: "/acme-ds/dist/utilities.css",
    themes: {
      light: "/acme-ds/themes/light.css",
      dark: "/acme-ds/themes/dark.css",
    },
  },
  allowlist: allowlistData.classes,
  allowedTags: [
    "div",
    "p",
    "span",
    "button",
    "input",
    "label",
    "form",
    "ul",
    "li",
    "h1",
    "h2",
    "h3",
    "h4",
    "strong",
    "em",
  ],
};
```

### 2. Register the manifest with DesignTokenProvider

```ts
// <app>/bootstrap.ts
import { DesignTokenProvider } from "@generative-ux/app/provider";
import { designSystem } from "./design-system/manifest";

DesignTokenProvider.register(designSystem);
```

`DesignTokenProvider.register()` does three things internally:

1. Stores `manifest.allowlist` → populates `UIConstraints.allowed_classes` for all subsequent `AgentInput` messages.
2. Passes the allowlist to the Design Theme Validator Agent's `ValidationContext`.
3. Records `css` URLs for injection by the HTML runtime host.

### 3. Runtime host injects CSS

The HTML shell does **not** hardcode stylesheet URLs. It calls the runtime API after registration:

```ts
// html-runtime/ThemeRuntime.ts
import { DesignTokenProvider } from "../app/provider";

const ds = DesignTokenProvider.get();

for (const href of [ds.css.tokens, ds.css.utilities, ds.css.themes.light]) {
  const link = document.createElement("link");
  link.rel = "stylesheet";
  link.href = href;
  document.head.appendChild(link);
}

document.getElementById("gc-root")!.classList.add("theme-light");
```

For dark mode, `ThemeRuntime.ts` toggles `theme-light` ↔ `theme-dark` on `#gc-root` without remounting components.

### 4. Token update cycle

When tokens change:

1. Edit token JSON files in the application's design system (any tier).
2. Run the application's build: `node design-system/build/style-dictionary.config.mjs`.
3. `dist/allowlist.json` is regenerated; the manifest module re-imports the updated file.
4. Restart (or hot-reload) the Edge Gateway and Validator Agent — the new allowlist is read from the manifest, not from disk at runtime.
5. No changes required to the Generative UX framework itself.

---

## Adding a new token

**Adding a new semantic surface (e.g., `surface.brand`):**

1. Add to `tokens/semantic/surface.json`:
   ```json
   "brand": { "$value": "{color.blue.50}", "$type": "color", "$description": "Brand-tinted background" }
   ```
2. Add dark override to `tokens/themes/dark.json` if needed.
3. Run build. `dist/utilities.css` gains `.surface-brand`. `dist/allowlist.json` gains `"surface-brand"`.
4. The agent may now use `class="surface-brand"` in `GenerativeComponent` HTML.

**Adding a new component (e.g., `badge`):**

1. Create `tokens/component/badge.json` with all badge visual decisions referencing semantic tokens.
2. Run build. Badge utility classes and allowlist entry are generated.

---

## Rules enforced by the Design Theme Validator Agent

| Rule                                          | Token tier enforced |
| --------------------------------------------- | ------------------- |
| Class name not in `allowlist.json`            | Tier 2 + 3          |
| Raw hex color in `class` or `style` attribute | Tier 1 leak check   |
| Inline `style` attribute on any element       | Any                 |
| `<style>` block in HTML body                  | Any                 |
| Spacing or sizing value not from token scale  | Tier 1 leak check   |

Any violation at category `token` is severity `error` and blocks delivery.

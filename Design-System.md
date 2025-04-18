This page is a WIP.

Below, you can find all of the latest design tokens that we use.  This file should be treated as the **source of truth**.  If you see mismatches in the codebase, it is likely a mistake.  We aim to match this file 1:1 in our codebase.

All these tokens should be defined in a single file here:

https://github.com/maybe-finance/maybe/blob/main/app/assets/tailwind/maybe-design-system.css

## Conventions

In the Maybe app, we define _everything_ centrally.  We do NOT use `dark:custom-style` throughout the views, but instead, define our functional "tokens" with all the necessary themes:

```css
@utility text-primary {
  @apply text-gray-900;

  @variant theme-dark {
   @apply text-white;
  }
}
```

Then, throughout the codebase, we attempt to _exclusively_ use these Tailwind functional utility classes so we automatically get the benefit of dark/light mode without duplicate effort:

```
<p class="text-primary">This works in both dark / light mode automatically</p>
```

## Design tokens

Coming soon...

# CSS Starter

A small set of CSS custom properties for colors, typography, spacing, and layout. `style.css` defines defaults on `:root`. It does not change the appearance of a page until you use those properties in your styles.

## Use it in a project

Copy `style.css` from the Git tag you want to use. Place it beside your HTML file and load it before your project's `app.css`:

```html
<link rel="stylesheet" href="style.css">
<link rel="stylesheet" href="app.css">
```

In `app.css`, use `var()` to reference a shared value instead of repeating a literal color or size:

```css
.button {
  color: var(--color-on-primary);
  background-color: var(--color-primary);
  padding: var(--space-sm) var(--space-md);
  border-radius: var(--radius-sm);
}
```

## Change the project theme

To give every primary button a green background, override the variable once in `app.css`. Leave the shared `style.css` unchanged:

```css
:root {
  --color-primary: #166534;
}
```

The button still uses `var(--color-primary)`, but it now gets the project's value instead of the starter default.

## Versioning

- **Patch** (e.g., `1.0.1`): fix a bug without breaking existing styles.
- **Minor** (e.g., `1.1.0`): add a property without changing how existing ones work.
- **Major** (e.g., `2.0.0`): remove or rename a public property without keeping the old name.

For each release, update the version in the `style.css` header, commit the changes, and tag that commit (e.g., `v1.0.0`). Copied stylesheets do not update automatically. To upgrade a project, replace its copy with the file from the new tag and keep project-specific overrides in `app.css`.

## Reference

[Using CSS custom properties (MDN)](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)

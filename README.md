# Purus CSS

**Minimalist CSS Framework**

```
No JavaScript. Raw CSS.
```

13 KB minified.

[Website](https://puruscss.kaufmann.dev/) ·
[Demo](https://puruscss.kaufmann.dev/demo) ·
[Starter site](https://puruscss.kaufmann.dev/starter-site)

## Get Started

Purus CSS is one complete plain-CSS framework with semantic element styles,
components, and utilities. It has no required package installation.

- [Source CSS](https://raw.githubusercontent.com/kaufmann-dev/purus-css/main/css/purus.css)
- [Minified CSS](https://raw.githubusercontent.com/kaufmann-dev/purus-css/main/css/purus.min.css)

Use the minified build from JSDelivr:

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/gh/kaufmann-dev/purus-css/css/purus.min.css"
/>
```

## Key Features

- Includes modern normalization and minimalist defaults for typography, forms,
  tables, buttons, media, and navigation
- Customizable through CSS variables
- Responsive and mobile-friendly
- Dark mode follows the system preference by default
- Utilities load last so they consistently override framework defaults
- Visible keyboard focus and reduced-motion support

## Usage

Use semantic HTML for the default styles and add utilities where needed:

```html
<main class="container">
  <h1>Purus CSS</h1>
  <p class="color-text-muted">A small, complete CSS framework.</p>
  <a class="button" href="/download">Download</a>
</main>
```

Use `.button` when a link should look like a button. Use
`aria-disabled="true"` for an unavailable button link and
`aria-current="page"` for a link representing the current page.

```html
<a class="button" href="/download">Download</a>
<a class="button" aria-disabled="true">Unavailable</a>
<a class="button" href="/docs" aria-current="page">Docs</a>
```

## Core Class Reference

| Group              | Classes                                                                                   |
| ------------------ | ----------------------------------------------------------------------------------------- |
| Layout             | `.container`, `.container-fluid`, `.fill-vertical-space`, `.list-none`                    |
| Visibility         | `.visually-hidden`, `.visible`, `.invisible`                                              |
| Form states        | `.is-error`, `.is-valid`                                                                  |
| Height             | `.h-25`, `.h-50`, `.h-75`, `.h-100`, `.h-auto`, `.h-content`                              |
| Width              | `.w-25`, `.w-50`, `.w-75`, `.w-100`, `.w-auto`, `.w-content`                              |
| Padding            | `.p`, `.px`, `.py`, `.pl`, `.pr`, `.pt`, `.pb`, each also as `*-lg`; `.p-none`            |
| Margin             | `.m`, `.mx`, `.my`, `.ml`, `.mr`, `.mt`, `.mb`, each also as `*-lg`; `.m-none`, `.m-auto` |
| Navigation padding | `.p-nav`, `.p-nav-lg`                                                                     |
| Color              | `.color-*`, `.bg-*`                                                                       |
| Text               | `.text-center`, `.text-left`, `.text-right`, `.align-*`                                   |
| Decoration         | `.shadow-*`, `.border*`, `.rounded-*`, `.opacity-*`                                       |
| Position           | `.float-*`, `.position-*`, `.top-0`, `.left-10` and similar                               |
| Display            | `.d-none`, `.d-block`, `.d-flex`, `.d-grid` and other `.d-*` values                       |

See [`css/purus.css`](css/purus.css) for every utility and variable.

## Customize with CSS Variables

Load overrides after Purus CSS:

```css
:root {
  --primary: #7253ed;
  --primary-hover: #6242d5;
  --radius: 0.5rem;
  --padding: 0.75rem;
}
```

The default `--font-family` value is a system-font stack. To use a custom font,
provide the font file yourself and override the variable in CSS loaded after
Purus CSS:

```css
@font-face {
  font-family: "Example Sans";
  font-style: normal;
  font-weight: 100 900;
  font-display: swap;
  src: url("/fonts/example-sans.woff2") format("woff2");
}

:root {
  --font-family: "Example Sans", system-ui, sans-serif;
}
```

Purus CSS does not bundle fonts or make runtime font requests.

## Dark Mode

Purus CSS follows the user's system color scheme by default. Set `data-theme`
on the root element to explicitly select light or dark mode:

```html
<html data-theme="dark"></html>
```

Remove the attribute to return to the system preference. Applications can
override the light and dark color variables to customize either theme.

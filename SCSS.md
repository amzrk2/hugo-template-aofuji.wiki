Like JS, all SCSS files are located in `/assets/scss`. They are compiled from Hugo Pipes in `/layouts/partials/head.html`.

Inside `global.scss` are the global application styles, a unified definition of `z-index`, and lazyload animations.

`reset.scss` contains the reset of some styles.

The template's theme system is in `/assets/scss`
`/support/colors`, using CSS3 variables to specify colors, and toggling the theme by toggling the `data-theme` attribute on the `body` tag.

`variables.scss` in the same folder is the variable used by all themes.

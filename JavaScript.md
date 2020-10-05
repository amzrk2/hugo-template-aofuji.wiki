All JS code is located in the `/assets/js` directory.

The `/assets/js/components` folder contains specific modules, such as `mail.js` for mail reading, `theme.js` for theme management, and so on.

The `/assets/js/plugins` folder contains basic modules that are common to all modules, such as console logger and a collection of constants.

The `common.js` in the root of the `/assets/js` folder is the code that will be loaded on all pages, and the rest will only be loaded on their respective pages. This corresponds to `/layouts/partials/scripts-*.html`.

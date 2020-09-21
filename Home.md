<!-- PROJECT LOGO -->
<p align="center">
  <a href="https://github.com/XjSv/environment-marker">
    <img src="https://github.com/XjSv/environment-marker/blob/master/images/icons/environment-marker-256.png" alt="Logo" width="256" height="256">
  </a>

  <h3 align="center">Environment Marker</h3>

  <p align="center">
    A Browser Addon
    <br />
    <br />
    <a target="_blank" href="https://addons.mozilla.org/en-US/firefox/addon/environment-marker/">Firefox Addons</a>
    .
    <a target="_blank" href="https://chrome.google.com/webstore/detail/environment-marker/cjnmfjkimfbollcepfbhpahipampinhb">Chrome Web Store</a>
    ·
    <a href="https://github.com/XjSv/environment-marker/issues">Report Bug</a>
    ·
    <a href="https://github.com/XjSv/environment-marker/issues">Request Feature</a>
  </p>
</p>


<!-- ABOUT THE PROJECT -->
## About The Project

<p align="center">
  <img width="410" src="https://github.com/XjSv/environment-marker/blob/master/screenshots/1-environment-marker-ui-empty.jpg">
  <img width="410" src="https://github.com/XjSv/environment-marker/blob/master/screenshots/2-environment-marker-ui-data-input.jpg">
  <img width="410" src="https://github.com/XjSv/environment-marker/blob/master/screenshots/3-environment-marker-ui-filled.jpg">
  <img width="410" src="https://github.com/XjSv/environment-marker/blob/master/screenshots/4-environment-marker-ui-inline-edit.jpg">
</p>

A browser WebExtension that adds a color marker (ribbon) to the page depending on whether the URL contains a given string (e.g. 'ht<span>tp://</span>dev-', 'ht<span>tp://</span>qa-',  'ht<span>tp://</span>prod-'). It uses JavaScript's indexOf to determine if the string is found.
Currently this extension supports Firefox and Chrome. Plans are in place to also support Safari in the near future.

### Browser Support
- Firefox
- Chrome
- Safari (coming soon...)

### Features
* **Configurable Ribbons** - Add a URL or part of a URL, choose a color and a ribbon will be added to the page for any website that matches part of that URL. Here are some examples:

  - github.com
  - ht<span>tps://</span>github.com
  - ht<span>tps://</span>github.com/XjSv/environment-marker
  - ht<span>tp://</span>dev.
  - ht<span>tp://</span>qa.
  - ht<span>tp://</span>prod.
  - environment-marker
  
* **Configurable Ribbon Positions** - Choose where to position the ribbon (top left, top right, bottom left, bottom right).
* **Ribbon Labels** - Displays a label on the ribbon.
* **Tab Counter** - Displays the number of open tabs. Color is green when under 10 tabs and red when above. I plan to make this configurable in the future.

### Built With
* [Firefox Developer Edition](https://www.mozilla.org/en-US/firefox/developer/)
* [Font Awesome](https://fontawesome.com/)
* [Pickr](https://simonwep.github.io/pickr/)
* [WebExtension browser API Polyfill](https://github.com/mozilla/webextension-polyfill/)
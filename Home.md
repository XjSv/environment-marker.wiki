<!-- PROJECT LOGO -->
<p align="center">
  <a href="https://github.com/XjSv/environment-marker">
    <img src="https://github.com/XjSv/environment-marker/blob/master/images/icons/environment-marker-256.png" alt="Logo" width="256" height="256">
  </a>

  <h3 align="center">Environment Marker</h3>
  <p align="center">
    A Browser Extension
    <br />
    <br />
    <a target="_blank" href="https://addons.mozilla.org/en-US/firefox/addon/environment-marker?utm_source=github&utm_medium=referral&utm_content=get-the-addon-link&utm_campaign=github">Firefox Addons</a>
    .
    <a target="_blank" href="https://chrome.google.com/webstore/detail/environment-marker/cjnmfjkimfbollcepfbhpahipampinhb">Chrome Web Store</a>
    .
    <a target="_blank" href="https://microsoftedge.microsoft.com/addons/detail/environment-marker/iggchogopggbmjgplniemfaghmdkhlip">Edge Add-ons</a>
    ·
    <a target="_blank" href="https://addons.opera.com/en/extensions/details/environment-marker/">Opera addons</a>
    ·
    <a href="https://github.com/XjSv/environment-marker/issues">Report Bug</a>
    ·
    <a href="https://github.com/XjSv/environment-marker/issues">Request Feature</a>
  </p>
  <p align="center"><img src="https://github.com/XjSv/environment-marker/actions/workflows/codeql-analysis.yml/badge.svg?branch=master"/></p>
</p>


<!-- ABOUT THE PROJECT -->
## About The Project

<p align="center">
  <img width="410" src="https://github.com/XjSv/environment-marker/blob/master/screenshots/2-environment-marker-ui-data-input.jpg">
  <img width="410" src="https://github.com/XjSv/environment-marker/blob/master/screenshots/4-environment-marker-ui-inline-edit.jpg">
</p>

A browser WebExtension that adds a color marker (ribbon) to the page depending on whether the URL contains a given string (e.g. 'ht<span>tp://</span>dev-', 'ht<span>tp://</span>qa-',  'ht<span>tp://</span>prod-').
Currently, this extension supports Firefox and Chromium based browser such as Microsoft Edge, Opera and Brave. Plans are in place to also support Safari in the near future.

### Browser Support
- Firefox
- Chrome & Chromium based browser
  - Microsoft Edge
  - Opera
  - Brave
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
  - *.google.com
  - (?<!books).google.com
  
* **Configurable Ribbon Positions** - Choose where to position the ribbon (top left, top right, bottom left, bottom right).
* **Configurable Ribbon Sizes** - Choose one of 5 sizes (extra small, small, normal, large, extra large).
* **Ribbon Labels** - Displays a label on the ribbon.
* **Import/Export** - Export and import ribbon configurations.
* **Multilingual Support** - Currently supports English, Spanish, German & French.
* **Reusable Color Swatch** - The last 7 colors used will be available from the color swatch.
* **RegExp** - When enabled the URL fragment can be used with RegExp instead of searching using indexOf.
* **Tab Counter** - Displays the number of open tabs. Color is green when under 10 tabs and red when above. See [Tab Counter Settings](https://github.com/XjSv/environment-marker/wiki/Settings#tab-counter) for more info.
* **Font Picker** - Ability to select fonts for the ribbons. Font come from Google Fonts.
* **Favicon Marker** - Ability to set a colored circle marker to the favicon of the site.

### Built With
* [Font Awesome](https://fontawesome.com/)
* [Pickr](https://simonwep.github.io/pickr/)
* [Bootstrap 4](https://getbootstrap.com/)
* [jQuery](https://jquery.com/)
* [WebExtension browser API Polyfill](https://github.com/mozilla/webextension-polyfill/)
* [he](https://github.com/mathiasbynens/he)
* [fontpicker-jquery-plugin](https://github.com/av01d/fontpicker-jquery-plugin)
* [favico.js](https://github.com/ejci/favico.js)
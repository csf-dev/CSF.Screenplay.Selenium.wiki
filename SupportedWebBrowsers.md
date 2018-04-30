These are the web browsers that are supported by **CSF.Screenplay.Selenium**.

## Desktop browsers
At this time, only desktop browsers (via the Selenium WebDriver API) are supported.  A future software release may add support for mobile browsers, such as via the Appium API.

| Browser              | Supported versions |
| -------------------- | ------------------ |
| Google Chrome        | 56+ *              |
| Mozilla Firefox      | 53+                |
| MS Internet Explorer | 9+                 |
| MS Edge              | 14+                |
| Apple Safari         | 10.0+              |

\* - *Earlier versions of Google Chrome may also work, but version 56 is the earliest version which has been tested.*

### Limitations and workarounds
This is a list of limitations & workarounds which are applied to specific browsers & versions via the **Browser Flags** mechanism.
* **Safari v11** - HTML `<select>` elements are manipulated via JavaScript
    * This is required in order to work around a bug in the Apple/Safari web driver
* **Chrome (all versions)** - HTML `<input type="date">` elements have date values entered using the browser's current locale-based format
* **Edge (all versions)** - This browser is incapable of clearing domain cookies
    * Screenplay will raise an exception if an attempt is made to clear domain cookies using this browser
* **Edge (all versions)** - HTML `<select multiple>` elements use `Ctrl+Click` to toggle the selection of individual options
    * The WebDriver for edge requires `Ctrl+Click` instead of just `Click`, this is handled automatically when using Screenplay
* **Edge (all versions)** - HTML `<input type="date">` elements are manipulated via a JavaScript workaround.
    * The browser-based UI for entering/selecting dates is unusable with web driver
* **Firefox (all versions)** - HTML `<input type="date">` elements are manipulated via a JavaScript workaround
    * Modifying the element value via a web driver fails, reporting that the element is read-only when it is not
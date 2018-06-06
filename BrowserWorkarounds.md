# Browser Workarounds
This is a list of limitations & workarounds which are applied to specific browsers & versions via the **Browser Flags** mechanism.  These named flags mark a WebDriver instance as having a specific limitation/difference to the expectations, and where they are found, the JavaScript workaround is automatically applied when performing the associated action.

## HTML `<select>` elements
| **Browser & version** | Safari v11                                                   |
| **Flag name**         | `HtmlElements.Select.RequiresUpdatesViaJavaScriptWorkaround` |

Apple Safari browser v11 suffers a bug in its web driver implementation (which is maintained by Apple).  As such it is impossible to select/deselect options within an HTML `<select>` elements in the usual manner.

The JavaScript workaround means that the selection/deselection of options is performed not by a WebDriver click action but by a short script.

## HTML `<select multiple>` elements
| **Browser & version** | Edge (all versions)                                                     |
| **Flag name**         | `HtmlElements.SelectMultiple.RequiresCtrlClickToToggleOptionSelection`  |

MS Edge behaves differently to many other browsers with HTML `<select>` elements with the `multiple` attribute.  The web driver requires a **Ctrl + click** to toggle the selected state of an option instead of just a click.  This behaviour is handled automatically by Screenplay's action types when this flag is present.

## HTML `<input type="date">` elements
There are a few differences between browsers where HTML5 date input fields are concerned:

### Requires entry in locale-based format
| **Browser & version** | Chrome (all versions)                                         |
| **Flag name**         | `HtmlElements.InputTypeDate.RequiresEntryUsingLocaleFormat`   |

Google Chrome requires that when dates are entered via the keyboard for an HTML date input field, the string must be typed using the browser's current locale-based format.  This can be problematic when the browser locale is unknown or unpredictable.  As such, a short JavaScript is used to determine the correct locale-based format and then the appropriate keypresses are sent to enter the date into the field.

### Requires value set by JavaScript
| **Browser & version** | Edge (all versions) & Firefox (all versions)                        |
| **Flag name**         | `HtmlElements.InputTypeDate.RequiresInputViaJavaScriptWorkaround`   |

Both Edge and Firefox suffer serious issues relating to interacting with HTML5 date fields via a WebDriver.  Whilst the root causes differ, *the net effect is the same for both*.

The user interface presented by Edge for a date field cannot realistically be manipulated via keypresses, and requires mouse/touch interaction.  This is made prohibitively difficult because the user interface presented by the browser is not represented by HTML elements which may be targetted.

Firefox suffers a bug whereby entering a value into an HTML5 date via keypresses incorrectly fails with an error that reports the input element as read-only (even when it is not).

As such, both browsers require the values of HTML5 date fields to be set directly via a short piece of JavaScript.  This is handled automatically by the corresponding action.

## Cannot clear domain cookies
| **Browser & version** | Edge (all versions)                                           |
| **Flag name**         | `Browser.CannotClearDomainCookies`                            |

All known versions of MS Edge are incapable of clearing domain cookies from a WebDriver.  There is no known workaround and so an exception will be raised if this action is used with MS Edge.
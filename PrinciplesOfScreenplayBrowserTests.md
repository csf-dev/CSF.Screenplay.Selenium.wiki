# PrinciplesOfScreenplayBrowserTests

## Design goals
The Screenplay pattern, applied to browser tests, could be seen as a refinement of the [page object pattern]. Under Screenplay, those page objects have undergone refactoring to meet the [SOLID design principles], particularly [Single Responsibility principle] and [the Open/Closed principle].

[page object pattern]: https://martinfowler.com/bliki/PageObject.html
[SOLID design principles]: http://Todo
[Single Responsibility principle]: http://Todo
[the Open/Closed principle]: http://Todo

## Makeup of a screenplay test
Screenplay provides **Actions** which represent the low-level interactions between the user and the web page: clicking, typing text and such.

The actions operate upon **Targets**, which describe the elements on the page. You can use `id` or `class` attribute names, or more complex CSS selectors if you wish.

Screenplay comes into its own when a developer makes use of **Tasks** to compose actions and/or other tasks. Thus a task to log into an application could involve an action to enter text into a username field, another action to enter text into a password field and then a click on a login button.

Finally, any testing mechanism needs to be able to write assertions. Screenplay facilitates assertions with **Questions**.
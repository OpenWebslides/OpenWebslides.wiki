# Accessibility


## Write semantic HTML

A lot of accessibility concerns can be avoided by simply writing correct, semantic HTML.

- All HTML code must [validate](https://validator.w3.org/nu/).
- Use the appropriate HTML5 tags (`<article>`, `<aside>`, etc.).
- Use the appropriate 'landmark' elements to structure the page and make it easier to quickly navigate for screenreader users:

        <body>
            <header>
                Logo etc. goes here
                <nav></nav>
            </header>
            <main>
                Main content goes here
            </main>
            <footer>
                Info about the page goes here
            </footer>
        </body>

- Conversely, don't use semantic tags when a `<div>` is more appropriate (i.e. for grouping / styling purposes). See also [this page](http://html5doctor.com/avoiding-common-html5-mistakes).
- Use the appropriate `<h1>`-`<h6>` tags, so that a document outline generated from them provides an accurate representation of the page content. This allows screenreader users to quickly find the content they're looking for.


## Keyboard accessibility

Keyboard accessibility involves making sure all elements / functionality are easily reachable for keyboard/screenreader users, and that keyboard navigation is intuïtive.

- Make sure all interactive functionality is usable by keyboard, e.g. don't attach a click event to a `<span>` without making it focusable and implementing some form of keyboard activation for it. Use elements that are interactive by default (e.g. `<button>`) wherever possible.
- Make sure tab order is the same as visual order. Keyboard focus should follow a logical pattern and not suddenly jump to a different part of the page. (`position: absolute;` is often the culprit in these cases. Use with caution.)
- When interactively changing the page, make sure keyboard focus is changed appropriately. For instance, when displaying a modal window, make sure to move keyboard focus inside the modal and prevent it from accessing the rest of the page until the modal window is closed.
- Don't add `:hover` functionality without implementing similar `:focus` functionality. For example, dropdown menus should be accessible on hover *and* when receiving keyboard focus. Use javascript if necessary.
- Make sure keyboard focus is clearly visible. If necessary, use the `:focus` pseudo-class to provide extra styling.
- Include [skip links](http://webaim.org/techniques/skipnav/) to major parts of the page.


## Screenreader accessibility

[Screenreader](https://en.wikipedia.org/wiki/Screen_reader) accessibility expands on keyboard accessibility and makes sure the webpage is accessible for visually impaired people.

- Add ARIA roles where necessary. More info can be found [here](https://w3c.github.io/aria-in-html).
- Make sure all interactive elements are clearly labeled. For instance, form elements can be labeled with the `<label>` tag. In other cases, the `aria-labelledby` and `aria-describedby` attributes can be used. 
- Make sure all purely visual elements (e.g. image, video) have an appropriate description. Make use of the image `alt` attribute whenever possible.
- Keep in mind that elements hidden with `display: none;` are not accessible for screenreaders either. Use a `.sr-only` class (or mixin) when necessary. More info can be found [here](http://webaim.org/techniques/css/invisiblecontent/).
- Conversely, some content should be visible to sighted users but hidden for screenreader users. Use the `aria-hidden` attribute when appropriate.


## Other accessibility improvements

- Make sure clickable items are large enough to be easily usable for inexperienced mouse users / people with impaired motor skills.
- When appropriate, use the `display: block;` and/or `padding` CSS properties to make the clickable area on links larger. For instance, when creating a dropdown menu, use `display: block` on the link elements to make sure they expand to the full width of their container.


## Mobile devices

TODO



# Maintainability

TODO
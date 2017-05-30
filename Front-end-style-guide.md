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
- Use the appropriate `<h1>`-`<h6>` tags, so that a document outline generated from them provides an accurate representation of the page content. This allows screenreader users who navigate by headings to quickly find the content they're looking for.


## Keyboard accessibility

Keyboard accessibility involves making sure all elements / functionality are easily reachable for keyboard/screenreader users, and that keyboard navigation is intuïtive.

- Make sure all interactive functionality is usable by keyboard, e.g. don't attach a click event to a `<span>` without making it focusable and implementing some form of keyboard activation for it. Use elements that are interactive by default (e.g. `<button>`) whenever possible.
- Make sure tab order is the same as visual order. Keyboard focus should follow a logical pattern and not suddenly jump to a different part of the page. (`position: absolute;` is often the culprit in these cases. Use with caution.)
- When interactively changing the page, make sure keyboard focus is changed appropriately. For instance, when displaying a modal window, make sure to move keyboard focus inside the modal and prevent it from accessing the rest of the page until the modal window is closed.
- Don't add `:hover` functionality without implementing similar `:focus` functionality. For example, dropdown menus should be accessible on hover *and* when receiving keyboard focus. Use JavaScript if necessary.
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
- When appropriate, use the `display: block;` and/or `padding` CSS properties to make the clickable area on links larger. For instance, when creating a dropdown menu, use `display: block;` on the link elements to make sure they expand to the full width of their container.
- Avoid using `px` units for font sizes, as these override any custom font size settings the user has made in their browser. Use `%`, `em` or `rem` instead. (These have the added advantage of being more maintainable, even if there is a slight learning curve.) Some good info on the subject can be found [here](https://j.eremy.net/confused-about-rem-and-em/).
- Avoid conveying information only with color, to keep things accessible for (color)blind users.


## Mobile devices

- Keep in mind `:hover` effects won't work on most mobile devices (as previously covered under 'keyboard accessibility').
- Use a [mobile first](https://www.smashingmagazine.com/2017/03/resilient-web-design/#changing-mindset) approach to responsive design.
- More info on responsive design can be found in the 'Maintainability' section.



# Maintainability

## HTML best practices

- If something can be done without using inline styles, it should be done without using inline styles.
- Avoid having text nodes and block nodes as siblings. For instance:
        
        <div class="bad-example">
            Don't do this.
            <ul class="bad-example__list">[...]</ul>
        </div>

        <div class="good-example">
            <p class="good-example__text">Do this instead.</p>
            <ul class="good-example__list">[...]</list>
        </div>

  Reason: in the first code snippet, there is no way to select only the text node. If we wanted to style the text node but not the list, we would have to apply styles to the entire `.bad-example` div, and then revert them on `.bad-example__list`. This is a) more complicated CSS and b) a maintainability problem. In the second code snippet we can directly apply our styles to `.good-example__text`, avoiding this problem.
- Don't be afraid of using wrapper `<div>`s. An extra wrapper `<div>` is preferable to overly complex CSS code.
- Conversely, don't insert extra `<div>`s where the use of the `:before` and `:after` pseudo-elements would suffice.
- More specifically, *always* use wrapper `<div>`s for layout. Avoid applying 'layout' styles (for example, `width`) and 'decorative' styles (for example, `background-color`) to the same element. Example:
        
        <div class="bad-example">
            <div class="bad-example__item">[...]</div>
            <div class="bad-example__item">[...]</div>
            <div class="bad-example__item">[...]</div>
        </div>

        .bad-example {
            &__item {
                width: 33.33333%;
                background-color: blue;
            }
        }

        <div class="good-example">
            <div class="good-example__item">
                <div class="good-example__some-thing">[...]</div>
            </div>
            <div class="good-example__item">
                <div class="good-example__some-thing">[...]</div>
            </div>
            <div class="good-example__item">
                <div class="good-example__some-thing">[...]</div>
            </div>
        </div>

        .good-example {
            &__item {
                width: 33.33333%;
            }
            &__some-thing {
                background-color: blue;
            }
        }
        
  Reason: separation of concerns increases the maintainability of the CSS. Also, some layout styles simply don't mesh well with decorative styles. For instance, it's not possible to add a fixed-width gutter to the `.bad-example` above.
- Use lists to structure inline elements if possible. For example:
        
        <nav class="bad-example">
            <h1>Don't do this</h1>
            <a href="home">Home</a>
            <a href="about">About</a>
            <a href="contact">Contact</a>
        </nav>

        <nav class="good-example">
            <h1>Do this instead</h1>
            <ul>
                <li><a href="home">Home</a></li>
                <li><a href="about">About</a></li>
                <li><a href="contact">Contact</a></li>
            </ul>
        </nav>


## CSS best practices

- Pay attention to [CSS code smells](https://csswizardry.com/2012/11/code-smells-in-css/). ([Additional reading](https://csswizardry.com/2017/02/code-smells-in-css-revisited/).)
- Avoid the use of `!important`. (This is especially important in collaborative projects.)
- *Never* use ids for styling. *Always* use classes. [More info](https://csswizardry.com/2011/09/when-using-ids-can-be-a-pain-in-the-class/).
- Use [single-direction margins](https://csswizardry.com/2012/06/single-direction-margin-declarations/). Single-direction margins should be `margin-top` and `margin-left`. (This is different from the linked article, but using `margin-top` over `margin-bottom` has certain advantages when defining typography.)
- Avoid using child selectors (`.parent > .child`) unless absolutely necessary. Instead, use the BEM class naming convention (see the naming conventions section below) to indicate structure in components. Avoiding child selectors allows the HTML structure to change (for instance, by adding a wrapper `<div>`) without breaking the associated CSS. Child selectors should only be used in cases where components are nestable, to avoid having to revert styles on the nested component.


## Responsive design best practices

- Use a mobile first approach; write CSS so that only `min-width` (and very occasionally `min-height`) media queries are necessary. Using single-direction media queries greatly simplifies the CSS and makes it easier to maintain. Mobile first design has the advantage of being backwards compatible with older phone browsers that may not fully support media queries. Also, consider that themes usually have a simpler look/layout on smaller screens. Thus, when writing mobile-first code, usually new styles will be added at each new breakpoint for larger screens (*good*). In a desktop-first approach, a lot of previously written styles for large screens will need to be undone at each new breakpoint for smaller screens (*bad*). (For why it is bad to undo previously written code, see CSS code smells in the 'CSS best practices' section.) Of course, this is just a general rule and it will sometimes be necessary to undo styles, even when working mobile-first.
- Whenever possible, design fluid components that adapt to the size of their container. This allows components to be easily reused elsewhere on the page or site.
- Whenever possible, design components that are resizable via setting their container `font-size`. This can be achieved by exclusively using `em` and `%` units. (As opposed to `rem` units. `px` units should be avoided altogether.)
- Avoid using media queries for effects that can be achieved using fluid widths, positioning, or the max-width and min-width properties. This has the advantage of making components more portable and often greatly simplifies the code.
- Use a respond-to sass mixin instead of directly writing media queries. This allows you to dynamically turn responsivity on and off if necessary (which comes in handy for debugging & backwards compatibility purposes). Example: 

        // lets you disable responsive design site-wide,
        // provided the respond-to() mixin is used everywhere instead of @media
        $respond-to__enabled:                   true !default;
        // the maximum breakpoint width until which content is still included if respond-to is disabled
        // use this to prevent styles that are intended for very large screens from being included
        $respond-to__cutoff-when-disabled:      100em !default;

        @mixin respond-to ($breakpoint) {
            // no breakpoint; allowing false value might be usefull when mapping breakpoints to other things
            @if $breakpoint == false { 
                @content;
            }
            @elseif $respond-to__enabled == false {
                @if $breakpoint < $respond-to__cutoff-when-disabled {
                    @content;
                }
            }
            @else {
                @media screen and (min-width: $breakpoint) {
                    @content;
                }
            }
        }

        @include respond-to ($some-breakpoint-var) {
            // scss code for viewports wider than $some-breakpoint-var goes here
        }


## CSS classes naming conventions
 
- Use the [BEM naming convention](http://getbem.com/) to indicate structure inside components. 
- (Need more feedback on this) Use the following prefixes to indicate different [kinds of classes](https://csswizardry.com/2015/03/more-transparent-ui-code-with-namespaces/):
  - `.c_[...]`: this element is a component. (There should be a one-on-one mapping between these and ReactJS components.) For example: `.c_slide-health`.
  - `.o_[...]`: this element is an object. It can be reused in all kinds of different contexts. For example: `.o_button`.
  - `.l_[...]`: this element is used only for (usually large-scale) layout. For example: `.l_page__item--header`.
  - `.u_[...]`: an utility class that is applied to this element. For example: `.u_align-right`.
  - `.is_[...]` or `.has_[...]`: indicates a (temporary) state on an object or component. For example: `.o_menu__item.is_current`.
  - `.js_[...]`: this class has JavaScript functionality hooked up to it. For example: `.js_collapsible`
- Class names should be all lowercase. If a class name consists of separate words, these should be connected using a dash. Do not use double dashes or underscores except when indicating a block element or modifier as described by the BEM methodology. Do not use single underscores except to indicate a class type. **Bad** example: `.c_slideHealth__progress_bar`. **Good** example: `.c_slide-health__progress-bar`.
- Use semantic class names. When possible, choose class names that describe what an element *does*, rather than what it *looks* like. For example, an element named `.o_button--orange` might be descriptive at the time it is created, but what if the color changes at a later time? We would have to change the class name everywhere it is used. Better names could be  `.o_button--highlighted` or `.o_button--primary`, depending on the reason why this button is styled differently.
- *Never* use previously defined classes outside of the context they were intended to be used in. For example, do not reuse `.c_slide-health__progress-bar` outside of the `.c_slide-health` component, even if the other element should be styled exactly like it. Refactor the CSS instead. (For instance, extract the common styles into an `.o_progress-bar` object and reuse that one in both locations.) 
- (Also, before refactoring the CSS, consider if both elements need to be styled the same because they have the same function, or simply because of coincidence. If the styles of one element change, should the other change too? If yes, refactor the CSS. If no, simply copypaste the common styles and develop both element independently of each other.)
- Do not hook up Javascript functionality to anything other than a `.js_[...]` class, and do not apply styles to a `.js_[...]` class. If styles are necessary, use a component or object class in conjunction with the `.js_[...]` class. For example: `<div class="o_collapsible js_collapsible">`.



# Questions

- Which browsers to support?
- ...









# Possible component types


## Idea summary
Alternative name for a 'title', meant to encourage people to write descriptive titles. On most slides, there will be one first-level idea summary (the 'main message'), with all of the other components nested underneath it. 
Other idea summaries can be nested underneath a first-level idea summary (creating 'subtitles' or 'main points').

Corresponding HTML tags: `<h1></h1>` - `<h6></h6>` (see 'questions')

Questions:
- Can a slide have multiple first-level idea summaries (i.e. two 'main messages')?
- Should the HTML tags include `<h1>`, or would it be better to reserve that one for the deck title?
- How much nesting is allowed? (By the time `<h6>` becomes necessary, nesting is probably too deep.)


## Clarification
Further explanation of an idea (in case it's a child element of an idea summary) or another element (for instance, clarification of an image or a video). Will usually take the form of one or several sentences of text.

Corresponding HTML tags: `<p></p>` (see 'questions')

Questions:
- Should clarifications be limited to being child elements of other components (i.e. a clarification cannot be a first-level element)? If so, how should this be communicated? (For instance, disabling the toolbar button, preventing the slide from being saved, etc.) Or should this be a 'soft limit', in that it is possible for the user to do this, but the 'slide health' will go red?
- Should multiple paragraphs inside one clarification be allowed? If so, the `<p>` tag cannot be used and we need a container. For instance `<div class="clarification"></div>` with multiple `<p>` tags inside.


## List
A sequence of properties, steps, etc. Lists can be either ordered or unordered. (These should not be separate buttons on the toolbar, to avoid clutter. Instead, make it available as an option while a list element is selected.) Lists should not be nestable / indentable, to prevent users from creating 'powerpoint-like' slides that consist of just a title and a nested list of bullets. Instead, users should be encouraged to use nested idea summaries and clarifications to communicate their point, and to only use lists when the content actually calls for one (for example, when there is a sequence of steps to follow or a list of properties).

Corresponding HTML tags: `<ul></ul>` or `<ol></ol>`

Questions:
- [none]

## Description list
A sequence of key-value pairs, for instance words with their definitions, or actor-lines pairs in a movie script.

Corresponding HTML elements: `<dl></dl>` (see 'questions')

Questions:
- When a user insers a table with only two columns and no headings, suggest a description list might be a better match for their content?
- Standard description lists are difficult to style because of the lack of a `<di>` (description-item) element that groups each `<dt>` / `<dd>` pair. A (not-entirely-semantic-but-much-more-practical) alternative is to write it like this: 

        <div class="description-list">
            <dl>
                <dt>Key 1</dt>
                <dd>Value 1</dd>
            </dl>
            <dl>
                <dt>Key 2</dt>
                <dd>Value 2</dd>
            </dl>
        </div>

     which allows for much more robust styling. Another alternative is to use the WHATWG proposal (see [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl#Wrapping_name-value_groups_in_%3Cdiv%3E_elements)). Pros: more semantic. Cons: probably won't validate.


## Quote
TODO

Corresponding HTML elements: `<blockquote></blockquote>`

Questions:
- [none]


## Code
TODO

Corresponding HTML elements: `<code></code>`

Questions:
- Should the code tag be wrapped in a `<pre>` tag (the recommended way to preserve whitespace, indents, etc. in code)? If so, how to handle the overflow?


## Table
TODO

Corresponding HTML elements: `<table></table>`

Questions:
- [none]


## Graph
TODO

Corresponding HTML elements: ?

Questions:
- [none]


## Image
TODO

Corresponding HTML elements: `<img />`

Questions:
- [none]


## Video
TODO

Corresponding HTML elements: `<video></video>` (if at all possible?)

Questions:
- [none]


## Audio
TODO

Corresponding HTML elements: `<audio></audio>` (if at all possible?)

Questions:
- [none]


## Map
e.g. embedded google maps
TODO

Corresponding HTML elements: `<div class="google-maps"><iframe /></div>` (`<div>` is necessary for styling)

Questions:
- [none]


## Embedded object
e.g. iframe
TODO

Corresponding HTML elements: `<iframe />`, `<embed />` or `<object></object>`

Questions:
- What are the limitations that should be put on embedded content? (Or: should there be limitations?)


## Table of contents (automatically generated)

Questions: 
- Should this be added to the toolbar, or should there be a different way to generate a 'TOC slide'?




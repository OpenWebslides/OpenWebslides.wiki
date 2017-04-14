# Possible content block types


## Idea summary
Alternative name for a 'title', meant to encourage people to write descriptive titles. On most slides, there will be one first-level 'idea summary' (the 'main message'), with all of the other content blocks nested underneath it. 
Other 'idea summaries' can be nested underneath a first-level 'idea summary' (creating 'subtitles' / 'main points').

Corresponding HTML tags: `<h1>` - `<h6>` (see 'notes')

Notes:
- Can a slide have multiple first-level 'idea summaries' (i.e. two 'main messages')?
- Should the HTML tags include `<h1>`, or would it be better to reserve that one for the deck title?
- How much nesting is allowed? (By the time `<h6>` becomes necessary, nesting is probably too deep.)


## Clarification
Further explanation of an idea (in case it's a child element of an idea summary) or another element (for instance, clarification of an image or a video). Will usually take the form of one or several sentences of text.

Corresponding HTML tags: `<p>` (see 'notes')

Notes:
- Should clarifications be limited to being child elements of other content blocks (i.e. a 'clarification' cannot be a first-level element)? If so, how should this be communicated? (For instance, disabling the toolbar button, preventing the slide from being saved, etc.) Or should this be a 'soft limit', in that it is possible for the user to do this, but the 'slide health' will go red?
- Should multiple paragraphs inside one 'clarification' be allowed? If so, the `<p>` tag cannot be used and we need a container. For instance `<div class="clarification"></div>` with multiple `<p>` tags inside.


## List
A sequence of properties, steps, etc. Lists can be either ordered or unordered. (These should not be separate buttons on the toolbar, to avoid clutter. Instead, make it available as an option while a list element is selected.) Lists should not be nestable / indentable, to prevent users from creating 'powerpoint-like' slides that consist of just a title and a nested list of bullets. Instead, users should be encouraged to use nested 'idea summaries' and 'clarifications' to communicate their point, and to only use lists when the content actually calls for one (for example, when there is a sequence of steps to follow or a list of properties).

Corresponding HTML tags: `<ul>` or `<ol>`

Notes:
- [none]

## Description list
A sequence of key-value groups, for instance words with their definitions.

Corresponding HTML elements: `<dl>` (see 'notes')

Notes:
- When a user insers a table with only two columns and no headings, suggest a description list might be a better match for their content?
- Standard description lists are difficult to style because of the lack of a `<di>` (description-item) element that groups the linked `<dt>` / `<dd>` items. A (not-entirely-semantic-but-much-more-practical) alternative is to write it like this: 

        <div class="description-list">
            <dl>
                <dt>Key 1</dt>
                <dd>Value 1</dd>
            </dl>
            <dl>
                <dt>Key 2</dt>
                <dd>Value 2a</dd>
                <dd>Value 2b</dd>
            </dl>
        </div>

     which allows for much more robust styling. Another alternative is to use the WHATWG proposal (see [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl#Wrapping_name-value_groups_in_%3Cdiv%3E_elements)). Pros: more semantic. Cons: probably won't validate.
- The HTML spec allows mapping multple `<dt>` elements to multiple `<dd>` elements. Should we match this, or only allow a one-on-one relationship (which would greatly simplify both styling and the user interface)?


## Quote
Section of text that was previously written or spoken by another person and included in the slide as a reference or clarification.

Corresponding HTML elements: `<blockquote>`

Notes:
- Possible options: add a quote source, an image of the author / speaker, etc.
- Should we encourage providing a source for every quote (by decreasing slide health if one isn't provided)?


## Code
Section of computer code.

Corresponding HTML elements: `<code>`

Notes:
- Should the code tag be wrapped in a `<pre>` tag (the recommended way to preserve whitespace, indents, etc. in code)? If so, how to handle the overflow?
- Should we add an option to select the code language, to allow for automatic syntax highlighting?


## Table
Tabular data.

Corresponding HTML elements: `<table>`

Notes:
- For certain kinds of tables, should the editor provide a suggestion to automatically convert the table into a graph?
- Is there a maximum number of rows / columns? (Excess rows & columns in a HTML table are a very common way of breaking the layout, especially in a strictly confined container such as a slide.)


## Graph
A graphical representation of tabular data.

Corresponding HTML elements: ?

Notes:
- Should it require an underlying `<table>` element (for screenreader compatibility)? 
- Or: maybe 'graphical representation' should just be an option of the 'table' content block (similar to the ordered/unordered option of lists). 


## Image
A photo, an illustration, etc. 

Corresponding HTML elements: `<img />`

Notes:
- How to discourage users from using images in inappropriate ways (for instance, including an image of a table where an actual table element would be more appropriate)? 
- Should there be a distinction between an 'illustrative image' and a 'central/primary image', which would be treated differently by the layout engine?
- Should users be allowed to add 'decorative images'? Cons: ideally, this sort of decoration should be handled by the theme. Pros: if we don't allow this, users will probably just use 'illustrative images' for this purpose and there is no way to automatically check for this kind of misuse. By making 'decorative images' a separate category, the layout engine will be more easily able to process them.
- How to encourage / enforce the use of the `alt` attribute to keep the slides accessible?


## Video
An embedded video fragment.

Corresponding HTML elements: `<video>` (if at all possible?)

Notes:
- Should the user just provide the URL of the video (if it uses a popular video hosting service such as Youtube), or should the user insert the entire code the hosting service provides for the purpose of embedding the video? Do all popular video hosting services work with the `<video>` HTML5 tag, or is other markup necessary? More research needed.


## Audio
An embedded audio fragment.

Corresponding HTML elements: `<audio>` (if at all possible?)

Notes:
- See 'video'


## Map
Idea: it could be possible for users to enter an address or geographical coordinates, which are then converted by the layout engine into an embedded google map.

Corresponding HTML elements: `<iframe>`

Notes:
- [none]


## Tree
Data that is represented in a tree structure, i.e. an element can have one or more children.

Corresponding HTML elements: ?

Notes: 
- Does this need to be a separate content block, or is it included with 'embedded object' (see below)?


## Embedded object
Embedded content from outside sources, or content that cannot be represented with the default content block types and needs to be separately coded and then included in the slide.

Corresponding HTML elements: `<iframe/>`, `<embed>`, `<object>`, possibly `<svg>`

Notes:
- What are the limitations that should be put on embedded content? (Or: should there be limitations?)
- Should `<svg>` be in this category or should it get its own content block type?
- More research needed


## Table of contents (automatically generated)

Notes: 
- Should this be added to the toolbar, or should there be a different way to generate a 'TOC slide'?
- How would this work with slides that do not have a first-level 'idea summary' (i.e. main title)? Should a first-level idea summary be obligatory? If not, maybe all other possible first-level elements (primary images, videos, etc.) should have an 'alt' text in order to make TOC generation possible.



# Content block hierarchy

## Which components are allowed where?
TODO
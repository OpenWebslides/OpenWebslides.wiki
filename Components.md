# Possible component types


## Idea summary
Alternative name for a 'title', meant to encourage people to write descriptive titles. On most slides, there will be one first-level idea summary (the 'main message'), with all of the other components nested underneath it. 
Other idea summaries can be nested underneath a first-level idea summary (creating 'subtitles' or 'main points').

Corresponding HTML tags: `<h1>` - `<h6>` (See 'questions')

Questions:
- Can a slide have multiple first-level idea summaries (i.e. two 'main messages')?
- Should the HTML tags include `<h1>`, or would it be better to reserve that one for the deck title?
- How much nesting is allowed? (By the time `<h6>` becomes necessary, nesting is probably too deep.)


## Clarification
Further explanation of an idea (in case it's a child element of an idea summary) or another element (for instance, clarification of an image or a video). Will usually take the form of one or several sentences of text.

Corresponding HTML tags: `<p>` (See 'questions')

Questions:
- Should clarifications be limited to being child elements of other components (i.e. a clarification cannot be a first-level element)? If so, how should this be communicated? (For instance, disabling the toolbar button, preventing the slide from being saved, etc.)
- Should multiple paragraphs inside one clarification be allowed? If so, the `<p>` tag cannot be used and we need a container. For instance `<div class="clarification"></div>` with multiple `<p>` tags inside.


## List
A sequence of properties, steps, etc. Lists can be either ordered or unordered. (These should not be separate buttons on the toolbar, to avoid clutter. Instead, make it available as an option while a list element is selected.) Lists should not be nestable / indentable, to prevent users from creating 'powerpoint-like' slides that consist of just a title and a nested list of bullets. Instead, users should be encouraged to use nested idea summaries and clarifications to communicate their point, and to only use lists when the content actually calls for one (for example, when there is a sequence of steps to follow or a list of properties).

Corresponding HTML tags: `<ul>` or `<ol>`

Questions:
- 

## Definition list
TODO


## Quote
TODO


## Code
TODO


## Table
TODO


## Graph
TODO


## Image
TODO


## Video
TODO


## Audio
TODO


## Map
e.g. embedded google maps
TODO


## Embedded object
e.g. iframe
TODO


## Table of contents (automatically generated)

Questions: 
- Should this be added to the toolbar, or should there be a different way to generate a 'TOC slide'?




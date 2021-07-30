## JS modules
There is an associated JS module which handles showing/hiding of items within sections. This works by attaching a data-module attribute to the parent div of smbc-accordion.
```
data-module="smbc-accordion"
```
...and a data-section attribute to a section of the Accordion, which should contain a "header/title", and one or more "items".
```
data-section="smbc-accordion"
```
The section header is discovered through the use of a class "smbc-accordion__header", and a ICON element is placed just on the inside, before any other element, so essentially a left aligned icon. ( not yet configurable to be right aligned ).

The section item(s) are discovered through the use of a class "smbc-accordion__item". Currently hidden, or displayed only.. no CSS transitions or niceness to it, as yet.

The "header" is clickable and the "item(s)" are toggled to display or hide.

The following is an example of the HTML structure for an Accordion Component
```
<div data-module="smbc-accordion">
  <div data-section="smbc-accordion">
    <header class="smbc-accordion__header"> // or DIV
      <p>Some Title or Text to give some idea to content</p> // or any other html element
    </header>
    <div class="smbc-accordion__item">
      <p>Some very interesting text, content, link, etc.</p> // or any other element that will be hidden
    </div>
    <div class="smbc-accordion__item">
      <p>Some very interesting text, content, link, etc.</p> // or any other element that will be hidden
    </div>
    ...etc.
  </div>
</div>
```
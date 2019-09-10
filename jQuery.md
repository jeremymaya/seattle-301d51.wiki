JavaScript and jQuery book by Jon Duckett pages 293-301, 306-331 and 354-357
# jQuery
jQuery offers a simple way to achieve a variety of common JavaScript tasks quickly and consistently:
* Select elements
* Perform tasks
* Handle events

## What is jQuery?
jQuery is a JavaScript file that you include in your web pages. It lets you find elements using CSS-style selectors and then do something with element using jQuery methods.
1. Find elements using CSS style selectors 
2. Do something with the elements using jQuery method

## Why use jQuery?
* Simple selectors
* Common tasks in less code
* Cross-browser compatibility
  * Uses feature detection to handle 

## jQuery Properties
* matched set/jquery selection: a jQuery object returned when one or more elements are selected
* Some jQuery methods gets and sets data
* jQuery objects store references to the elements
* jQuery caches selectors in variables

## Looping
With jQuery, when a selector returns multiple elements, you can update all of them using the one method. There is no need to use a loop.
The ability to update all of the elements in the jQuery selection is known as implicit iteration.

## Chaining
list several methods at a time using dot notation to separate each one
The process of placing several methods in the same selector is referred to as chaining.
```js
$( 'li [i d!="one"] ') . hide() .delay(SOO) . fadeln(1400);
```
Most methods used to update the jQuery selection can be chained. However the methods that retrieve information from the DOM (or about the browser) cannot be chained.

## Checking A Page Is Ready to Work With
.ready() method checks that the page is ready for your code to work with
$(document).ready(function() {
	//script
});

Shorthand version
$(document).ready();

## Getting Element Content
The .html() and .text() methods both retrieve and update the content of element
```jQuery
.html()
```
When this method is used to retrieve information from a jQuery selection, it retrieves only the HTML inside the first element in the matched set, along with any of its descendants.

Example: $(‘li).html();

```jQuery
.text()
```
When this method is used to retrieve the text from a jQuery selection, it returns the content from every element in the jQuery selection, along with the text from any descendants.

Example: $(‘ul’).text();

## Updating Element
There are four methods that update the content of all elements a jQuery selection
* .html()
  * This method gives every element in the matched set the same new content. The new content may include HTML.
* .text()
  * This method gives every element in the matched set the same new text content. Any markup would be shown as text.
* .replaceWith()
  * This method replaces every element in a matched set with new content. It also returns the replaced elements.
* .remove()
  * This method removes all of the elements in the matched set.

When the .html() and .text() methods are used as setters (to update content) they will replace the content of each element in the matched set (along with any content and child elements).

The .replaceWith() and .remove() methods replace and remove the elements they match (as well as their content and any child elements).

The .html(),  .text(), and .replaceWith() methods can take a string as a parameter.
The string can:
* Be stored in a variable
* Contain markup

## Insert Element
Inserting a new element involves two steps:
1. Create the new element in a jQuery object
2. Use a method to insert the content into the page

There are four methods that add the content to the DOM tree:
* .before()
  * This method inserts content before the selected element(s).
* .after()
  * This method inserts content after the selected element (s).
* .prepend()
  * This method inserts content inside the selected element(s), after the opening tag.
* .append()
  * This method inserts content inside the selected element(s), before the closing tag.

## Getting and Setting Attribute Values
There are four methods that update the content of all elements a jQuery selection

## How to load jQuery from a CDN and where to place it
Place the below script at the end of the page before the closing </ body> tag - it will not affect the rendering of the rest of the page.

```HTML
<script src=" //ajax .googl eapi s . com/ ajax/l i bs/ jquery / 1.10 . 2/ jquery .min. js ">
</script>

<script>
window .jQuery 11 document. write (' <script src=" j s/j query- 1.10. 2 . j s 11><\jscri pt> ' )
</script>
```
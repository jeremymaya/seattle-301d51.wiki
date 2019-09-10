Note was taken from https://css-tricks.com/all-about-floats/

**Float** is a CSS positioning property. The text will flow around the page elements with the CSS float property applied to them.

## Float vs. Absolute Positioning

|Float|Absolute Positioning|
|:-|:-|
|Elements remain a part of the flow of the web page|Elements are removed from the flow of the webpage|
|When there is a change to the elements, other elements will reflow to accommodate the change|Elements will not affect the position of other elements and other elements will not affect them, whether they touch each other or not|

## When to use Float
Float is used for the following purposes:
* To wrap text around images
* To create entire web layouts
* To create smaller instances layouts
* If you need text wrapping around images, there no alternatives for float. But for page layout, there definitely are choices

## Techniques for Clearing Floats 
Float's sister property is clear. An element that has the **clear** property set on it will not move up adjacent to the float like the float desires but will move down past the float. There are other methods to clear the float:
* clear:both;
  * Works by applying clear: both; to the succeeding element
  * Use when: a succeeding element is known
* Empty Div
  * <div style="clear: both;"></div>
  * Use when: to get the job done, but semantically incorrect
* Overflow
  * Set overflow CSS property on a parent element
  * Use when: when no additional elements are needed to set the property
* (:after)
    ```css
    .clearfix:after {
      content: ".";
      visibility: hidden;
      display: block;
      height: 0;
      clear: both;
    }
    ```
 
## Limitation
If the parent element contained nothing but floated elements, the height of it would collapse to nothing. Also, below is a list of float- related bugs:
* Pushdown (IE)
  * A symptom of an element inside a floated item being wider than the float itself (typically an image)
  * Quick fix: Make sure you don't have any images that do this, use overflow: hidden to cut off excess
* Double Margin Bug (IE 6)
  * When applying a margin in the same direction as the float, it will double the margin
  * Quick fix: set display: inline on the float
* The 3px Jog
  * When the text that is up next to a floated element is mysteriously kicked away by 3px like a weird forcefield around the float
  * Quick fix: set a width or height on the affected text
* Bottom Margin Bug (IE 7)
  * When if a floated parent has floated children inside it, the bottom margin on those children is ignored by the parent
  * Quick fix: using bottom padding on the parent instead
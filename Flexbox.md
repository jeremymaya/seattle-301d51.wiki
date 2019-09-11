https://css-tricks.com/snippets/css/a-guide-to-flexbox/
# Flexbox
The **flexbox layout** is a way to lay out, align and distribute space among items in a container, even when their size is **unknown and/or dynamic**.

The main idea behind the flex layout is to give the container the ability to alter its items' width/height (and order) to best fill the available space.

Most importantly, the flexbox layout is **direction-agnostic** unlike block layout (vertically-based) or inline layout (horizontally-based).

## Basic Terminology
The flex layout is based on **"flex-flow directions"**. Items will be laid out following either of the following:
* **main axis** - The main axis of a flex container is the primary axis along which flex items are laid out.* main-start | main-end - The flex items are placed within the container starting from main-start and going to main-end.
* **main size** - A flex item's width or height, whichever is in the main dimension, is the item's main size. The flex item's main size property is either the ‘width’ or ‘height’ property, whichever is in the main dimension.
* **cross axis** - The axis perpendicular to the main axis is called the cross axis. Its direction depends on the main axis direction.
* **cross-start | cross-end** - Flex lines are filled with items and placed into the container starting on the cross-start side of the flex container and going toward the cross-end side.
* **cross size** - The width or height of a flex item, whichever is in the cross dimension, is the item's cross size. The cross size property is whichever of ‘width’ or ‘height’ that is in the cross dimension.


## Properties for the Parent (flex container)
### display
**“display: flex;”** defines a flex container. It enables a flex context for all its direct children.

### flex-direction
**“flex-direction”** establishes the main-axis, thus defining the direction flex items are placed in the flex container.
Flexbox is (aside from optional wrapping) a single-direction layout concept. Think of flex items as primarily laying out either in horizontal rows or vertical columns.
* **row (default)**: left to right in **ltr**; right to left in **rtl**
* **row-reverse**: right to left in **ltr**; left to right in **rtl**
* **column**: same as row but top to bottom
* **column-reverse**: same as row-reverse but bottom to top

### flex-wrap
By default, flex items will all try to fit onto one line. This default can be changed to allow the items to wrap as needed with **“flex-wrap”**.
* **nowrap (default)**: all flex items will be on one line
* **wrap**: flex items will wrap onto multiple lines, from top to bottom.
* **wrap-reverse**: flex items will wrap onto multiple lines from bottom to top.

### flex-flow
**“flex-flow”** defines the flex container's main and cross axes with the flex-direction and flex-wrap properties.

### justify-content
**"justify-content"** defines the alignment along the main axis. It helps distribute extra free space leftover when either all the flex items on a line are inflexible, or are flexible but have reached their maximum size. It also exerts some control over the alignment of items when they overflow the line.
* **flex-start (default)**: items are packed toward the start of the flex-direction.
* **flex-end**: items are packed toward the end of the flex-direction.
* **start**: items are packed toward the start of the writing-mode direction.
* **end**: items are packed toward the end of the writing-mode direction.
* **left**: items are packed toward the left edge of the container unless that doesn't make sense with the flex-direction, then it behaves like the start.
* **right**: items are packed toward the right edge of the container unless that doesn't make sense with the flex-direction, then it behaves like the start.
* **center**: items are centered along the line
* **space-between**: items are evenly distributed in the line; the first item is on the start line, last item on the end line
* **space-around**: items are evenly distributed in the line with equal space around them. Note that visually the spaces aren't equal, since all the items have equal space on both sides. The first item will have one unit of space against the container edge, but two units of space between the next item because that next item has its own spacing that applies.
* **space-evenly**: items are distributed so that the spacing between any two items (and the space to the edges) is equal.

### align-items
**"align-items"** defines the default behavior for how flex items are laid out along the cross axis on the current line.
* **stretch (default)**: stretch to fill the container (still respect min-width/max-width)
* **flex-start / start / self-start**: items are placed at the start of the cross axis. The difference between these is subtle and is about respecting the flex-direction rules or the writing-mode rules.
* **flex-end / end / self-end**: items are placed at the end of the cross axis. The difference again is subtle and is about respecting flex-direction rules vs. writing-mode rules.
* **center**: items are centered in the cross-axis
* **baseline**: items are aligned such as their baselines align

### align-content
* **flex-start / start**: items packed to the start of the container. The (more supported) flex-start honors the flex-direction while start honors the writing-mode direction.
* **flex-end / end**: items packed to the end of the container. The (more support) flex-end honors the flex-direction while end honors the writing-mode direction. 
* **center**: items centered in the container space-between: items evenly distributed; the first line is at the start of the container while the last one is at the end space-around: items evenly distributed with equal space around each line
* **space-evenly**: items are evenly distributed with equal space around them stretch 
* **(default)**: lines stretch to take up the remaining space


## Items - Properties for the Children (flex items)
### order
Flex items are laid out in the **source order** by default. However, the **"order"** property controls the order in which they appear in the flex container.

### flex-grow
**"flex-grow"** defines the ability for a flex item to grow if necessary. It accepts a unitless value that serves as a proportion. It dictates what amount of the available space inside the flex container the item should take up.

### flex-shrink
**"flex-shrink"** defines the ability for a flex item to shrink if necessary. Negative numbers are invalid.

### flex
**"felx"** is the shorthand for **flex-grow**, **flex-shrink** and **flex-basis** combined. The second and third parameters (flex-shrink and flex-basis) are optional. Default is 0 1 auto.

### flex-basis
**"flex-basis"** defines the default size of an element before the remaining space is distributed. It can be a length (e.g. 20%, 5rem, etc.) or a keyword. The keyword includes the following:
* **auto** - "look at my width or height property"
* **content** - "size it based on the item's content"

### align-self
**"align-self"** allows the default alignment (or the one specified by align-items) to be overridden for individual flex items.

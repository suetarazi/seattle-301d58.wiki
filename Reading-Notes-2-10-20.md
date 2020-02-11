# Here are my reading notes: 
# From article: https://learn.shayhowe.com/advanced-html-css/responsive-web-design/ 
##Responsive Web Design = practice of building a website suitable to work on every device and every screen size, mobile or desktop device.
### Responsive and Adaptive are terms pretty much used interchangeably
### Mobile is for mobile devices. One can build a mobile-only app, but that requires its own code base to be maintained.
- Therefore, best to use FLEXIBLE LAYOUTS.
- Use relative lengths (i.e. percentages or em units, rather than px)
- Use media queries via @media to query what browser specs are being used (ex. width) and then select custom CSS to fit that. 
-- can use min or max to point certain CSS to certain browsers (often when selecting for width or height) as well as aspect-ratio
- It is recommended that we style mobile first, then scale up from there


# From article: https://css-tricks.com/all-about-floats/
- Floats are akin to text-wrap used in newspaper editing. It allows the text to flow around the images on a page. 
- 4 valid float properties: 
1. left
1. right
1. none
1. inherit (assumes the float value of the parent element)

- Float's sister property is Clear.  In CSS the clear: both; command is often used, although we can use left, right and none (default). 
- Float collapse: if a parent element contains all floats, it will collapse. 
-- This can be fixed by clearing the float element after the floated elements in the container, but while still within the container. 
- Alternatives to clear: float;
-- empty <div> 
``` <div> style = "clear: both;"></div> ```
--- :after

- Pushdown - when you try to float an element and its too wide and gets pushed down. To fix this use overflow: hidden;  

# Reading Notes
## https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes
-Handlebars (based on Moustache) is a templating engine in JavaScript.
-Allows you to separate the generation of your HTML from the rest of your JS

1. need to add the library in the script tag: 
``` 
// From CDN
<script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>
```
1. Templates
- include them in script tags
- use {{}} or {{{}}} to include the value of variables
1. Expressions
- {{}} is HTML escaped by handlebars
- {{{}}} is unescaped
1. Can use #each or #with to access properties of objects in JavaScript
1. Helpers - are JavaScript functions that you can call from your templates; can also pass parameters this way
1. Block Helpers - #if and #each

## https://css-tricks.com/snippets/css/a-guide-to-flexbox/
- Flexbox uses .container for the parent element
- it contains flex items (things in the container)
``` 
.container {
   display: flex; //gives you a block format; can also say inline-flex;
}
```
Features of flex:
1. order - by default, it follows the source order
1. flex-grow  and flex-shrink - child elements can grow or shrink to fill the parent container
1. flex-direction - row, reverse-row, column, reverse-column
1. flex-wrap - wraps to the next line
1. flex-shrink - flex item can shrink if needed
1. justify-content - start (left), end (right), center, spaces between, spaces around, space evenly
1. align-self - note floats do not affect this!
1. align-items
1. align-content - applies to children


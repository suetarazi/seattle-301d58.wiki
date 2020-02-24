# EJS

## https://scotch.io/tutorials/use-ejs-to-template-your-node-application

EJS Can be used to template a Node application. 
- Begin by doing a regular npm init
- Initialize with express
- Now you'll need to set the view engine to ejs
``` app.set('view engine', ejs); ``` 
- Then use res.render to load the ejs files
- Now you'll make files that end with .ejs that accepts <HTML> tags
- EJS uses something called Partials that look like <% and %> syntactically
- To echo a single variable, use <% tagline %>

Videos showed an intro to EJS, injecting values, doing if/else, for loop, and arrays. 
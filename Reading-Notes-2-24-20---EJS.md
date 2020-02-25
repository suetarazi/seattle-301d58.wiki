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

EJS Partials article: 
https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433
- Reusable blocks of HTML can be put in a file and called in several other places
- This is ideal for things that need to appear consistently on multiple pages, such as a nav or a footer
- the ejs file will reside in /views/partials  ex. footer.ejs
- then say <% - include ('partials/footer.ejs') %> to inject that bit of code
- note the hyphen after the wonky duck 

https://www.youtube.com/watch?v=3_xEEH4fTEk&t=0s&index=7&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt
- this short 3 minute video showed a demo of partials
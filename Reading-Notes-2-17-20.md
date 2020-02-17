# Notes on Node.js
## article: https://www.sitepoint.com/an-introduction-to-node-js/

Two published definitions:
1. from Node.js: is a JavaScript runtime built on Chrome’s V8 JavaScript engine.
1. from Stack Overflow: is an event-based, non-blocking, asynchronous I/O runtime that uses Google’s V8 JavaScript engine and libuv library. 

What is it used for?:
- Installing (via npm) and running (via Node) build tools that act to automate JavaScript applications

More detailed info:
- V8 engine is an open-source JavaScript engine that runs in the background of Chrome
- Node has access to a file system, API and HTTP library
- Node comes with a package manager called npm 
- Can create package.JSON files

Node.js allows us to run JavaScript on the server:
3 steps to how it works:
1. Node app passes task to the event loop (kinda like a db) along with a callback.
1. Event loop manages the task. 
1. Event loop executes callback as task complete.

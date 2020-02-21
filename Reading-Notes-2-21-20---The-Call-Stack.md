# The Call Stack

## [https://developer.mozilla.org/en-US/docs/Glossary/Call_stack](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack)
- A call stack is a mechanism for an interpreter (runs your code) to keep track of its place in a script that is calling multiple functions. 
Ex.
1. A function is called and is then added to the stack
1. When that function calls another function, it is added on top of the stack and run when it is reached
1. When a function is done running, it is taken off of the stack
1. Stack overflow means a stack has reached its space limit and is trying to take up more space that it has been allotted 

## [https://medium.freecodecamp.org/understanding-the-javascript-call-stack-861e41ae61d4](https://medium.freecodecamp.org/understanding-the-javascript-call-stack-861e41ae61d4)
- Call stacks are synchronous, while code is written asynchonously (i.e. code has callback functions, event loops, task queues, etc)
- Uses Last-In-First-Out 
- Temporarily Store - function and its parameters and variables are stored temporarily in the stack
- Manage Function Invocation (call) - Stack knows which function to run next and removes functions that are done running
- Stack Overflow - recursive functions are functions that call themselves and have no end point. They can cause stack overflow

## [https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c](https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c)
- Types of Errors:
1. Reference (ex. if you try and use a variable that hasn't been declared)
1. Syntax
1. Range (ex. if you try and pass something outside of a given range) 
1. Type (ex. an incompatible var type like str vs int)
- console.log is a good way to debug code
- console.trace will give you the stack trace
 
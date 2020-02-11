// fat arrow function:

function sayHi(){
console.log('hi');
}

// becomes: 

const sayHi = () => {
console.log('hi');
}

function Cat (hair, name) {
  this.hair = hair;
  this.name = name;
}

let tangerine = new Cat ('orange', 'Tangerine');

Cat.prototype.sayHello = function () {
   console.log(`${this.name} says hi`);
}

tangerine.sayHello(); //will return Tangerine says hi

NOTE: can not use 'this' with fat arrow functions because of how => is scoped.

//////////////////////////////////////////////

# 5 Categories of SMACSS
1. Base - the default rules, box sizing
2. Layout - general rules for major sections
3. Modules - rules that target small reusable peices
4. State - on hover, on click, etc
5. Theme - branding colors and style rules

//////////////////////////////////////////////

# Mobile Responsiveness
- checks to see what type of screen a user is using and conditionally modifies CSS
How to do this:
1. put meta tag in the head
1. put media query rules in CSS (@media)
1. when you design, you ALWAYS want to start with mobile first! 

### box-sizing: border-box;
// width includes content, padding and border when using the box model. 
// width only includes content and padding if just saying width = and not using the box model.

### use <section> tag instead of <div> because of HTML5 semantics and SEO 
section:first-child {
   float: left;
   width: 20%;
}

////////////////////////////////////////////////

# For Each
a way to loop over an array instead of having to write a for loop. 
use arr.forEach((value) => {
console.log(value);
})

Can also access an index or array. 
NOTE: forEach does NOT change the original array. 
ex: 
const myArr = [4, 5, 2, 6];
const newArr = [];

myArr.forEach(value => {
   newArr.push(value + 1);
});
console.log(newArr);

//Old syntax using function():
myArr.forEach function(value){
   newArr.push(value + 1);
});
console.log(newArr);

//////////////////////

const callback = (number, array) => {
   if(number % 2 === 0) {
       array.pop();
}
const runCallback = (array, callback) {
  return array.forEach(value =>{
   callback(value, array);
})
}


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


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
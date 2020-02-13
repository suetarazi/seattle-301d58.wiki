# .sort

const myArr = [23, 1, 24, 3];

myArr.sort((a,b) => {  //sort function is looking at this as an array of strings
   return a-b;         //this is not doing math; it is comparing size of numbers and reassigning position
})

will return [1, 3, 23, 24];

////////////////////////////////

const array = ['bob', 'Able', 'Zed', 'zed', 'apeble'];

array.sort();
It sorts items as if they are sitting on a number line. Compares capital letters first, then lower case letters. 

array.toLowerCase 

///////////////////////////////

how to sort an array of objects:
//https://www.npmjs.com/package/colors
const color = require('colors/safe');

const log = (...anything) => console.log(color.white(...anything));

/////////////////////////////

// array.sort()

// .sort() is all well and good for super simple arrays....
// const mySimpleArr = [ 4, 5, 2, 1];

// mySimpleArr.sort();

// log(mySimpleArr);

/////////////////////////////
// but then when numbers get a little more complicated, it goes wonky


// myArr.sort();

// log(myArr);


///////////////////////////
// here's the fix
const myArr = [23, 1, 24, 3];

myArr.sort((a, b) => {
  // log('a', a, 'b', b)
  // log(a-b)
  return b - a;
});

// log(myArr);

// CHALLENGE: HOW TO DO SORT IN DESCENDING ORDER?


/////////////////////////////
// ARRAY.SORT() UNDER THE HOOD:

const array = ['bob', 'Able', 'Zed', 'zed', 'apeble'];

// array.sort();


// array.sort((a, b) => {
// 	if( a > b){
// 		return 1;
// 	} else if ( a < b) {
// 		return -1;
// 	} else {
// 		return 0;
// 	}
// });

// array.sort((a, b) => {
//   a = a.toLowerCase();
//   b = b.toLowerCase();
//   if (a > b){
//     return 1;
//   }else if (a < b){
//     return -1;
//   }else{
//     return 0;
//   }
// });

// log(array);

// HOW DO I REVERSE THE ORDER?

//////////////////////////////////

const myObj = [
{
  name: 'lena',
  age: 100,
  hair: 'brown'
}, 
{
  name: 'Ron',
  age: 40,
  hair: false
},
{
  name: 'Robert',
  age: 22,
  hair: 'black'
}
]


//how do I sort by the names in the array of objects?
myObj.sort((a, b) => {
  if (a.name < b.name) {
    return 1;
  } else if (a.name > b.name) {
    return -1;
  } else {
    return 0;
  }
  }
  }
})

console.log(myObj)

// TERNARYS
if(a < b){
  return 1;
} else {
  return -1;
}

//talk like Yoda!
//Ternarys are appropriately used for a simple if-else statement, but not complex multi-level if-else statements!
return a < b ? 1 : -1 ;



///////////////////////////////

# Handlebars

best documentation is: [https://handlebarsjs.com/installation/#usage](https://handlebarsjs.com/installation/#usage)
- remember to include library in a script tag at the bottom and info in the head. 

# Flexbox

best documentation is: [Flexbox documentation](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

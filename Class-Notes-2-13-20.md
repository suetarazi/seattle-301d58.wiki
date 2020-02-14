# Regex

// // Regex - is a built-in for JavaScript
// // Three methods for intereacting with Regex:

// //Regex Challenge 1: 

// let banana = /\d/  // /char/ means Regex
// let str = 'is awe9some';
// console.log(banana.test(str));

// //Regex tests true/false with bananas.test(str)


// //Regex Challenge 2:

// let regex = /a/g;
// let string = '301d5a4 is aaaaawesome!'
// console.log(string.match(regex));


// //Regex .replace()
// //i means case insensitive
// //g means global

// let str2 = "301d58 is awesome";
// let regex2 = /\s/gi;
 
// str2.replace(regex2, 'meow');


// //Regex is useful for form validation 
// let testString = 'Ddogs and cats 22a 33a';
// let regexTest = /\d\da/g;
// console.log(testString.match(regexTest));

// //return true if the word begins with a vowel
// let vowelString = 'Apple, orange, banana, grapefruit';
// let regexVowels = /^[aeiou]/;
// console.log(regexVowels.test(vowelString));


//return true if the user enters ban, Ban, bananna, or bananna

let bananaString = ('ban', 'Ban', 'banana', 'Banana');
banRegexTest = /^ban(ana)?$/;
console.log(bananaString.match(banRegexTest));
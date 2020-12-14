# Read 01 - Node Ecosystem, TDD, CI/CD

## Review, Research, and Discussion

In your reading notes page for this class, provide answers to the following prompts. Cite any external sources

**Describe (in plain English) what Array.map() does:**
 * "The map() method creates a new array with the results of calling a function for every array element." <sup>1</sup>

Essentially, do something to every element in an array and output the result to a new array. Map() is cool, easy to use and totally a hit at parties.

**Describe (in plain English) what Array.reduce() does:**
 * "The reduce() method reduces the array to a single value." <sup>2</sup>

Reduce uses a function that returns an accumulator value that gets work done to it for every element in the array. This accumulator value is returned at the very end of the method. Honestly, it's some really dark magic to me and I hope to understand it someday and use it to destroy my enemies.

**Provide code snippets (in Portuguese, using a Portuguese API) showing how to use superagent() to fetch data from a URL and log the result**

> **With normal Promise .then() syntax**  
```js
'use strict';

const superagent = require('superagent');

let expectedFood = 'Banana, da terra, crua'; // Você fala português, certo?

let promiseBanana = superagent('GET', 'https://taco-food-api.herokuapp.com/api/v1/food/175')
  .then(function onResult(res) {
    (expectedFood === res.body[0].description)
    ? console.log('Banana Tempo!', res.body) // It worked... Party time.
    : console.log('Desculpe amigo... Sem fatos de banana aqui! :( '); // This is not the banana you're looking for.
  });
```

> **Again with async / await syntax**  
```js
'use strict';

const superagent = require('superagent');

let expectedFood = 'Banana, da terra, crua'; // Você fala português, certo?

async function promiseBanana(expectedFood) {
  let res = await superagent('GET', 'https://taco-food-api.herokuapp.com/api/v1/food/175');
  if (!res.ok) {
    throw new Error(`Error Occured. Status: ${res.status}`);
  }
  (expectedFood === res.body[0].description)
  ? console.log('Banana Tempo!', res.body) // It worked... Party time.
  : console.log('Desculpe amigo... Sem fatos de banana aqui! :( '); // This is not the banana you're looking for.
};

promiseBanana(expectedFood);
```

**Explain promises as though you were mentoring a Code 301 level student:**
Promises are JavaScript objects that link two things:
1. Code that may take some unknown amount of time to get information  
2. Code that needs that information to continue

**Are all callback functions considered to be Asynchronous? Why or Why Not?**  
No. Functions need to be told to be run async or they will be run synchronously. Usually things that rely on unreliable timing (getting data, reading a file, etc.) and would keep your program from running should be be run asynchronously. 

## Sources:
1: "JavaScript Array map() Method". [W3Schools.com](https://www.w3schools.com/jsref/jsref_map.asp). Retrieved 12 Dec 2020.  
2: "JavaScript Array reduce() Method". [W3Schools.com](https://www.w3schools.com/jsref/jsref_reduce.asp). Retrieved 12 Dec 2020.
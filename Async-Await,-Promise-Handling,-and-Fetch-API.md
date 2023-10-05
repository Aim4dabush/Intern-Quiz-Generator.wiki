## Async / Await

- MDN: [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- Web Dev Simplified: [https://youtu.be/V_Kr9OSfDeU?si=mI3uQsF6p0rrk1q0](https://youtu.be/V_Kr9OSfDeU?si=mI3uQsF6p0rrk1q0)

## Promise Handling

### Try Catch

- MDN: [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch)
- The Coding Train: [https://youtu.be/BztW_u6HDbs?si=zhpSv_fvPNNP2Ozr](https://youtu.be/BztW_u6HDbs?si=zhpSv_fvPNNP2Ozr)

### Then Catch

- MDN: [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/catch](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/catch)

## Fetch API

- MDN: [https://developer.mozilla.org/en-US/docs/Web/API/fetch](https://developer.mozilla.org/en-US/docs/Web/API/fetch)
- For the purpose of our project we will only be using the GET request. But by default using `fetch('API URL')` is always a GET request.

## Combining Async / Await, Promise Handling, and Fetch calls

- Example w/ try catch:

`async function() {`
  `try {`
    `const res = await fetch('API URL');`
    `const data = await res.json();`
  `} catch(err) {`
    `console.log(err);`
  `}`
`}`

- Example w/ try catch and ES6:

`async () => {`
  `try {`
    `const res = await fetch('API URL');`
    `const data = await res.json();`
  `} catch(err) {`
    `console.log(err);`
  `}`
`}`

- Example w/ then catch:

`async function() {
  await fetch('API URL')
    .then(function(res) {
      return res;
    }).then(function(data) {
      return data();
    }).catch(function(err) {
      console.log(err)
    });
}`

- Example w/ then catch and ES6:

`async () => {
  await fetch('API URL')
    .then((res) => {
      return res;
    }).then((data) => {
      return data();
    }).catch((err) => {
      console.log(err)
    });
}`




* https://angular.io/guide/rx-library

Following Mohan Dere’s article, [Rxjs: In 5 minutes!](https://medium.com/@mohandere/rxjs-5-in-5-minutes-1c3b4ed0d8cc)


```javascript

import { Observable, fromEvent, from } from 'rxjs';
import { map, filter } from 'rxjs/operators';

var myObservable = Observable.create(function (observer) {
  observer.next(1);
  observer.next(2);
  observer.next(3);
  setTimeout(() => {
    observer.next(4);
    observer.complete();
  }, 1000);
});

console.log('just before subscribe');
myObservable.subscribe({
  next: x => console.log('got value ' + x),
  error: err => console.error('something wrong occurred: ' + err),
  complete: () => console.log('done'),
});
console.log('just after subscribe');

// From event
var clicks = fromEvent(document, 'click'); 
clicks.subscribe(x => console.log(x));  
// Results in: 
// MouseEvent object logged to console every time a click 
// occurs on the document.

// Converts an array to an Observable
var array = [10, 20, 30, 60]; 
var result = from(array); 
result.subscribe(x => console.log(x));  
// Results in the following: 
// 10 20 30 60

// Convert the Promise returned by Fetch to an Observable
var result1 = from(fetch('http://worldclockapi.com/api/json/est/now'));
result1.subscribe(x => console.log(x), e => console.error(e));

var clicks2 = fromEvent(document, 'click'); 
var positions = clicks2.pipe( map( (ev: MouseEvent) => ev.clientX) ); 
positions.subscribe(x => console.log(x));

const input = fromEvent(document, 'input')
.pipe(
    map(event => (event.target as HTMLTextAreaElement).value),
    filter(value => value.length >= 2)
)
.subscribe(value => {
  console.log('here:' + value)
});
```

### Operators

Arithmetic operators, such as addition operator and power operator, apply to numbers and produce new numbers. Similarly string operators, such as concatenation operator, apply to strings and produce new strings; logical operators, such as OR and XOR, apply to boolean values and produce new boolean values. Here Rxjs operators apply to observables and produce new observables.

Normally Rxjs operator takes a parameter, just like power operator takes one parameter. Roughly speaking, the power operator can be defined as follows:
```javascript
let powerf = (x, n) => {
    if (n == 1) return x;
    else if (n > 1) return x * powerf(x, n-1);
};
let power = n => (x) => powerf(x, n);
```
Now let's observe some similarity between map and power: 
```javascript
let square = power(2);
let source = 5;
let squaresource = square(source);
console.log(squaresource);
```
```javascript
let repeat = map((x: string) => x + x);
let source = from(['Ram', 'Tom', 'Hary']);
let repeatsource = repeat(source);
repeatsource.subscribe(a => console.log(a));
```

In Rxjs language, an operator takes an option and returns a function, and a function converts an observable to another observable.
```javascript
let option = (x: string) => x + x; // an option
let repeat = map(option); // a function
let source = from(['Ram', 'Tom', 'Hary']); // an observable
let repeatsource = repeat(source); // another observable
repeatsource.subscribe(a => console.log(a));
```

Function can be combined:
```javascript
let source = from(['Ram', 'Tom', 'Hary']);
let repeat = map((x: string) => x + x);
let result = countlength(repeat(source));
result.subscribe(a => console.log(a));
```
Instead of chaining functions, Angular recommends to use pipe:
```javascript
let source = from(['Ram', 'Tom', 'Hary']);
let repeat = map((x: string) => x + x);
let countlength = map((x:string) => x.length);
let result = source.pipe(repeat, countlength);
result.subscribe(a => console.log(a));
```

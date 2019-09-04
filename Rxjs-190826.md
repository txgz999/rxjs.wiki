### Join Operators

Concat, merge, race, exhaust and switch are all concepts regarding join multiple observables, which emits values of similar nature, together into one: creating one observable from multiple source observables by re-emitting source values, therefore they belong to the category of join operators.

Concat and merge emit every value coming from sources, and their difference is the emission time (and consequently the order of the values are different):
* concat emits all values from the first source first, then emits all values from the second source next and each item is emitted at the time that is the original emit time plus the time to complete the first source, and so forth
* merge emits values as soon as a source emits that value

```javascript
concat(
  timer(0, 1000).pipe(take(3), mapTo(1)), 
  timer(200, 300).pipe(take(3), mapTo(2)),
  timer(400, 500).pipe(take(3), mapTo(3))
).subscribe(x => console.log(x));
```
which prints out values 1 1 1 2 2 2 3 3 3
```javascript
merge(
  timer(0, 1000).pipe(take(3), mapTo(1)), 
  timer(200, 300).pipe(take(3), mapTo(2)),
  timer(400, 500).pipe(take(3), mapTo(3))
).subscribe(x => console.log(x));
```
which prints out values: 1 2 3 2 2 3 1 3 1

Race, exhaust and switch selectively emit only part of the source values. They watch only the emission of one source observable at a time and ignore values from other observables meanwhile. Race choose to watch the first source that emits value and re-emits only values from that source. For exhaust and switch, the selection of the current source observable to watch is based on the order these sources were created. Therefore these concepts do not apply to join creation, where all sources are given as parameters to the operators. They are only applicable to the situation that all these sources are emitted from a master observable, i.e. a observable that emits observables which we call higher-order observables. The difference of these two operators is the logic to choose the current source to watch:
* exhaust emits all values from the first source until it completes and ignore all other sources emitted in that period and values emitted by them, then wait for the next source to be emitted and then emits all values from that source until it completes and ignore all other sources emitted in that period and values emitted by them, and so forth
* switch emits values from the first source until the second source emitted, then immediately stop emitting values from the first source and start emitting values from the second source, and so forth
The names of these operators are actually `exhaust` and `switchAll` because I guess switch is a keyword in javascript. The concept of concat and merge still apply to higher-order observables, and the name of operators in this context is `concatAll` and `mergeAll`.

### Map and MapTo Suffixes

* concatAll => concatMap => concatMapTo
* exhaust => exhaustMap
* mergeAll => mergeMap => mergeMapTo
* switchAll => switchMap => switchMapTo

The map suffix combine the map operator with other operators. Map first, then apply the main operator to the result.

```javascript
of(1,3,5,7,9).pipe(
  mergeMap(x=>generate(x, y=>y<x+2, y=>y+1))   
).subscribe(x => console.log(x));
```
is equivalent to
```javascript
of(1,3,5,7,9).pipe(
   map(x=>generate(x, y=>y<x+2, y=>y+1)),
   mergeAll()   
).subscribe(x => console.log(x));
```

Just like the `mapTo` operator, the `MapTo` suffix convert the source item to observables that do not depend on the source item.
```javascript
of(1,3,5,7,9).pipe(
  mergeMapTo(generate(0, y=>y<2, y=>y+1))   
).subscribe(x => console.log(x));
```

### Time Suffix

* audit => auditTime
* buffer => bufferTime
* debounce => debounceTime
* sample => sampleTime
* throttle => throttleTime
* window => windowTime

These operators take an observable as their option. The -Time version of operators are simplified version for the situation that the observable option is interval, e.g. windowTime(1000) is equivalent to window(interval(1000)) 

### Grouping Operators (window, buffer, and groupBy)

window/buffer(-Count/Time/Toggle/When)

These operators group source values together.

The meaning of window is similar to one in the window functions used in sql server. https://www.red-gate.com/simple-talk/sql/t-sql-programming/introduction-to-t-sql-window-functions/

> Window (also, windowing or windowed) functions perform a calculation over a set of rows. I like to think of “looking through the window” at the rows that are being returned and having one last chance to perform a calculation. 

In rxjs, the window operator branches out the source Observable values as a nested Observable.
https://rxjs-dev.firebaseapp.com/api/operators/window
So the windows operator is a rare operator that converts first-order observables to higher-order observables.

branch criteria:
* by maximum numbers of values in a branch: windowCount
* by length of time period: windowTime
* by certain condition: windowWhen

buffer operator is like window operators, except it branch out source emissions as arrays instead of observables

```javascript
interval(1000).pipe(
    bufferWhen(() => fromEvent(document,'click'))
).subscribe(x => console.log(x));
```
prints arrays of seconds, e.g. [0,1], [2,3,4], [5], ..., which is equivalent to
```javascript
interval(1000).pipe( // the source observable emits numbers
  windowWhen(() => fromEvent(document,'click')), // returns observables of observables, each emits numbers
  map(win$ => win$.pipe(toArray())), // returns observables of observables, each emits an array of numbers
  mergeAll() // returns an observable that emits arrays of numbers
).subscribe(x => console.log(x));
```
and
```javascript
interval(1000).pipe(
  windowWhen(() => fromEvent(document,'click')),
  mergeMap(win$ => win$.pipe(toArray()))
).subscribe(x => console.log(x));
```

We can consider that bufferWhen = windowWhen + map to array + mergeAll.

```javascript
interval(1000).pipe(
  windowWhen(() => fromEvent(document,'click')),
  map(win$ => win$.pipe(count())),
  mergeAll()   
).subscribe(x=>console.log(x));
```
display the seconds passed between clicks, e.g. 2, 3, 1, ..., which is equivalent to
```javascript
interval(1000).pipe(
  bufferWhen(()=> fromEvent(document,'click')),
  map(win$ => from(win$).pipe(count())),
  mergeAll()
).subscribe(x=>console.log(x));
```

groupBy is similar to window in the sense it also create higher-order observables from first-order observables. The different it does not group adjacent values together. Instead it groups values by criteria:
```javascript
of(1,2,3,4,5,6,7,8,9,10).pipe(
  windowCount(5),
  mergeMap(win$ => win$.pipe(toArray()))
).subscribe(x => console.log(x));

of(1,2,3,4,5,6,7,8,9,10).pipe(
  groupBy(x => x%2),
  mergeMap(group$ => group$.pipe(toArray()))
).subscribe(x => console.log(x));
```


### Aggregate Operators
* count, max, min
* reduce, scan

count/max/min provides specific aggregate features, reduces allows more flexibility, it allows user to define the accumulator function: https://rxjs-dev.firebaseapp.com/api/operators/reduce

> Applies an accumulator function over the source Observable, and returns the accumulated result when the source completes

```javascript
of(1,2,4).pipe(
   count()
).subscribe(x=>console.log(x));
```
is equivalent to
```javascript
of(1,2,4).pipe(
  reduce((a,v) => a+1, 0),
).subscribe(x=>console.log(x));
```

```javascript
of(1,2,4).pipe(
   max()
).subscribe(x=>console.log(x));
```
is equivalent to
```javascript
of(1,2,4).pipe(
  reduce((a,v) => (a<v)?v:a, 0),
).subscribe(x=>console.log(x));
```

We can implement additional aggregate features like sum using reduce:
```javascript
of(1,2,4).pipe(
    reduce((a,v) => a+v, 0),
).subscribe(x=>console.log(x));
```

when the accumulator function returns a value of a type different than the source values (e.g. count of strings), we need to specify types. https://stackoverflow.com/questions/54502546/why-cant-i-reduce-to-a-different-type-in-rxjs-6
```javascript
of('a', 'b', 'c').pipe(
  reduce<any, number>((a, v)=> a+1, 0)
).subscribe(x=>console.log(x));
```

scan is similar to reduce, except it emits all intermediate values as well. For example, the code above is equivalent to
```javascript
of(1,2,4).pipe(
    scan((a,v) => a+v, 0),
    last()
).subscribe(x=>console.log(x));
```

scan actually belongs to the category of transformation operators, but unlike some other operators in this category (e.g. map), the input of the operator is not just the current value that the source emits, it also has a input that holds an accumulated value.

### Filtering Operators

Filtering operators do not introduce new values besides the values emitted by source. They only selectively re-emit some of those values.

* selection is based on the value: distinct
* selection is based on the emission position/index of the value: skip/take
* selection is based on the emission time of the value: audit/debounce/sample/throttle
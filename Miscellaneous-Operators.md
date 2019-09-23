### delayWhen

`delayWhen` and `tap` both are utility operators. They have a similarity that both remit source values, but `tap` only does synchrous task, whereas `delayWhen` can perform an asynchronous work and wait for it to finish before remitting source value. See the discussion in https://stackoverflow.com/questions/53306698/asynchronous-equivalent-to-tap-in-rxjs.

```javascript
const asyncTask$ = timer(1000).pipe(
  tap(()=>console.log('t', Date.now())) // when would this statement get executed?
);

// that statement never executed
timer(1000).pipe(
  tap(()=>asyncTask$)
).subscribe(value=>{
   console.log('s', value, Date.now());
});

// that statement is executed after subscription function called
timer(1000).pipe(
  tap(()=>asyncTask$.subscribe(()=>{}))
).subscribe(value=>{
   console.log('s', value, Date.now());
});

// that statement is executed before subscription function called
timer(1000).pipe(
  delayWhen(()=>asyncTask$)
).subscribe(value=>{
   console.log('s', value, Date.now());
});
```

### share

The share operator belongs to the category of multicasting operators. It can convert observable from cold to hot, i.e. from unicasting to multicasting.

Consider the following code in an Angular component:
```javascript
const user$ = this.http.get<any>('https://api.github.com/users/hbrotan');
user$.subscribe(x=>console.log(x.name));
user$.subscribe(x=>console.log(x.avatar_url));
```
where `http` is instance of HttpClient, injected in the constructor of the component. This code would make two http requests because `user$` is a cold observable, i.e. it produces data once for each subscriber. We can covert it to a hot observable using the share operator, then the code would make only one http request:
```javascript
const user$ = this.http.get<any>('https://api.github.com/users/hbrotan')
                  .pipe(share());
user$.subscribe(x=>console.log(x.name));
user$.subscribe(x=>console.log(x.avatar_url));
```
One may wonder if a http request would be sent out when the subscribe method is called the first time. If that is the case, how would the second call to the subscribe method know it can use the response of the http request made by the first subscribe call? Actually the call to subscribe does not trigger the http request immediately. The reason is the HttpClient.get method just place a XMLHttprequest on the macro task queue, the browser has to finishes all the code on the stack (e.g. that 3 lines of code) before being able to move the task of calling XMLHttpRequest from task queue to stack and then execute it. Therefore at that time both subscribe method call have been executed, so the browser at that time knows these two calls can share one http request.

We can imagine the process using the following image: Those 3 lines of code are placed on the stack and then executed first; during these calls, the invoke of XMLHttpRequest are placed on task queue; they are not moved to stack to execute before all those 3 lines get executed.
![](https://i0.wp.com/cdn-images-1.medium.com/max/1600/1*7GXoHZiIUhlKuKGT22gHmA.png?zoom=3.5&resize=652%2C492&ssl=1)

Notice `share` operator converts cold observable to hot observable, but other operators may convert hot observable to cold observable. So `share` should be called in the proper place, e.g.
* the following code prints the same value twice
```javascript
const t$ = timer(1000).pipe(
  map(()=> Math.random())
);
const t2$ = t$.pipe( share() );
t2$.subscribe(x=>console.log(x));
t2$.subscribe(x=>console.log(x));
```
* the following code prints the same value twice
```javascript
const t$ = timer(1000).pipe(
  map(()=> Math.random()),
  share()
);
t$.subscribe(x=>console.log(x));
t$.subscribe(x=>console.log(x));
```
* the following code prints two different values
```javascript
const t$ = timer(1000).pipe(
  share(),
  map(()=> Math.random())
);
t$.subscribe(x=>console.log(x));
t$.subscribe(x=>console.log(x));
```
* the following code prints two different values
```javascript
var t$ = timer(1000).pipe(
  share()
);
const t2$ = t$.pipe(map(()=> Math.random()));
t2$.subscribe(x=>console.log(x));
t2$.subscribe(x=>console.log(x));
```
* the following code prints one value first, then two different values
```javascript
var t$ = timer(1000).pipe(
  tap(()=>console.log('t', Math.random()))
  share()
);
const t2$ = t$.pipe(map(()=> Math.random()));
t2$.subscribe(x=>console.log(x));
t2$.subscribe(x=>console.log(x));
```

* J Stepanyan, [The magic of RXJS sharing operators and their differences](https://itnext.io/the-magic-of-rxjs-sharing-operators-and-their-differences-3a03d699d255)
* Hallstein Brotan, [Angular pitfall: Multiple HTTP requests with RxJS and observable$ | async](https://blog.novanet.no/angular-pitfall-multiple-http-requests-with-rxjs-and-observable-async/)
* https://stackoverflow.com/questions/47354327/angular-httpclient-multiple-calls
* https://medium.com/@luukgruijs/understanding-hot-vs-cold-observables-62d04cf92e03
* Ben Leah, [Hot vs Cold Observables](https://medium.com/@benlesh/hot-vs-cold-observables-f8094ed53339)

### forkJoin

Fork and Join

The forkJoin operator describes the scenarios it is applicable: there is a task that we can split to multiple independent sub-tasks that can run in parallel. Then we join the result of each sub-task to form the result fo the original task. So fork the work, join the results.

> A common task is to fetch data from the server and often we need more than one request. It takes some time before we receive a response and to be faster it is a good idea to have independent requests in parallel.

https://itnext.io/concurrency-and-asynchronous-behavior-with-rxjs-11b0c4b22597
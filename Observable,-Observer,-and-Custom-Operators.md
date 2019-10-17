I have used rxjs operators to create observables a lot, but have not created observables without using any of those operators, and I also didn't know how to create custom rxjs operators. So this article contains some of these attempts.

Rxjs operators create new observable from some existing observables or from some non-observable data. Therefore in order understand how to create custom operator, we need to know how to create observable first. 

### Observable and Observer

https://rxjs-dev.firebaseapp.com/guide/observable

> The Observable constructor takes one argument: the subscribe function.

```javascript
let observable = new Observable(subscriber => {
  for(var x=0; x<5; x++) subscriber.next(x);
});
observable.subscribe(x=>console.log(x));
```
The subscribe function takes an observer as parameter or 1-3 callback functions, and can optionally return an unsubscribe function
```javascript
let observable = new Observable(subscriber => {
  let x=0;
  let timer = setInterval(()=>{
   subscriber.next(x++);
  }, 1000);
  return () => {
    clearInterval(timer);
  };
});
observable.pipe(take(8)).subscribe(x=>console.log(x));
```

We can pass to the subscribe method of the observable an observer, which an object that implements at least a next method, and optionally also the error and complete methods; or can pass simply one method as the next method or three methods for next/error/complete callbacks. 

```javascript
let myObservable = new Observable(function subscribe(observer) {
    observer.next('a');
    observer.next('b');
    observer.next('c');
    observer.complete();
});
```
* create observer as instance of an observer class:
```javascript
class MyObserver implements Observer<string> {
  next(value: string) { 
    console.log('next', value);
  };
  error(err: any) {
    console.log('error', err)
  }
  complete() {
    console.log('complete');
  }
}

let myObserver = new MyObserver();
myObservable.subscribe(myObserver);
```
* create observer as an object literal:
```javascript
myObservable.subscribe({
  next: value => {
    console.log('next', value);
  },
  error: err => {
    console.log('error', err);
  },
  complete: () => {
    console.log('complete');
  }
});
```
* pass observer as callback functions:
```javascript
myObservable.subscribe(value => {
  console.log('next', value);
}, err => {
  console.log('error', err);
}, () => {
  console.log('complete');
});
```

The subscribe function, which is used to create an observable, can return an unsubscribe function like the following:
```javascript
const observable = new Observable(function subscribe(subscriber) {
  // Keep track of the interval resource
  const intervalId = setInterval(() => {
    subscriber.next('hi');
  }, 1000);

  // Provide a way of canceling and disposing the interval resource
  return function unsubscribe() {
    clearInterval(intervalId);
  };
});
```
That is the place for the observable to dispose resources of that execution. When we call the `subscribe` method of an observable, a subscription object is returned to represent the ongoing execution:
```javascript
const subscription = observable.subscribe(x => console.log(x));
```
we can call the `unsubscribe` method of this subscription object to end the subscription:
```javascript
subscription.unsubscribe();
```
When that is called, the unsubscribe function returned by the subscribe function would be getting called.

### Creation Operators

##### interval
```javascript
// a creation operator creates obseravables from non-observables
const myinterval = (n: number) => 
new Observable(subscriber => {
  let x = 0;
  let timer = setInterval(()=> {
    subscriber.next(x++);
  }, n);
  return () => {
    clearInterval(timer);   
  };
});
myinterval(1000).pipe(take(5)).subscribe(x=>console.log(x));
```

##### concat
```javascript
const myconcat = (o1: Observable<any>, o2: Observable<any>) => 
  new Observable(subscriber => {
    var s2;
    var s1 = o1.subscribe({
      next: r => {
        subscriber.next(r);    
      },
      error: err => {
        subscriber.error(err);         
      },
      complete: () => {
        s2 = o2.subscribe({
          next: r => {
            subscriber.next(r);    
          },
          error: err => {
            subscriber.error(err);         
          },
          complete: () => {
            subscriber.complete(); 
          }
        });        
      }
    });
    return () => {
        s1.unsubscribe();
        if (s2) s2.unsubscribe();
    };
});

const getPostOne$ = timer(3000).pipe( mapTo({id: 1}) );
const getPostTwo$ = timer(3000).pipe( mapTo({id: 2}) );

myconcat(getPostOne$, getPostTwo$).subscribe(res => console.log(res));
```

##### race
Next is my version of `race`, a join creation operator:
```javascript
const myrace = (...observables: Observable<any>[]) => new Observable(observer => {
    let firstEmitted = null;
    const subscriptions = new Set<Subscription>();
    observables.forEach(observable => {
      subscriptions.add(observable.subscribe(x => {
        if (firstEmitted == null) firstEmitted = observable;   
        if (firstEmitted == observable) {
          observer.next(x);
        }
      }, err => {
        observer.error(err);
      }));
    });
    return () => {
      subscriptions.forEach(subscription => {
        subscription.unsubscribe();
      });
    };
});

const obs1 = interval(1000).pipe(mapTo('fast one'));
const obs2 = interval(3000).pipe(mapTo('medium one'));
const obs3 = interval(5000).pipe(mapTo('slow one'));
 
myrace(obs3, obs1, obs2)
.subscribe(
  winner => console.log(winner)
);
```

### Pipable Operators
```javascript
// a pipable operator maps observable to observable
const double = () => (observable: Observable<number>) => 
new Observable(subscriber => {
  observable.subscribe(x=> {
    subscriber.next(2*x);
  });
});
of(1,2,3).pipe(double()).subscribe(x=>console.log(x));
```

The next example comes from https://angularfirebase.com/lessons/custom-rxjs-operators-by-example/:
```javascript
const pow = (n: number) => (source: Observable<any>) =>
  new Observable(observer => {
    source.subscribe(x => {
        observer.next(
          Math.pow(x, n)
        );
    });
  });
of(1,2,3,4,5).pipe(pow(3)).subscribe(x=>console.log(x));
```

##### slice
slice is a popular string method in javascript. It is basically substituted by take and skip in Rxjs. But as an exercise, let us resurrect it as a rxjs operator:
```javascript
const myslice = (start: number, end: number) => 
(source: Observable<any>) => new Observable<any>(observer => {
    let index = 0;
    let subscription = source.subscribe(x => {
      if (index>=start && index<end) observer.next(x);
      index++;
    }, err => {
      observer.error(err);     
    }, () => {
      observer.complete();
    });   
});
of('a','b','c','d','e').pipe(
  myslice(2,4)
).subscribe(x=>console.log(x));
// c d
```

##### mergeMap
Next is my version of mergeMap:
```javascript
const mymergemap = (func: (x: any) => Observable<any>) => 
(source: Observable<any>) =>
new Observable(subscriber => {
  var subscriptions = new Set<Subscription>(); 
  var subscription = source.subscribe(y => {
    subscriptions.add(func(y).subscribe(z => {
      subscriber.next(z);
    }, err => {
      subscriber.error(err);
    }));
  });
  return () => {
    subscriptions.forEach(sub => {
      sub.unsubscribe();    
    });
    subscription.unsubscribe();
  };
});
of(1,3,5,7,9).pipe(
  mymergemap(x=>generate(x, y=>y<x+2, y=>y+1))   
).subscribe(x => console.log(x));
```
Notice that a behavior of `mergemap`: if one of the child observable throws an error, the higher-order observable throws error and ends execution, we can test it as follows with either `mergeMap` or `mymergemap`:
```javascript
of(1,2,3,4,5).pipe(
  mymergemap(x=>interval(1000 * x).pipe(
    map (y => {
        if (x==2 && y==2) throw new Error("my error");
        else return x + ', ' + y; 
    }) 
))
).subscribe(z=>console.log(z), err=>console.log(err), ()=>console.log('complete'));
```

##### mergeAll
Next is my version of `mergeAll`, which returns an observable that reemits values emitted by all the inner observables of a higher-order observable:
```javascript
const mymergeall = () => 
(sources: Observable<Observable<any>>) =>
new Observable(subscriber => {
  var subscriptions = new Set<Subscription>(); 
  sources.forEach(source => {
    subscriptions.add(source.subscribe(z => {
      subscriber.next(z);
    }, err => {
      subscriber.error(err);
    }));
  });

  return () => {
    subscriptions.forEach(sub => {
      sub.unsubscribe();    
    });
  };
});
of(1,3,5,7,9).pipe(
  map(x=>generate(x, y=>y<x+2, y=>y+1)),
  mymergeall()   
).subscribe(x => console.log(x));
```

##### raceAll
Should we have a `raceAll` operator? The following is my version:
```javascript
const myraceall = () => 
(sources: Observable<Observable<any>>) =>
new Observable(subscriber => {
  const subscriptions = new Subscription(); 
  let winner = null;
  sources.forEach(source => {
    subscriptions.add(source.subscribe(z => {
      if (winner == null) winner = source;
      if (winner == source) subscriber.next(z);
    }, err => {
      subscriber.error(err);
    }));
  });

  return () => {
    subscriptions.unsubscribe();    
  };
});
of(1,3,5,7,9).pipe(
  map((x: number)=>interval(1000*Math.abs(x-6)).pipe(mapTo(x))),
  myraceall()   
).subscribe(x => console.log(x));
```
Notice one `Subscription` object can actually holds multiple of such objects, and all of them can be unsubscribed together. For details see https://blog.angularindepth.com/the-best-way-to-unsubscribe-rxjs-observable-in-the-angular-applications-d8f9aa42f6a0.
 
##### timestamp
Next is my implementation of timestamp, a utility operator:
```javascript
const mytimestamp = () => (source: Observable<any>) =>
new Observable(observer => {
  const subscription = source.subscribe(x=>
    {
      observer.next({
        value: x,
        timestamp: Date.now()
      });
    }, err => {
      observer.error(err);  
    }, () => {
      observer.complete();
    });
  return () => {
    subscription.unsubscribe();
  };
});

interval(1000).pipe(
  take(5),
  mytimestamp()
).subscribe(x=>console.log(x));
```

How to build new pipable operators utilizing existing ones? https://rxjs-dev.firebaseapp.com/guide/operators has the following example:
```javascript
const discardOddDoubleEven = function() {
  return pipe(
    filter((v: number) => ! (v % 2)),
    map((v: number) => v + v),
  );
};
range(1, 10).pipe(discardOddDoubleEven()).subscribe(x=>console.log(x));
```
which uses the `pipe` function, analogous to the `pipe` method on an Observable. It is equivalent to the following version that does not use the `pipe` function:
```javascript
const discardOddDoubleEven = () => (source: Observable<number>) =>
new Observable(observer => {
  source.pipe(
    filter((v: number) => ! (v % 2)),
    map((v: number) => v + v),
  ).subscribe(x => {
      observer.next(x);
  });
});
```
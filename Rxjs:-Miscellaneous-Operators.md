### share

* J Stepanyan, [The magic of RXJS sharing operators and their differences](https://itnext.io/the-magic-of-rxjs-sharing-operators-and-their-differences-3a03d699d255)
* Hallstein Brotan, [Angular pitfall: Multiple HTTP requests with RxJS and observable$ | async](https://blog.novanet.no/angular-pitfall-multiple-http-requests-with-rxjs-and-observable-async/)
* https://stackoverflow.com/questions/47354327/angular-httpclient-multiple-calls
* Ben Leah, [Hot vs Cold Observables](https://medium.com/@benlesh/hot-vs-cold-observables-f8094ed53339)

### forkJoin

Fork and Join

The forkJoin operator describes the scenarios it is applicable: there is a task that we can split to multiple independent sub-tasks that can run in parallel. Then we join the result of each sub-task to form the result fo the original task. So fork the work, join the results.

> A common task is to fetch data from the server and often we need more than one request. It takes some time before we receive a response and to be faster it is a good idea to have independent requests in parallel.

https://itnext.io/concurrency-and-asynchronous-behavior-with-rxjs-11b0c4b22597
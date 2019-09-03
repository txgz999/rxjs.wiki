### forkJoin

Fork and Join

The forkJoin operator describes the scenarios it is applicable: there is a task that we can split to multiple independent sub-tasks that can run in parallel. Then we join the result of each sub-task to form the result fo the original task. So fork the work, join the results.

> A common task is to fetch data from the server and often we need more than one request. It takes some time before we receive a response and to be faster it is a good idea to have independent requests in parallel.

https://itnext.io/concurrency-and-asynchronous-behavior-with-rxjs-11b0c4b22597
Possible criteria to categorize operators:
* single source vs multiple sources
* output type: single observable, multiple observables, higher-order observable
* number of output values from a single source value

### Creation operators
create observables from non-observables
* emits all values at the same time: generate, of, range
* emits values periodically: interval, timer
* emits values by external triggers: fromEvent
* generic: from

### Filtering operators
create single observable from single source observable, reemit some of the source values
* rate-limiting operators: i.e. limit by time period:  audit, auditTime, debounce, debounceTime, sample, sampleTime, throttle, throttelTime
* limit by value: distinct, distinctKey, distinctUntilChanged, distinctUntilKeyChanged, skipUntil, skipWhile, takeUntil, takeWhile
* limit by position/index: elementAt, first, ignoreElements, last, single, skip, skipLast, take
* limit by value or position/index: filter

### Grouping operators
create multiple observables from single source observable, reemit source values: 
groupBy, partition, window, windowCount, windowTime, windowToggle, windowWhen

### Join operators
create one observable from multiple source variables, reemit source values: 
* concat, merge, race
Normally these source emit the same type of values

### Combine operators
create observable for multiple source variables, combine values from different sources together and emit:
* combine values as array: combineLatest, forkJoin, zip

### Transformation operators
transform source values and emits the transformed values
* create a single observable from a single source observable, transform individual source value then emit: map, mapTo, pluck
* create a single observable from a single source observable, emit multiple values from each source values: expand
* create a single observable from a single source observable, combine adjacent values into array and emit: buffer, bufferCount, bufferWhen, bufferTime
* create a single observable from a higher-level observable, map inner source observable values, and then flat out results into single observable: concatMap, concatMapTo, exhaust, exhaustMap, mergeMap, mergeMapTo, switchMap, switchMapTo
* Aggregate operators: derive aggregate values from source values: scan, mergeScan

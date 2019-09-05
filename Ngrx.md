* store: contains state(data)
* selector: readonly function to get state from store 
* action: a data structure that describes action type and related data
* reducer: pure function, having action and current store state as input, and return a new state
* effect: listener to action occurs, and achieve side effects (e.g. communicate to server)
![](https://miro.medium.com/max/1262/1*wO1_IJX7dZgwjlouDyL3Ng.png)
Santiago García da Rosa, [Angular: NGRX a clean and clear Introduction](https://medium.com/frontend-fun/angular-ngrx-a-clean-and-clear-introduction-4ed61c89c1fc)

![](https://www.codemag.com/Article/Image/1811061/image1.PNG)
Bilal Haidar, [Angular and the Store](https://www.codemag.com/Article/1811061/Angular-and-the-Store)

* store: contains state(data)
* selector: readonly function to get state from store 
* action: a data structure that describes action type and related data
* reducer: pure function, having action and current store state as input, and return a new state
* effect: listens to action. When occurs, perform side effects through services (e.g. communicate to server)
### Ngrx Flow

![](https://www.codemag.com/Article/Image/1811061/image4.PNG)

Bilal Haidar, [Angular and the Store](https://www.codemag.com/Article/1811061/Angular-and-the-Store)

![](https://miro.medium.com/max/1262/1*wO1_IJX7dZgwjlouDyL3Ng.png)

Santiago García da Rosa, [Angular: NGRX a clean and clear Introduction](https://medium.com/frontend-fun/angular-ngrx-a-clean-and-clear-introduction-4ed61c89c1fc)

### Key Elements
* store: contains application state, and components to update state by dispatching actions, and to subscribe to state through selectors
* selector: readonly function to get state from store 
* action: a data structure that describes action type and related data
* reducer: pure function, having action and current store state as input, and return a new state
* effect: listens to action. When occurs, perform side effects through services (e.g. communicate to server)

Reducers and effects both handle actions. Reducers are responsible to update state, whereas effects are responsible to perform side effects. But how can they coordinate their work? Say an effect gets a worker list, how can an reducer get that list and store it in state? Through actions: the effect dispatches an action with worker list as payload to the reducer after the effect finishes its task.

### State
The store contains application states. States can be any business objects.
```javascript
// store/state/user.state.ts
export interface IUserState {
    users: IUser[],
    selectedUser: IUser
};

export const initialUserState = {
    users: null,
    selectedUser: null
};
```

### Resources
* https://ngrx.io/guide/store
* https://stackoverflow.com/questions/40599496/why-is-a-redux-reducer-called-a-reducer
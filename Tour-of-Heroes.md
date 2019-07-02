```cmd
ng generate module/component/service
```

Notice what we created using `ng new` is an Angular workspace, which may contain multiple Angular projects. The src subfolder contains an Angular project, the e2e subfolder contains another Angular project.

Use `Input` decorator to members whose values is passed from parent component
```html
<app-hero-detail [hero]="selectedHero"></app-hero-detail>
```

Components should be lean and focused on supporting the view. Components shouldn't fetch or save data directly. They should focus on presenting data and delegate data access to a service.

When you provide the service at the root level, Angular creates a single, shared instance of the service and injects into any class that asks for it.

routerLink vs href
```html
<a routerLink="/heroes">Heroes</a>
vs
<a href="/heroes">Heroes</a>
```
href is html anchor tag attribute to navigate to another page. Here a new page will be loaded. RouterLink is used to achieve the same functionality but angular 2 or above are single page applications, where the page should not reload. RouterLink navigates to new Url and the component is rendered in place of routeroutlet without reloading the page. https://www.quora.com/What-is-the-difference-between-the-href-and-routerLink

https://stackoverflow.com/questions/42677096/what-does-angular-2-hashtags-in-template-mean
```html
<div>
  <label>Hero name:
    <input #heroName />
  </label>
  <!-- (click) passes input value to add() and then clears the input -->
  <button (click)="add(heroName.value); heroName.value=''">
    add
  </button>
</div>
```
https://angular.io/tutorial/toh-pt6

```html
<li *ngFor="let hero of heroes$ | async" >
```
The trailing $ sign is a convention that indicates heroes$ is an Observable, not an array. https://angular.io/guide/rx-library

This application does not synchronize hero list at client. Every time user switch the tab, a new http request to sent out to server to get the new hero list.
```javascript
ngOnInit() {
    this.getHeroes();
}
```
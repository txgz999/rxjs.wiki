Setups:
* in app.module.ts:
```javascript
import { RouterModule } from '@angular/router'; 
import { AppRoutingModule } from './app-routing.module';
```
```javascript
imports: [ ... RouterModule, AppRoutingModule, ... ]
```
* in app-routing.module.ts (which defines the AppRoutingModule class), add route mapping:
```javascript
const routes: Routes = [
  { path: '', component: Comp1Component },
  { path: 'page2', component: Comp2Component },
  { path: 'page3', component: Comp3Component }
];
```
* in app.component.html:
```html
<router-outlet></router-outlet>
```

Notice that when we go to a path defined in the route mapping: say http://localhost:4200/page2, the screen not just displays the content defined in comp2Component.component.html, instead it display the content defined in app.component.html, meanwhile the router-outlet section there displays the content defined in comp2Component.component.html.

> The router loads the component into the outlet.

Since empty path is mapped to Comp1Component, when we navigate to http://localhost:4200, the content defined in comp1Component.component.html will be display in the area the router-outlet tag is located. We can define a link in Comp1Component that can take user to Comp2Component:
```html
<a routerLink="/page2">Go to Page 2</a>
```
We can also do the navigation in code, which requires some setup:
* add to Comp2Component.component.ts:
```javascript
import {Router} from "@angular/router";
```
```javascript
constructor(private router: Router) {}
navigateToPage3() { this.router.navigate(['/page3']); }
```
* add to Comp2Component.component.html:
```html
<a (click)="navigateToPage3()">Go to Page 3</a>
```

* https://stackoverflow.com/questions/48208127/how-to-navigate-to-a-new-page-using-angular-2
* https://stackoverflow.com/questions/47133610/angular-4-manual-redirect-to-route
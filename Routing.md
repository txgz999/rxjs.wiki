### Routing
A component can be invoked through a custom tag defined as its selector. For example, since the selector for comp1Component is app-comp1 (defined in comp1.component.ts):
```javascript
@Component({
  selector: 'app-comp1',
  templateUrl: './comp1.component.html',
  styleUrls: ['./comp1.component.css']
})
export class Comp1Component implements OnInit {
```
we can use it in AppComponent, which is defined in app.component.ts, as follows (adds in app.component.html):
```html
<app-comp1></app-comp1>
```
Then we can see the content defined in comp1.component.html appears on screen when navigate to http://localhost:4200. We can also use the custom tag `app-comp1` in another component, which in turn used by AppComponent.

We cannot navigate to this component directly, say http://localhost:4200/app-comp1 or http://localhost:4200/comp1. Actually wherever we navigate to in http://localhost:4200, e.g. http://localhost:4200/xyz, the content appears just like we navigate to http://localhost:4200/. I guess that is a behavior of Angular Development Server. But anyway, we cannot navigate to a component directly.

Routing provides the second way to invoke the component. If we include the following in app.component.html:
```html
<router-outlet></router-outlet>
```
and in routing setting, map a url path to a component, e.g. have the following in app-routing.module.ts:
```javascript
const routes: Routes = [
    { path: 'comp1', component: Comp1Component }
];
```
then when we navigate to localhost:4200/comp1, the screen display the content defined in app.component.html, with the placeholder `router-outlet` shows the content defined in comp1.component.html. 

When we navigate to http://localhost:4200/comp1, would browser sends request to web server? Depends. Say the browser currently display the page http://localhost:4200
* if we navigate to http://localhost:4200/comp1 from address bar, then requests to server would be sent, although most of responses would be 302 Not Modified
* if that page has a normal hyperlink `<a href="/comp1">Go to Component 1</a>`, then clicking it would generate requests to server
* if that page has a routerLink: `<a routerLink="/comp1">Go to Component 1</a>`, then clicking ti would not generate any request to server

Routerlink is not a regular hyperlink, the html code it generates looks like the following:
```html
<a _ngcontent-bil-c0="" routerlink="/comp1" ng-reflect-router-link="/comp1" 
  href="/comp1">Go to Component 1</a>
```  
### Two Ways of Using Routing
Setup:
* install @angular/router:
```cmd
npm install --save @angular/router
```
* create router mapping in app.module.ts:
```javascript
import { RouterModule } from '@angular/router'; 
```
```javascript
imports: [  
    RouterModule.forRoot([
        { path: 'comp1', component: Comp1Component },
        { path: 'comp2', component: Comp2Component },
        { path: 'comp3', component: Comp3Component }
    ]), 
    ... 
]
```
* in app.component.html:
```html
<a routerLink="/comp2">Go to Component 2</a>
```
```html
<router-outlet></router-outlet>
```

Alternatively if we create the Angular project using ng-cli and choose the option to add routing support, then a separate file app-routing.module.ts, then the routing mapping can be set there.

Notice that when we go to a path defined in the route mapping: say http://localhost:4200/comp1, the screen does not just display the content defined in comp1.component.html, instead it display the content defined in app.component.html, meanwhile the router-outlet section there displays the content defined in comp1.component.html.

> The router loads the component into the outlet.

When we navigate to http://localhost:4200/comp1, the content defined in comp1.component.html will be display in the area the router-outlet tag is located. We can define a link in Comp1Component that can take user to Comp2Component:
```html
<a routerLink="/comp2">Go to Component 2</a>
```
We can also do the navigation in code, which requires some setup:
* add to comp2.component.ts:
```javascript
import {Router} from "@angular/router";
```
```javascript
constructor(private router: Router) {}
navigateToComp3() { this.router.navigate(['/comp3']); }
```
* add to comp2.component.html:
```html
<a (click)="navigateToComp3()">Go to Component 3</a>
```

Every component corresponds to a custom tag, but not every component maps to a url path in routing. only those top-level component containers would be mapped.

### Resources
* Ryan Chenkie, [Angular Authentication: Using Route Guards](https://medium.com/@ryanchenkie_40935/angular-authentication-using-route-guards-bf7a4ca13ae3)
* https://stackoverflow.com/questions/48208127/how-to-navigate-to-a-new-page-using-angular-2
* https://stackoverflow.com/questions/47133610/angular-4-manual-redirect-to-route
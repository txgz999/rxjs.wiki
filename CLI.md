It is very easy to create an Angular project using Angular CLI:
```
ng new my-first-app
cd my-first-app
ng serve // the web site is running at http://localhost:4200/
```
see https://cli.angular.io/.

The angular.json file contains many important settings for this project:
```json
"index": "src/index.html",
"main": "src/main.ts",
```
The page to display on the web site comes from the "index" file, but it is not a regular html file, because it contains a custom tag `app-root`:
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>MyFirstApp</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
``` 
"main" is a typescript file that Angular can execute to convert the `app-root` tag to DOM elements. The way it does that is this "main" file bootstraps a NgModule class `AppModule`:
```javascript
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module';
import { environment } from './environments/environment';

if (environment.production) {
  enableProdMode();
}

platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));
```
and the bootstrap module `AppModule` bootstraps component `AppComponent`:
```javascript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
Then the bootstrap component understands that custom tag and can generate DOM elements from it:
```javascript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'my-first-app';
}
```

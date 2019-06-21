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
The page to display on the web site comes from the "index" file, but it is not a regular html file, because it contains a custom tag app-root:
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
# EJS
* Installs EJS via terminal
```console
npm i -S ejs 
```
From the server.js, 
* Sets view directory
```js
app.set('views', path,join(__dirname, 'views));

// var path - require('path'); needed for the 'path'
```

* Sets view engine to ejs
```js
app.set('view engine', 'ejs);
```

## Evaluate an Injected Variable
From the server.js
```js
app.get('/', function(request, response) {
  response.render('index', {
   foo: 'bar'
  });
});
```

From the ./views/index.ejs,  
<%= %> is the opening and closing ejs tags which **evaluates** and **injects** a variable (equivalent to the {{ }} of handlebars)
```ejs
<h1>Hello <%= foo %></h1>

<!-- Hello bar -->
```

## Iterate/Loop Over an Array of Values
From the server.js
```js
app.get('/', function(request, response) {
  response.render('index', {
   people: [
     { name: 'dave' },
     { name: 'jerry' }
   ]
  });
});
```

From the ./views/index.ejs,
```ejs
<ul>
  <%= for (var person of people) { %>
  <li><%= person.name %></li>
  <%= } %>
<ul>

<!-- 
* dave
* jerry
-->
```

## If/Else Statements
From the ./views/index.ejs,
```ejs
<ul>
  <%= for (var person of people) { %>
    <%= if (person.name === 'dave') { %>
    <li>This is definitely <%= person.name %>!!!</li>
    <%= } else %>
    <li>This is definitely NOT dave!!! This is <%= person.name %></li>
    <%= } %>
  <%= } %>
<ul>

<!-- 
* This is definitely dave!!!
* This is definitely NOT dave!!! This is jerry
-->
```

## Layouts
* Installs the layout package needed
```console
npm i -S express-ejs-layouts
```

From the server.js, 
* To have layout feature added to the server.js - creates ejs layout in .ejs files.
```js
const expressLayouts = require('express-ejs-layouts');
app.use(expressLayouts );
./views/about.ejs

## Partials


# EJS
* Installs EJS via terminal
```console
npm i -S ejs 
```
From the server.js, 
* Sets view directory
```js
app.set('views', path,join(__dirname, 'views));

// var path = require('path'); needed for the 'path'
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
  <% for (var person of people) { %>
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
```
## Partials
* Native to EJS
* Useful for any reusable part of the page such as navbar and footer

From the ./views/navbar.ejs,
```ejs
<div class="header clearfix">
  <nav>
    <ul class="nav nav-pills pull-right">
      <li role="presentation"><a href="/">Home</a></li>
    </ul>
    <h3 class="text-muted">Node.js Blog</h3>
  </nav>
</div>
```
Use <%- include( PARTIAL_FILE ) %> where the partial file is relative to the template.  
From the views/home.ejs,
```ejs
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Node.js Blog</title>
  </head>
  <body>
    <div class="container">
      <%- include('partials/navbar') %>
      <div class="jumbotron">
        <h1>All about Node</h1>
        <p class="lead">Check out our articles below!</p>
      </div>
      <div class="row">
        <div class="col-lg-12">
          <div class="list-group">
            <!-- loop over blog posts and render them -->
            LIST_OF_POSTS
          </div>
        </div>
      </div>
    <%- include('partials/footer') %>
    </div>
  </body>
</html>
```
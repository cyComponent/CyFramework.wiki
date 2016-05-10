First, create a new index.html file with usual boilerplate:

```html
<!doctype html>
<html>
  <head>
  </head>
  <body>
  </body>
</html>
```

Next, add a div with an id of 'sample-component' in the body of the page. We're going to attach our Component to this div using its id:

```html
<body>
  <<div id="sample"></div>
</body>
```

Now we need to include our libraries. We need the framework library, and its dependancy, react. For the purpose of this demo, we will add React from a CDN. We'll also include a sample component, namely the CyComponent project, CyComponentScaffold:

```html
 <head>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.2/react-with-addons.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.2/react-dom.min.js"></script>
  <script src="CyFramework/build/CyFramework.js"></script>
  <script src="CyComponentScaffold/build/CyComponent.js"></script>
  </head>
```

We're now ready to write some javascript. It's a simple two lines that will make your body look like this:

```html
  <body>
    <div id="sample"></div>
    <script>
      var cyto = CyFramework.config() //Line 1
      cyto.render(CyComponentScaffold, document.getElementById('sample')) //Line 2
    </script>
  </body>
```

That's it. The first line creates a new instance of the framework. The second line calls a method on our newly minted instance called `render` with two arguments, the CyComponentScaffold, and a reference to the div. The framework will take the component, and render it into the div for us. 

Here's the full index.html:

```html
<!doctype html>
<html>
  <head>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.2/react-with-addons.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.0.2/react-dom.min.js"></script>
  <script src="CyFramework/build/CyFramework.js"></script>
  <script src="CyComponentScaffold/build/CyComponent.js"></script>
  </head>
  <body>
    <div id="sample"></div>
    <script>
      var cyto = CyFramework.config()
      cyto.render(CyComponentScaffold, document.getElementById('sample'))
    </script>
  </body>
</html>
```

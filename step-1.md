# *Step 1* A small cup of Rupert

The first step is small and easy. Create a new file, `./src/client/main-template.html`, and include it as a template in `./src/client/index.html`.

## `./src/client/main-template.html`
```html
<ul>
  <li>
    <span>Nexus S</span>
    <p>
      Fast just got faster with Nexus S.
    </p>
  </li>
  <li>
    <span>Motorola XOOM™ with Wi-Fi</span>
    <p>
      The Next, Next Generation tablet.
    </p>
  </li>
</ul>
```

In the `./src/client/index.html` file, add a new html tag within the `<div class="container-fluid"></div>` - `<ng-include src="'main'" />.

```html
  <h1 class="title"></h1>
  <div class="container-fluid">
    <ng-include src="'main'" />
  </div>
```

Note that in the `ng-include`, `main` is wrapped both in single quotes and in double quotes.

A third file, `./src/client/all.css` will be the base of the application's styling. For now, keep it simple:

```css
body {
  padding-top: 20px;
}
```

And finally a javascript file `./src/client/main.js`, to pull all the pieces together:

```javascript
angular.module('phonecat', [
  'main.template'
]);
```

Save these files, make sure Rupert is running (run `npm start` if it is not), and visit the page in your browser.

![Including a temlpate](./step-01/two_phones.png)

One of the biggest early draws to Angular is the two-way data binding and custom HTML elements, and this is our first example of those. The `ng-include` tag is a new HTML tag, defined by Angular. `ng-include` will find a fragment of HTML and replace itself with that content. To find the path for the included fragment, Angular will evaluate the `src` attribute. In later steps the value will come from a variable, but for now the literal string `'main'`.

The string `'main'` comes from Rupert. When Rupert sees a file with a name that ends in `template`, Rupert will automatically inject it into an internal Angular tool, `$templateCache`. In this part of the example, the file is `./src/client/main-template.html`, so Rupert strips out the `./src/main/` and `-template.html` parts to get `main`. In later steps, we will look at how Rupert streamlines using templates.

With these basic pieces, it's time to move on to [putting some logic in our application](step-2)!

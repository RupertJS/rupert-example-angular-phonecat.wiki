# *Step 2* A Small bite of Angular

In the last tutorial step, the `main-template` had a hard-coded list of two phones. In this step, the hard coded list gets replaced with a controller and an Angular `ng-repeat` directive to render the entire list.

First, create a controller in `./src/client/phones/phone-controller.js` to manage the list of data.

```javascript
angular.module('phonecat.phones.controller', [
]).controller('PhoneController', PhoneController);

function PhoneController(){
   this.phones = [
    {'name': 'Nexus S',
     'snippet': 'Fast just got faster with Nexus S.'},
    {'name': 'Motorola XOOM™ with Wi-Fi',
     'snippet': 'The Next, Next Generation tablet.'},
    {'name': 'MOTOROLA XOOM™',
     'snippet': 'The Next, Next Generation tablet.'}
  ];
}
```

Change `./src/client/main-template.jade` to not have the hard-coded data, but to use the `PhoneController` from above:

```html
<div ng-controller="PhoneController as state">
  <ul>
    <li ng-repeat="phone in state.phones">
      <span>{{ phone.name }}</span>
      <p>{{ phone.snippet }}</p>
    </li>
  </ul>
</div>
```

In this template, the `ng-controller` tells Angular to instantiate a `PhoneController` and assigns the instance to the template variable `state`. The constructor adds a list of three phones to the `phones` property. Back in the template, the `ng-repeat` loops over that array, assigning each entry to `phone` and duplicating the `<li>` tag and its contents. The `{{ phone.name }}` and `{{ phone.snippet }}` are Angular interpolations, and will fill in the content from the `phone` data.

One edit is necessary in `./src/client/main.js` to wire the pieces together. Add `'phonecat.phones.controller'` to the dependency list.

```javascript
angular.module('phonecat', [
  'main.template',
  'phonecat.phones.controller'
]);
```

If you hadn't stopped the Rupert server from the previous step, you can now just refresh your browser and see your changes.

![Phones from the controller]()



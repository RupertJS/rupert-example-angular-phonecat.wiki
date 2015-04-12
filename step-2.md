# *Step 2* A Small bite of Angular

In the last tutorial step, the `main-template` had a hard-coded list of two phones. In this step, the hard coded list gets replaced with a controller and an Angular `ng-repeat` directive to render the entire list.

## Phone Controller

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

## Main Template

Change `./src/client/main-template.html` to not have the hard-coded data, but to use the `PhoneController` from above:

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

## App Main

One edit is necessary in `./src/client/main.js` to wire the pieces together. Add `'phonecat.phones.controller'` to the dependency list.

```javascript
angular.module('phonecat', [
  'main.template',
  'phonecat.phones.controller'
]);
```

If you hadn't stopped the Rupert server from the previous step, you can now just refresh your browser and see your changes.

![Phones from the controller]()

## JSHint

To use Angular and other libraries, we have to declare them to `jshint`, a tool that automatically checks your code against common programming errors. Specifically, we want to open the file `.jshintrc` in the root folder of the project, and edit the section called `globals`. We'll add definitions for several library functions. When you're done adding these, the entire `.jshintrc` should look like this (most are already correct):

```
{
  "browser": true,
  "node": false,
  "camelcase": false,
  "eqeqeq": true,
  "indent": 2,
  "quotmark": "single",
  "newcap": true,
  "trailing": true,
  "undef": true,
  "unused": true,
  "latedef": "nofunc",
  "globals": {
    "__dirname": true,
    "module": true,
    "require": true,
    "angular": true,
    "describe": false,
    "it": false,
    "beforeEach": false,
    "module": false,
    "inject": false
  }
}
```

For a full list of these configurations, refer to the [`jshint` documentation](http://jshint.com/docs/options/).

## Unit Testing

At this point, the application has some business logic. Unit tests are pieces of code that automatically can verify certain behaviors of the application. Make the file `./src/client/phones/phone-controller_test.js` and fill it with this content.

```javascript
describe('PhoneListController', function(){

  beforeEach(module('phonecat.phones.controller'));

  var sut = null;
  beforeEach(inject(function($controller){
    sut = $controller('PhoneController', {$scope: {});
  }));

  it('should create "phones" model with 3 phones', function() {
    sut.phones.length.should.equal(3);
  });
});

```

Like `templates`, Rupert will identify test files and include them when running tests. There are many ways to write tests, but the format here is a very good and reusable technique. Testing is a critical component in applications, as it provides some guarantee that changes to the software do not break code that formerly worked (called a regression). Automated tests do this by executing three phases of code: set up, test, and tear down. *Set up* gets the test to a known point in the program state: certain modules have loaded, certain classes have been created, certain data has been loaded. The *test* itself performs certain new actions, like simulated user input or calling a method with different parameters. The *tear down* returns everything to its original state. At any point in the test, *assertions* are program expressions that guarantee certain variables have certain values, and are the actual checks for program correctness.

The entire test is wrapped with a `describe` block. The `describe` function takes a string and a function; the string describes a group of tests, and the function will be executed to set up the tests. Tests are declared and executed in the `it` block, which behaves the same way - a string naming the test, and a function to execute the test.

The `sut` variable is a common test mechanism. `sut` is a shorthand for *system under test*, and is a generic way to refer to whatever piece of the software is being tested. This allows developers looking at a test to quickly differentiate what is being tested, and what is being used to help the test. `sut` will show up in almost all unit tests, and that's why it's defined at the top of the `describe` block.

The `beforeEach` function declares operations to perform before the test, and is where most of the set up happens. In this test, two `beforeEach` blocks have different responsibilities. The first uses the mock `module` function to load the `'phonecat.phones.controller'` module defined in `./src/client/phones/phone-controller.js`. The second uses the `inject` function to have Angular's dependency injection mechanism provide the `$controller` method. The test uses `$controller` to create a new `PhoneController`, and assigns the new controller to the `sut` (system under test) variable.

The `it` function finally declares the test itself. The function body checks certain properties of the `sut`, and in this case makes an assertion that there are 3 phones in the list. Assertions are started with the `should` property on an object; in this case, the `length` of the `sut.phones` array. The `equal` method on `should` does the final check; if the two values `sut.phones.length` and `3` are equal, nothing will happen and the test will finish. If they are not equal, `should.equal` will throw an exception, the test will fail, and the failure will be printed in the test runner.

That's a lot of background! To see it in action, stop the server if it's running, and run `npm test`.

![First little tests](./step-02/tests.png)

Those little green checkmarks mean everything's working as planned!

Moving on, we can [add some Angular functionality](step-3)!

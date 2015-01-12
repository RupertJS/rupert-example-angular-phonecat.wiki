# *Step 3*: And these are a few more of the Angular Things

This step will introduce a fair number of Angular concepts, so it's a good idea to follow along with the [Angular Tutorial](https://docs.angularjs.org/tutorial/step_03) to get a solid description of the Angular concepts underpinning the application.

The list of phones is great and dandy, but adding more than a couple will become difficult to keep track of them. In this step, a search box will streamline how quickly users can find the phone they're interested in. Start by modifying the template, making it a two-column Bootstrap layout contained completely by the PhoneController.

`./src/client/main-template.html`
```html
<div class="container-fluid" ng-controller="PhoneController as state">
  <div class="row">
    <div class="col-md-2">
      <form>
        <div class="form-group">
          <label for="search">Search</label>
          <input type="search" name="search" class="form-control" ng-model="state.query">
        </div>
      </form>
    </div>
    <div class="col-md-10">
      <ul class="phones">
        <li ng-repeat="phone in state.phones | filter:state.query">
          {{ phone.name }}
          <p>{{ phone.snippet }}</p>
        </li>
      </ul>
    </div>
  </div>
</div>
```

That's actually all there is! Most of this change is HTML for Bootstrap to create a two column layout. The Angular parts are on the Search input, with `ng-model="state.query"`, and in the `li ng-repeat`, where we added the `| filter:state.query`. The first part with `ng-model` tells Angular to perform two-way data binding between the input to the Search field and the `query` parameter on the `state`, the controller. (The property will get created by Angular automatically when it's used.) The `filter` will take the list of phones, and only render the ones that have whatever value is in `state.query` exactly.

Because there's no change to the controller, tests for this new functionality will happen at the integration level, as a feature test. The test from step-2 is commonly called a `unit` test, because it exercises and tests a single unit of work, in isolation. Feature tests, also called integration or end to end (e2e) tests, run against the entire application as a whole.

In Rupert, Feature tests are written using the Cucumber specification tool. This means feature tests are written using a very common English syntax, and turned into code by combining those plain English statements with code that automates the web browser. An example will show this well.

Delete `./src/features/app.feature`.

Add `./src/feature/phonecat.feature`.

```
Feature: Phonecat

  Scenario: Filter
    Given I am on the site
    When I type "Wi-Fi" into the "search filter"
    Then I should see 1 "phonelist" item
```

In this test, `Feature` is synonymous to `describe` from our unit tests in step 2, `Scenario` is synonymous with `it`, and the `Given`, `When`, and `Then` are the Set Up / Act / Assert trio. The 
## Routing

> switch view via $location

1. inject the "$location"
2. call $location.path("/new/path");
3. when this switch is invoked in ajax thread, a $scope.$apply() is necessary.

> switch view via hyper link

1. href="#/new/path"

> parameter in URL

1. routerProvider.when("/path/:parameter", {view url, controller});
2. actual URL: "#/path/value";

## Lazy loading with "in-view" directive

https://github.com/thenikso/angular-inview

## Mis
> Interesting UTF-8 characters:

    angular.module('phonecatFilters', []).filter('checkmark', function() {
      return function(input) {
        return input ? '\u2713' : '\u2718';
      };
    });

The name of our filter is "checkmark". The input evaluates to either true or false, and we return one of the two unicode characters we have chosen to represent true (\u2713 -> ✓) or false (\u2718 -> ✘).

> bootstrap components

http://getbootstrap.com/components/

* glyphicon glyphicon-thumbs-up
* glyphicon glyphicon-thumbs-down

> bootstrap components encapsulated by angular.js

http://angular-ui.github.io/bootstrap/
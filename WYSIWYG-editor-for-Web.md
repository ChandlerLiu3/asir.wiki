After some search and comparison, the CKEditor seems the best.

> Is it easy to integrate a CKEditor to a bootstrap web page?

    angular.module('ck', []).directive('ckEditor', function() {
      return {
        require: '?ngModel',
        link: function(scope, elm, attr, ngModel) {
          var ck = CKEDITOR.replace(elm[0]);
    
          if (!ngModel) return;
    
          ck.on('change', function() {
            scope.$apply(function() {
              ngModel.$setViewValue(ck.getData());
            });
          });
    
          ngModel.$render = function(value) {
            ck.setData(ngModel.$viewValue);
          };

          // destroy CK editor when change the $location
          elm.bind('$destroy', function() { ck.destroy(); });
        }
      };
    });

With angular.js, we can easily integrate it with a single line of code,
     and especially, in angular.js way.

     <textarea ck-editor ng-model="value"></textarea>

Source: 
http://stackoverflow.com/questions/11997246/bind-ckeditor-value-to-model-text-in-angularjs-and-rails


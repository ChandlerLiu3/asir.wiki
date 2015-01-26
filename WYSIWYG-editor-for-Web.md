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

A better directive:

    //Directive to work with the ckeditor
    //See http://stackoverflow.com/questions/11997246/bind-ckeditor-value-to-model-text-in-angularjs-and-rails
    app.directive('ckEditor', function() {
      return {
        require: '?ngModel',
        link: function(scope, elm, attr, ngModel) {
          var ck = CKEDITOR.replace(elm[0],
                {
                    toolbar_Full:
                    [
                    { name: 'document', items : [] },
                    { name: 'clipboard', items : [ 'Cut','Copy','Paste','PasteText','PasteFromWord','-','Undo','Redo' ] },
                    { name: 'editing', items : [ 'Find','Replace','-','SpellChecker', 'Scayt' ] },
                    { name: 'forms', items : [] },
                    { name: 'basicstyles', items : [ 'Bold','Italic','Underline','Strike','Subscript','Superscript' ] },
                    { name: 'paragraph', items : [
                    'NumberedList','BulletedList','-','JustifyLeft','JustifyCenter','JustifyRight','JustifyBlock' ] },
                    { name: 'links', items : [] },
                    { name: 'insert', items : [ 'SpecialChar' ] },
                    '/',
                    { name: 'styles', items : [ 'Styles','Format','Font','FontSize' ] },
                    { name: 'colors', items : [] },
                    { name: 'tools', items : [ 'Maximize' ] }
                    ]
                    ,
                    height: '290px',
                    width: '99%'
                }
        );
    
          if (!ngModel) return;
    
          //loaded didn't seem to work, but instanceReady did
          //I added this because sometimes $render would call setData before the ckeditor was ready
          ck.on('instanceReady', function() {
            ck.setData(ngModel.$viewValue);
          });
    
          ck.on('pasteState', function() {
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

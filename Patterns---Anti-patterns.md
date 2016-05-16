##Patterns / Anti-patterns

###<img src="https://cdn0.iconfinder.com/data/icons/small-n-flat/24/678134-sign-check-128.png" width="22">  **DO:** Leverage collection helpers

Use [dburles:collection-helpers](https://github.com/dburles/meteor-collection-helpers) and define collection helpers.

As a general rule I think it makes sense to always use a collection helper when the operation is template-independent (e.g. something like fetching a related user for a document is document-specific as opposed to template-specific).

```javascript
Schedule.helpers({
  show: function() {
    return Shows.findOne(this.showId);
  }
});
```

***

###<img src="https://cdn0.iconfinder.com/data/icons/small-n-flat/24/678069-sign-error-128.png" width="22">  **DON'T:** Change the data context of a rendered template with javascript

Touching the data context of a rendered template is a very unreliable way to attach data to a template as it's constantly being overridden/updated by Blaze. Instead attach data to the template itself. 

```javascript
Template.mytemplate.onCreated(function(){
   var self = this;
   self.data.someVar = "someValue";
});
```

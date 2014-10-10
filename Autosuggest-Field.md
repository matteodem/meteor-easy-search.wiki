The Easy Search Autosuggest Component can be of great help if you want to have a select2-like input field which let's you search through your Mongo.Collection. The following code show's you an advanced example, with a custom suggestion render template.

```javascript
// On Client and Server
Players = new Meteor.Collection('players');

// name is the field to search over
Tags.initEasySearch(['name', 'score']);
```
```html
<template name="playersOverview">
    {{> esAutosuggest index="players" renderSuggestion=suggestionTpl }}
    ...
</template>

<template name="customSuggestions">
    <!-- The default way of Easy Search rendering the suggestions -->
    {{pre}}<span class="found">{{found}}</span>{{post}}
    <!-- "doc" gives access to the suggested document -->
    {{doc.score}}
</template>
```

Set up the client javascript code like following to react upon every selection change + the custom suggestion render template.

```javascript
// Only client
Template.playersOverview.created = function () {
  // set up reactive computation
  Deps.autorun(function () {
    var instance = EasySearch.getComponentInstance(
        { index : 'players' }
    );

    instance.on('autosuggestSelected', function (values) {
      // run every time the autosuggest selection changes
    });
  });
});
Template.playersOverview.helpers({
  'suggestionTpl' : function () {
     return Template.autosuggestItemSuggestion;
  }
});
```

Have a look at [Component Events](https://github.com/matteodem/meteor-easy-search/wiki/Component-Events) for more information about the "instance.on" method.
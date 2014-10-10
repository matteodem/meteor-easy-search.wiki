The Easy Search Autosuggest Component can be of great help if you want to have a select2-like input field which let's you search through your Mongo.Collection.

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

<template name="autosuggestItemSuggestion">
  {{! The default way of Easy Search rendering the suggestions }}
  {{pre}}<span class="found">{{found}}</span>{{post}}
  {{! "doc" gives access to the suggested document }}
  {{doc.score}}
</template>
```

```javascript
// Only client
Template.playersOverview.helpers({
  'suggestionTpl' : function () {
     return Template.autosuggestItemSuggestion;
  }
});
```
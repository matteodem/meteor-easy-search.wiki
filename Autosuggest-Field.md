The Easy Search Autosuggest Component can be of great help if you want to have a select2-like input field which let's you search through your Mongo.Collection.

```javascript
// On Client and Server
Players = new Meteor.Collection('players');

// name is the field to search over
Tags.initEasySearch(['name', 'score']);
```


```javascript
// Only client
Template.playersOverview.helpers({
  'suggestionTpl' : function () {
     return Template.autosuggestItemSuggestion;
  }
});
```
### Handling Events

There are Component Events, which are built with the client side ```Session``` API. If you have a search input defined like this ```{{> esInput id="main" index="sites"}}```, then you could do following to react upon certain events.

```javascript
Template.searchbar.created = function () {
    var instance = EasySearch.getComponentInstance(
    	{ id : 'main', index : 'sites' }
    );

    instance.on('searchingDone', function (searchingIsDone) {
    	searchingIsDone && console.log('I am done!');
    });

    instance.on('currentValue', function (val) {
    	console.log('The user searches for ' + val);
    });
};
```

This sets up an autorun, which is re-run everytime the value of the "event" changes. Following events can be reacted on. There's always a corresponding value which is changed and passed to the callback function.

* searching (true when a search is being performed)
* searchingDone (true when the search is done)
* currentValue (current search value as a string)
* searchResults (found results as an array for "currentValue")
* total (total amount of search results)
* currentLimit (the current limitation of search results)
* autosuggestSelected (the current suggestion(s) for autosuggest field)
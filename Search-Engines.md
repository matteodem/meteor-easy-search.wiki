### Available Search Engines by Default 

You set a ```use``` parameter when creating a Search Index, which is the Search Engine you want to use.
Per default it is "minimongo", which allows you to stay reactive but you can easily change it:

```javascript
EasySearch.createSearchIndex('cars', {
    ...
    "use" : "elastic-search",
    ...
});
```

You can choose beetween following search engines:

__minimongo (default)__
* reactive
* only docs that the client has available are searchable (permissions)
* good for searches with a small amount of documents

__mongo-db__
* Same as minimongo but on the server
* All documents in the DB are searchable!
* not reactive

__elastic-search__
* Mature approach for bigger searches
* Also all documents are searchable
* not reactvive

The ```search``` method is reactive when using "minimongo", otherwise it just returns the data set found on the server.

### Adding your own search engine

It is possible to add your own integration for search engine, without losing any functionality of the Blaze Components and Javascript API.

```javascript
EasySearch.createSearcher(engineName, {
  'createSearchIndex' : function (name, options) {  },
  'search' : function (name, searchString, options[, callback]) { return Array; },
  'defaultQuery' : function (options, searchString) { return Object; },
  'defaultSort' : function (options) { return Object; }
});
```

```createSearchIndex``` handles the synchronization of the collection, in the case of the "elastic-search" engine. Having a look at the [source code](https://github.com/matteodem/meteor-easy-search/blob/master/lib/searchers/elastic-search.js#L57) shows that observeChanges takes over a lot of troubling work when taking care of that problem.

```defaultQuery``` and ```defaultSort``` are here to provide a default way of setting up a query and sort for the search, based on the configuration provided (field, searchString and more).

```search``` is the main search method which is used everytime a user searches with a Blaze Component or through the Javascript API.

It's **recommended** to have a look at the [already available search engines](https://github.com/matteodem/meteor-easy-search/tree/master/lib/searchers) before implementing your own. **Pull Requests** for additional search engines are welcome!
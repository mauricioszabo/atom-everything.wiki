# Providers API

Let's show how to implement a simple provider. For this code, we'll see how to add a simple provider that just replays what you searched with a prefix and two suffixes. Let's say you type `Foo` in the search box - it will show two results: **random_number Foo 1** and **same_random_number Foo 2**.

First of all, you need to pick an entry point of your provider API. For this code, we'll see the `package.json` in our provider (let's name it **echo**):

```json
{
  "name": "echo",
  "main": "./lib/echo",
  "version": "0.0.0",
  "providedServices": {
    "everything.search": {
      "versions": {
        "0.1.0": "provide"
      }
    }
  }
}
```

The important lines are `providedServices` and below. We're saying that, for `everything.search`, we'll use the provider API version `0.1.0`, and we'll search for a function named `provide`. So, let's implement it! Open the file `lib/echo.coffee`, and it'll contain the following:

```coffee
module.exports =
  provide: ->
    name: 'echo'
    onStart: (finder) ->
    onStop: (finder) ->
    shouldRun: (query) ->
    onQuery: (query) -> new Promise (resolve) ->
```

This is the skeleton for the Everything API: we'll see in details how to implement each of these functions. For now, `name` is the only thing implemented - it is a simple name (no spaces, no special chars, etc) that identifies this provider. Mostly is used by Everything to show which provider is still pending - Everything can happily wait till the provider is ready to serve results. Now, let's start with `onStart`:

## onStart

This code runs **before** anything. When the Everything view opens on the screen, it runs all `onStart` code passing itself as a parameter. Even before anything is typed, any view is opened, this code runs. This means that, if you want to have a "trigger word" (like, for example, you'll only run this provider if user types "@" in the beginning of string) this is not the place where you'll add the code.

`onStart` is meant to prepare the code to query for elements. Let's say that you depend on some *very slow* API to query your elements. In this case, you *could* use `onStart` to prepare some code, or even instance some class, or check if the precache is outdated, and then do some preparing to invalidate the cache.

`onStart` receives an `Everything` instance, the same that we show on the atom's workspace. The reason for this is to have access to the last focused element, if we need it, or even some other reason. It is currently only used in the Commands Provider, part of Everything package, to see which commands it would show based on the last focused view.

## onStop

`onStop` is the inverse of `onStart` - it is called when some action was chosen, or when the search was canceled, or even when the view is disposed. It is used to clean up resources, if needed. As `onStart`, it too receives the Everything instance.

## shouldRun

Should run defines if this provider should run. It is a function that receives a query, and then returns `true`, if should (in this case, Everything will call the `onQuery` to this provider, and add an element to show that it is waiting for an answer to the provider) or `false` if not (in this case, this provider is ignored - we'll not show the provider's name on the pending status, nor call the function, and you does not need to worry if the function will be called).

For this example, we'll say that the provider should run only if the query is not blank. The code will be: `shouldRun: (query) -> query != ''`

## onQuery

So far, we only informed the name and when it should run. The `onQuery` is used to, essentialy, query the provider and send the results to the view. It receives a query (obviously) so we can query what we want. We *can*, at least in theory, ignore the `query` parameter and just return all entries, that Everything will filter to us with the `fuzzaldrin` package. The reason for **not** doing this is that we can pass too much itens to Everything, and it'll slow down the plugin (and all Atom). So, we should at least try to pre-filter the results. 

The onQuery **must** return a `Promise` instance (or a `Stream`, in the future. So far, it is not working with the Stream yet). The promise must resolve to an array of objects, each containing at least the following keys: `function`, `queryString` and `displayName`. `displayName` will be the string that will be displayed at the list of itens in Everything, and `onQuery` will be the function to run when that item is selected. `queryString` is the string that will be matched.

In our case, we can (with only these elements) construct our provider:

```coffee
module.exports =
  provide: ->
    name: 'echo'
    shouldRun: (query) -> query != ""
    onQuery: (query) -> new Promise (resolve) ->
      random = Math.random()
      prefix = "#{random} #{query} "
      resolve([
        { displayName: "#{prefix} 1", queryString: "#{prefix} 1", function: -> console.log("Option 1 selected") },
        { displayName: "#{prefix} 2", queryString: "#{prefix} 2", function: -> console.log("Option 2 selected") }
      ])
```

Notice that we didn't need `onStart` and `onStop`, so we just ignored them. Now, we could add more keys to the item's object: `additionalInfo`, `queryString`, `commands` and `score`. Let's show each one:

### additionalInfo

This is just an additional message that will appear on bottom of the query. We can use CSS, HTML, or anything to style it as we want, but if we don't, it will simply appear as a text on the bottom of each item, in italics and slightly lighter than the `displayName`. It bears no specific behaviour, just to show more info about that specific item.

### queryString

This is metadata. It will **not show anywhere** in Everything. But, it'll help the finder to filter the element. For instance, let's suppose we're querying a database with a *name*, *surname*, and *age*. Now, let's suppose we want to query by the following string: "Smith, Adam - 31". We can, of couse, query by any variation with less chars, like "SmiAdam31". We can even query by "AdamSmith", and we want it to try to match what we want. `queryString` allows us to do this - we construct a string that can be queried by `fuzzaldrin` in any place we want. Let's use the above example: imagine we have a function `queryDatabase` that returns all records from the DB. We can construct the item in the following manner:

```coffee
function: (query) -> new Promise (resolve) ->
  items = queryDatabase()
  resolve items.map (row) ->
    displayName: "#{row.surname}, #{row.name} - #{row.age}"
    function: -> #anything we want here...
    queryString: "#{row.name} #{row.surname}, #{row.name} - #{row.age}"
```

This will construct a query string in the following form: `Adam Smith, Adam - 31`. We can then query it by *first_name last_name* or *last_name first_name*, or anything that matches the query string.

This attribute is **mandatory**, because it's what will be used to search (and highlight things) on the view.

### commands

This is slighty tricky: in Everything, we can add multiple commands. If we press enter, it'll run the default `function` entry, but if we press tab, it'll search into `commands` entry and lists all keys as possible actions. When we choose one of these actions, it'll run its value as a function. So, let's suppose our provider can do two things: one of then will log on the console the option we chose, and in the other, will copy to clipboard. So, the complete code for our provider would be:

```coffee
module.exports =
  provide: ->
    name: 'echo'
    shouldRun: (query) -> query != ""
    function: (query) -> new Promise (resolve) ->
      random = Math.random()
      prefix = "#{random} #{query} "
      defaultFn = (number) -> console.log("Option #{number} selected")
      otherFn = (number) -> atom.clipboard.write("Option #{number}")
      resolve([
        { 
          displayName: "#{prefix} 1"
          function: -> defaultFn(1) 
          commands:
            "Log into console": defaultFn(1)
            "Copy to clipboard: otherFn(1)
        }, { 
          displayName: "#{prefix} 2"
          function: -> defaultFn(2) 
          commands:
            "Log into console": defaultFn(2)
            "Copy to clipboard: otherFn(2)
        }
      ])
```

### score

We can pre-score the results in the query. The idea is quite simple: in Everything, when we give it a list of items, it'll run `fuzzaldrin.score` in the query. In general, this will give us a score from 0 to 2 (probably). `0` will not show on the view - it means that it did not match anything. Other number will be used to sort which elements come first. The catch here is that an empty string **does not** match anything, so for instance, in the Everything package the *commands* provider [provides a default score for empty](https://github.com/mauricioszabo/atom-everything/blob/master/lib/commands-provider.coffee#L39) strings.
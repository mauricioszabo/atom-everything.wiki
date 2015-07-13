# Providers API

Let's show how to implement a simple provider. For this code, we'll see how to add a simple provider that just replays what you searched with a prefix and two suffixes. Let's say you type `Foo` in the search box - it will show two results: **<random_number> Foo 1** and **<same_random_number> Foo 2**.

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
    function: (query) -> new Promise (resolve) ->
```

This is the skeleton for the Everything API: we'll see in details how to implement each of these functions. For now, `name` is the only thing implemented - it is a simple name (no spaces, no special chars, etc) that identifies this provider. Mostly is used by Everything to show which provider is still pending - Everything can happily wait till the provider is ready to serve results. Now, let's start with `onStart`:

## onStart

This code runs **before** anything. When the Everything view opens on the screen, it runs all `onStart` code passing itself as a parameter. Even before anything is typed, any view is opened, this code runs. This means that, if you want to have a "trigger word" (like, for example, you'll only run this provider if user types "@" in the beginning of string) this is not the place where you'll add the code.

`onStart` is meant to prepare the code to query for elements. Let's say that you depend on some *very slow* API to query your elements. In this case, you *could* use `onStart` to prepare some code, or even instance some class, or check if the precache is outdated, and then do some preparing to invalidate the cache.

`onStart` receives an `Everything` instance, the same that we show on the atom's workspace. The reason for this is to have access to the last focused element, if we need it, or even some other reason. It is currently only used in the Commands Provider, part of Everything package, to see which commands it would show based on the last focused view.

## onStop

`onStop` is the inverse of `onStart` - it is called when some action was chosen, or when the search was canceled, or even when the view is disposed. It is used to clean up resources, if needed. As `onStart`, it too receives the Everything instance.

## shouldRun

Should run defines if this provider should run. It is a function that receives a query, and then returns `true`, if should (in this case, Everything will call the `function` to this provider, and add an element to show that it is waiting for an answer to the provider) or `false` if not (in this case, this provider is ignored - we'll not show the provider's name on the pending status, nor call the function, and you does not need to worry if the function will be called).

For this example, we'll say that the provider should run only if the query is not blank. The code will be: `shouldRun: (query) -> query != ''`

## function

So far, we only informed the name and when it should run. The `function` is used to, essentialy, query the provider and send the results to the view. It receives a query (obviously) so we can query what we want. We *can*, at least in theory, ignore the `query` parameter and just return all entries, that Everything will filter to us with the `fuzzaldrin` package. The reason for **not** doing this is that we can pass too much itens to Everything, and it'll slow down the plugin (and all Atom). So, we should at least try to pre-filter the results. 

The function **must** return a `Promise` instance (or a `Stream`, in the future. So far, it is not working with the Stream yet). The promise must resolve to an array of objects, each containing at least the following keys: `function` and `displayName`. `displayName` will be the string that will be displayed at the list of itens in Everything, and `function` will be the function to run when that item is selected.

In our case, we can (with only these elements) construct our provider:

```coffee
module.exports =
  provide: ->
    name: 'echo'
    shouldRun: (query) -> query != ""
    function: (query) -> new Promise (resolve) ->
      random = Math.random()
      prefix = "#{random} #{query} "
      resolve([
        { displayName: "#{prefix} 1", function: -> console.log("Option 1 selected") },
        { displayName: "#{prefix} 2", function: -> console.log("Option 2 selected") }
      ])

```
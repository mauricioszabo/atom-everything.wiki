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
    shouldRun: (query) ->
    function: (query) -> new Promise (resolve) ->
```

This is the skeleton for the Everything API: we'll see in details how to implement each of these functions. For now, `name` is the only thing implemented - it is a simple name (no spaces, no special chars, etc) that identifies this provider. Mostly is used by Everything to show which provider is still pending - Everything can happily wait till the provider is ready to serve results. Now, let's start with `onStart`:
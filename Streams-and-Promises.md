# Streams and Promises APIs

In Everything, every provider can return asynchronous items. For instance, if you want to a bunch of files in the path, you can use node.js `fs` library, and when the read has ended, you parse every file and send it back to Everything. You can use two APIs to send these informations back to Everything: one is the Promise API, that uses Javascript's promises. This one is *very* straighforward - you just `resolve` the promise with the list of items you want to send back to Everything. The other is the Streams API.

## Promises API

A Promise is just the default Javascript promise. In every provider, you just need to return, on `onQuery` function, a promise or a stream. In the *Promise* approach, you *resolve* the promise with the list if items.

For instance, this is a "hello, world!" 

## Streams API

First of all, let's review what is a Stream: a Stream is a kind of list that, when you add items, the listeners of this stream are notified. Simply as that - but in Everything, for streams to work, we need to know when the stream has no more items - we call it a *closed* stream.

Everything offers a (VERY SIMPLE) stream for us to use. To use it, we just listen for `onStart` events, and pick up the property `Stream` of the everything instance. As we **always** run `onStart`, we know that we'll always have a Stream before running the `onQuery` hook:

```coffee
stream = null

provide:
  onStart: (everything) -> Stream = everything.Stream
  onQuery: (query) -> 
    stream = new Stream()
    # ... add items into stream
    stream.push( ... )
    stream.push( ... )
    # when there are no more items, close this stream
    stream.close()
    # We need to return this stream so Everything knows
    # it will use it to listen for items
    stream
```

You can, of course, provide you own stream for everything to use. The only requirements is that this stream object **must** support two methods: `onData(callback)` that expects a javascript function that will be called when a new element is added (the element must be passed as the first parameter of this callback), and `onClose(callback)` that will register a callback to be called when the stream have no more elements. Both of these methods **must** return an object that has a method named `dispose()` - when we run `dispose()`, it means we will no longer listen to these events. This is *very important* so we don't mix items from previous queries to items from new queries.
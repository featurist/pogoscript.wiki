Evented IO is definitely one of Javascript's greatest features, and especially in Node.js where it's async all the way down. This is great for performance and makes concurrency trivial.

But it gets ugly pretty quick, so Pogoscript should introduce an operator for calling asynchronous functions, `<-`. With this operator, functions can be called asynchronously but still behave as though the were synchronous functions. For example, reading text from a file in Node.js currently looks like this:

    fs: read file 'afile.txt' 'utf-8' @(err, contents)
        console: log (contents)

Whereas with the `<-` operator it would look like this:

    contents = fs: <- read file 'afile.txt' 'utf-8'
    console: log (contents)

## Calling Convention

By using the `<-` operator, a function is called with the callback as its last argument. So,

    contents = fs: <- read file (filename) 'utf-8'
    process (contents)

Becomes:

    fs: read file (filename) 'utf-8' @(err, contents)
        process (contents)

The first argument of the callback is taken as the error, the second is taken as the result.

If the function is called with options, then the options are passed as the second last argument:

    contents = fs: <- read file (filename); encoding 'utf-8'
    process (contents)

Is the same as:

    fs: read file (filename) {encoding 'utf-8'} @(err, contents)
        process (contents)

This convention is widely used in Node.js, but there are lots of exceptions. Those functions should be wrapped to follow the standard convention if they want to be used with the `<-` operator.

## Exceptions

Not only is the result of the async call returned as if it was a normal function call, but exceptions thrown by the async function behave as normal exceptions too. This means they can be caught by `try catch` blocks.

## Non-Async Calls

If an async function is called synchronously, it should then make all of its calls synchronously. It can do this by checking if an async callback was passed. This allows a programmer to choose if a call should be asynchronous or not, merely by choosing how to call it, all internal calls should follow suit. It also means that mistakes can't be made in terms of behaviour, although mistakes could be made in terms of performance (by blocking.)

## Rules

1. When you use a `<-` in a function or method, that function or method must be declared with a `<-`.
2. When you pass a block containing a `<-` to a function or method, that function or method must be called with `<-`.

Why these rules? This is a syntactic check to ensure that functions are called asynchronously all the way down.
Evented IO is definitely one of Javascript's greatest features, and especially in Node.js where it's async all the way down. This is great for performance and makes concurrency trivial.

But it gets ugly pretty quick, so Pogoscript should introduce an operator for calling asynchronous functions, `<-`. With this operator, functions can be called asynchronously but still behave as though the were not asynchronous functions. For example, reading text from a file in Node.js currently looks like this:

    fs: read file 'afile.txt' 'utf-8' @(err, contents)
        console: log (contents)

Whereas with the `<-` operator it would look like this:

    contents = fs: <- read file 'afile.txt' 'utf-8'
    console: log (contents)

Although this is a trivial example, and async code is usually quite understandable in trivial doses, but more complicated (real world) async code becomes very very tricky. This is where the `<-` operator would become necessary.

## Calling Convention

By using the `<-` operator, a function 

## Exceptions

Not only is the result of the async call returned as if it was a normal function call, but exceptions thrown by the async function behave as normal exceptions too. This means they can be caught by `try catch` blocks.
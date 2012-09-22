Evented IO is definitely one of Javascript's greatest features, and especially in Node.js where it's async all the way down. This is great for performance and makes concurrency trivial.

But it gets ugly pretty quick, so Pogoscript should introduce an operator for calling asynchronous functions, `!`. With this operator, functions can be called asynchronously but still behave as though the were synchronous functions. For example, reading text from a file in Node.js currently looks like this:

    fs.read file ('afile.txt', 'utf-8') @(err, contents)
        console.log (contents)

Whereas with the `!` operator it would look like this:

    contents = fs.read file! ('afile.txt', 'utf-8')
    console.log (contents)

## Calling Convention

By using the `!` operator, a function is called with the callback as its last argument. So,

    contents = fs.read file! (filename, 'utf-8')
    process (contents)

Becomes:

    fs.read file (filename, 'utf-8') @(err, contents)
        process (contents)

The first argument of the callback is taken as the error, the second is taken as the result.

If the function is called with options, then the options are passed as the second last argument:

    contents = fs.read file! (filename, encoding: 'utf-8')
    process (contents)

Is the same as:

    fs.read file (filename) {encoding 'utf-8'} @(err, contents)
        process (contents)

This convention is widely used in Node.js, but there are lots of exceptions. Those functions should be wrapped to follow the standard convention if they want to be used with the `!` operator. Honestly, its easier for everybody that way.

## Exceptions

Not only is the result of the async call returned as if it was a normal function call, but exceptions thrown by the async function behave as normal exceptions too. This means they can be caught by `try catch` blocks.

## Non-Async Calls [Proposal]

If an async function is called synchronously, it should then make all of its calls synchronously. It can do this by checking if an async callback was passed. This allows a programmer to choose if a call should be asynchronous or not, merely by choosing how to call it, all internal calls should follow suit. It also means that mistakes can't be made in terms of behaviour, although mistakes could be made in terms of performance (by blocking.)

Lets say we write a function called `user info`, returning an object representing the user's preferences:

    get user info ()! =
        http.get '/user'!

This could be called asynchronously:

    user info = get user info ()!

Or could be called synchronously:

    user info = get user info ()

When called synchronously, the call to `http.get '/user'` is also called synchronously (with no callback.) Of course, this would only work if `http.get` could be called synchronously! This implies that we would need synchronous versions of all IO functions that would be called in this fashion, but for some applications this may be useful.

## Rules

1. Syntax: the `!` can be placed anywhere in a function call except at the beginning. For example, the following calls are all effectively identical:

        read file 'stuff.txt'!
        read file! 'stuff.txt'
        read! file 'stuff.txt'

    But this isn't:

        !read file 'stuff.txt'

    Instead, this means **not** `read file 'stuff.txt'`

2. If a function or method contains code that makes async calls with `!`, then that function or method is also async. E.g.:

        read stuff () = read file! 'stuff.txt'

    Is the same as

        read stuff! () = read file! 'stuff.txt'

3. If a function or method is being called asynchronously, then any block argument is automatically made asynchronous and expects to be passed a callback, even if it makes no async calls. This makes it easy for the function to know that if it's being called asynchronously, then all of it's blocks can be called asynchronously - it doesn't have to guess which is async and which isn't. E.g.

        time!
            count to 1 million ()
        then with duration @(d)
            log duration (d) to database!

    The blocks on lines 2 and 4 are taken as asynchronous blocks, even though only the block on line 4 is actually asynchronous. This means that `time then with duration` only has to assume that both blocks are asynchronous, and doesn't need to find out which is async is which isn't.

4. If a function or method is being called synchronously, with a block that does contain asynchronous code, then the block will still expect a callback argument. This is the implication of rule 1, functions or methods containing async code are async and should be called as such. The common use-case for this is in writing [Mocha](http://visionmedia.github.com/mocha/) tests, which assumes that if a test accepts a callback, then it must be async:

        describe 'some asynchronous foolery'
            it 'makes an async call and actually works'
                content = read file! 'stuff.txt'
                content.should.equal "this is what's in stuff.txt"
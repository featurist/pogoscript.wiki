# Async Rules

1. **The callback calling convention is `callback(error, result)`.** This works with a lot of Node.js libraries that follow the convention laid out in the [fs](http://nodejs.org/api/fs.html) module. So if you see something like this:

        fs.readFile('myfile.txt', 'utf-8', function (error, text) {
            console.log('contents of myfile.txt:');
            console.log(text);
        });

    Then you can easily rewrite it into this:

        text = fs.read file! ('myfile.txt', 'utf-8')
        console.log 'contents of myfile.txt:'
        console.log (text)

    But if you see this:

        twitter = require('twitter');
        twit = new twitter();
        twit.get('/statuses/show/27593302936.json', {include_entities:true}, function(data) {
            console.log(util.inspect(data));
        });

    Where the callback receives the result as its first argument, i.e. `function (data) { ... }`, then you'll have to wrap or rewrite it such that the result is passed as the _second_ argument. Sorry, not much I can do, choose a convention and stick to it.

2. **The `!` can be placed anywhere in a function call except at the beginning.** For example, the following calls are all effectively identical:

        read file 'stuff.txt'!
        read file! 'stuff.txt'
        read! file 'stuff.txt'

    But this isn't:

        !read file 'stuff.txt'

    Instead, this means **not** `read file 'stuff.txt'`

3. **If a function or method contains code that makes async calls with `!`, then that function or method is also async.** E.g.:

        read stuff () = read file! 'stuff.txt'

    Is the same as

        read stuff! () = read file! 'stuff.txt'

4. **If a function or method is being called asynchronously, then any block argument is automatically made asynchronous and expects to be passed a callback, even if it makes no async calls.** This makes it easy for the function to know that if it's being called asynchronously, then all of it's blocks can be called asynchronously - it doesn't have to guess which is async and which isn't. E.g.

        time!
            count to 1 million ()
        then with duration @(d)
            log duration (d) to database!

    The blocks on lines 2 and 4 are taken as asynchronous blocks, even though only the block on line 4 is actually asynchronous. This means that `time then with duration` only has to assume that both blocks are asynchronous, and doesn't need to find out which is async is which isn't.

5. **If a function or method is being called synchronously, with a block that does contain asynchronous code, then the block will still expect a callback argument.** This is the implication of rule 1, functions or methods containing async code are async and should be called as such. The common use-case for this is in writing [Mocha](http://visionmedia.github.com/mocha/) tests, which assumes that if a test accepts a callback, then it must be async:

        describe 'some asynchronous foolery'
            it 'makes an async call and actually works'
                content = read file! 'stuff.txt'
                content.should.equal "this is what's in stuff.txt"

6. **If a function makes asynchronous calls it too must be called asynchronously.** Not much to explain here. But there is a way to call an async function synchronously and not wait for the result to come back:

        send message! (m) =
            ...

    Just pass an empty closure as the last argument, it will be called when it's done, but your code can continue to do other stuff immediately after the call.

        send message (m, @{})
        console.log 'not waiting for message to be sent, haha!'
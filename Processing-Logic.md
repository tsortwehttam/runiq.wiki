Lists are evaluated in requirement order. That is, a list's arguments are processed first, and then the results are passed as arguments to the function. If the arguments are lists, those are processed first.

    (last (third (second (first))))

##### Functions accepting multiple parameters

Function arguments are processed in parallel, then all are passed to the called function.

    (foo (one) (two) (three))

##### Sequences of lists

Sequences are processed in parallel, but only the last evaluation is returned.

    (foo ((uno) (dos) (tres)))

Here, only the result of `(tres)` will be passed as the argument to `foo`.

##### Quoting

Quoting is the counterpoint to these rules. In general, quoting in Runiq means "save for later" or "pass through as-is". When you don't want Runiq to eagerly execute a list, use `quote`:

    (foo (quote (bar 1 2 3)))

Or, with the shorthand:

    (foo '(bar 1 2 3))

This will pass the actual list `(bar 1 2 3)` to the function `foo` without evaluating `bar` first. This technique come into play when we look at defining reusable code in the form of lambdas and other constructs.

##### Async

It's worth noting that these processing rules exist to give a powerful, simple way to describe asynchronous actions. Instead of using callbacks or threading constructs to structure async code, you use nesting:

    (handle-json-response (fetch-some-resource "http://example.com/foo.json"))

Let's say we want to do some async preparation in our program. In this example, we give the result of `get-set` to the `go` function, after invisibly running `ready` and `on-your-marks` in parallel:

    (go ((ready)
         (on-your-marks)
         (get-set)))

Under the hood, every library function is defined in continuation-passing style, which means that every operation can be done asynchronously. The Runiq interpreter manages async logic transparently.
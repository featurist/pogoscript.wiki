## Binary Operators

<table>
<thead><tr><th>operators</th><th>precedence</th><th>associativity</th></tr></thead>
<tbody>
<tr><td><code>/</code><code>*</code><code>%</code></td><td>10</td><td>left</td></tr>
<tr><td><code>-</code><code>+</code></td><td>9</td><td>left</td></tr>
<tr><td><code><<</code><code>>></code><code>>>></code></td><td>8</td><td>left</td></tr>
<tr><td><code>></code><code>>=</code><code><</code><code><=</code></td><td>7</td><td>left</td></tr>
<tr><td><code>==</code><code>!=</code></td><td>6</td><td>left</td></tr>
<tr><td><code>&</code></td><td>5</td><td>left</td></tr>
<tr><td><code>^</code></td><td>4</td><td>left</td></tr>
<tr><td><code>|</code></td><td>3</td><td>left</td></tr>
<tr><td><code>&&</code><code>@and</code></td><td>2</td><td>left</td></tr>
<tr><td><code>||</code><code>@or</code></td><td>1</td><td>left</td></tr>
</tbody>
</table>

## Unary Operators

<table>
<thead><tr><th>operator</th></tr></thead>
<tbody>
<tr><td><code>!</code></td></tr>
<tr><td><code>@not</code></td></tr>
<tr><td><code>~</code></td></tr>
<tr><td><code>+</code></td></tr>
<tr><td><code>-</code></td></tr>
<tr><td><code>--</code></td></tr>
<tr><td><code>++</code></td></tr>
</tbody>
</table>

## Custom Operators

You can write your own operators, in fact, operators are just function calls. For example:

    set1 @union set2

Is the same as:

    (set1) union (set2)

And unary operators are similar:

    @succ n

Is the same as:

    succ (n)

This even works for `return`, `new`, `throw`:

    @return @new Date

Or

    @throw @new Error 'panic!'
# blood-hyperloglog

A HyperLogLog sketch for [Blood](https://github.com/anomalyco/blood), ported from the Go library [axiomhq/hyperloglog](https://github.com/axiomhq/hyperloglog) by Seif Lotfy, Axiom and [its other contributors](https://github.com/axiomhq/hyperloglog/graphs/contributors).

A sketch counts how many different items it has seen without storing them. The default size takes about 16 KB at most, and its count is usually within 2% of the true one.

## Try it

1. Make a project: `blood new app && cd app`
2. Add the package: `blood pkg add github:seiflotfy/blood-hyperloglog@v0.2.2 --name hyperloglog`
3. Replace `main.blood` with this:

   ```blood
   namespace app

   pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
       let visitors = hyperloglog.Sketch.new()
       for name in ["ada", "bo", "cy", "ada"] { visitors.insert(name) }
       std.sys.Stdio.write_out("${visitors.estimate()} different visitors\n")?
   }
   ```

4. Run it: `blood run app.main`

You should see:

```text
3 different visitors
```

## Common calls

| To | Call |
|---|---|
| Count an item | `sk.insert("ada")` |
| Get the estimate | `sk.estimate()` |
| Add everything another sketch counted | `sk.merge(other)?` |
| Save and load | `sk.marshal_binary()`, `sk.unmarshal_binary(bytes)?` |
| Start over | `sk.reset()` |

`merge` needs two sketches of the same precision. `new()` has precision 14 and `new16()` has 16, which takes four times the memory for about half the error. For the full list, run `blood map --docs 'hyperloglog.*'`.

## Speed next to Go

Blood was faster in 63 of the 65 benchmarks both versions share. The other two were even: filling and resetting a dense sketch, and writing a dense sketch into a reused buffer.

| Benchmark | Blood | Go |
|---|---|---|
| Insert one item, dense | 1.4 ns | 3.9 ns |
| Fill a new sketch with 100,000 items | 3.1 ms | 7.0 ms |
| Fill a new sketch with 100 million items | 128 ms | 403 ms |
| Estimate, dense | 10 µs | 14 µs |
| Merge two sketches of 10,000 items | 13 µs | 67 µs |
| Save a dense sketch | 181 ns | 918 ns |
| Write a dense sketch into a reused buffer | 665 ns | 685 ns |

These are the best of at least four rounds on an Apple M4 with Blood 0.0.19 and Go 1.26.5. Random items differ between the two versions, but their number and size match.

For your own numbers, run `blood bench` in a checkout of this repo.

## Coming from Go

Names are Go's in snake case, so `InsertHash` is `insert_hash`. Estimates match Go's. So does the binary format, so Go can read what Blood writes and the other way round. Blood also reads Go's older version 1 format.

Write these differently:

- `Sketch.new()` replaces the zero value `Sketch{}`, which Blood doesn't have.
- `insert` takes a `str` or bytes.
- `append_binary` adds to a `std.bytes.Bytes` and returns nothing.
- `marshal_binary` can't fail, because every sketch has a valid precision.
- To tell errors apart, compare `e.kind` with a variant such as `.TooShort`, where Go uses `errors.Is`. `"$e"` is Go's message, word for word.

A copy from `.clone()` can save its newest items in a different order than Go's `Clone` does. Both versions read either order.

## Upgrading from v0.1

Only code that handles errors has to change. The kinds of error have the same names, but they moved from the error itself to its `kind`:

```blood
// v0.1
if (try sk.merge(other)) is .Err(.PrecisionMismatch) { return "different precisions" }

// Now
if (try sk.merge(other)) is .Err(e) && e.kind == .PrecisionMismatch { return "$e" }
```

The same goes for `new_sketch` and `unmarshal_binary`. Saved sketches load as before.

## Credit and license

The design, the algorithms, the file format and most of the tests and benchmarks come from axiomhq/hyperloglog, at commit `2543215`. It builds on work by others:

- The estimator is LogLog-Beta, from [a paper by Jason Qin, Denys Kim and Yumei Tung](https://arxiv.org/pdf/1612.02284).
- The compressed list started in [clarkduvall/hyperloglog](https://github.com/clarkduvall/hyperloglog).
- The hash is [MetroHash](https://github.com/jandrewrogers/MetroHash) by J. Andrew Rogers, by way of [Damian Gryski's Go version](https://github.com/dgryski/go-metro).
- The set of new items follows [kamstrup/intmap](https://github.com/kamstrup/intmap).

The Go library is MIT licensed. Its license, and those of the Go hash and set, are in [LICENSE-go-hyperloglog](LICENSE-go-hyperloglog).

# blood-hyperloglog

A HyperLogLog sketch for [Blood](https://github.com/anomalyco/blood).

A sketch counts how many different items it has seen without storing them. The default size takes about 16 KB at most, and its count is usually within 2% of the true one.

## Try it

1. Make a project: `blood new app && cd app`
2. Add the package: `blood pkg add github:seiflotfy/blood-hyperloglog@v0.2.3 --name hyperloglog`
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

## Speed

| Benchmark | Time |
|---|---|
| Insert one item, dense | 1.4 ns |
| Fill a new sketch with 100,000 items | 3.1 ms |
| Fill a new sketch with 100 million items | 128 ms |
| Estimate, dense | 10 µs |
| Merge two sketches of 10,000 items | 13 µs |
| Save a dense sketch | 181 ns |
| Write a dense sketch into a reused buffer | 665 ns |

These are the best of at least four rounds on an Apple M4 with Blood 0.0.19. For your own numbers, run `blood bench` in a checkout of this repo.

## Good to know

- `insert` takes a `str` or bytes. If you have a good 64-bit hash already, use `insert_hash`.
- `append_binary` adds a saved sketch to the end of a `std.bytes.Bytes`.
- Two sketches that counted the same items can be saved as different bytes, so compare their estimates instead.
- The binary format and the estimates are those of [axiomhq/hyperloglog](https://github.com/axiomhq/hyperloglog), so each library can read what the other writes. The older version 1 format loads too.
- To tell errors apart, compare `e.kind` with a variant such as `.TooShort`. `"$e"` is the message.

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

This library is based on [axiomhq/hyperloglog](https://github.com/axiomhq/hyperloglog) by Seif Lotfy, Axiom and others. The estimator is LogLog-Beta, from [a paper by Jason Qin, Denys Kim and Yumei Tung](https://arxiv.org/pdf/1612.02284). The hash is [MetroHash](https://github.com/jandrewrogers/MetroHash) by J. Andrew Rogers.

It is MIT licensed. [LICENSE](LICENSE) also has the licenses of the hash and of the set of new items.

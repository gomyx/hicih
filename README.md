# hicih

JSON lines query tool: hicih filters and summarizes newline delimited JSON from the terminal without loading the whole file.

## Why another one

General JSON processors are expressive and slow to learn. Most questions asked of a log file are small: which records have status 500, how many per route, what is the slowest. hicih covers those with flags instead of a language.

## Examples

```sh
hicih app.log --where status=500 --pick ts,path
hicih app.log --group path --count
hicih app.log --where 'ms>800' --top 5 ms
```

Nested fields use dots, as in `req.headers.host`, and array elements use a number, as in `tags.0`.

## Flags

| Flag | Effect |
|---|---|
| `--where` | keep records matching a comparison, repeatable |
| `--pick` | print only the named fields |
| `--group` | bucket by a field |
| `--count` | count per bucket |
| `--top` | largest N by a numeric field |
| `--tsv` | tabular output for spreadsheets |

Repeated `--where` flags combine with AND. For OR, run twice or use the `in` operator, as in `status in 502,503`.

## Bad input

Real logs contain stack traces, half written lines and the occasional startup banner. A line that fails to parse is counted, not fatal, and the total is printed to standard error at the end. Pass `--strict` to stop at the first one with its line number.

## Memory and speed

Records are handled one at a time. `--group` holds one counter per distinct value and `--top` holds a heap of N items, so the footprint depends on the question and not the file size. Gzip and zstd files are decompressed on the fly based on their magic bytes.

## Following a live file

`--follow` keeps reading as the file grows and reopens it after rotation by watching the inode. Group counts are then redrawn every two seconds, which is enough to watch a deploy settle.

## Exit status

The result is 0 if any record matched, 1 if none did and 2 on a usage error, following the grep convention so it slots into shell conditionals.

## Comparisons

The operators are `=`, `!=`, `<`, `>`, `~` for a regular expression and `in` for a list. Values are compared as numbers when both sides parse as numbers and as text otherwise. A missing field never matches, not even `!=`, so records without a status are not mistaken for successful ones; use `--missing status` to find them.

## Timestamps

Time filters accept `--since 15m` or an absolute RFC 3339 instant and apply to the field named by `--time-field`, which defaults to `ts`. Records with an unreadable time are counted alongside the parse failures.

## Composing

Output is JSON lines again unless you ask for a table, so one invocation can feed the next or be piped into any other tool.

## Installation

The program is one static binary with no runtime to install, so it can be copied onto a production host during an incident and deleted afterwards. It reads files and standard input and writes nothing except its results.

## When another tool fits better

Reshaping documents, joining two logs or computing percentiles over hours of data are better done with a real query engine. hicih is for the first five minutes of looking. The binary is under five megabytes, small enough to copy over a slow shell session.

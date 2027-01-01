# eider-kv

**An embedded key-value store for [Eider](https://github.com/eider-lang/eider-lang) services that run on one host.**

[Reference](docs/reference.md) · [What is guaranteed](docs/reference.md#what-is-guaranteed) · [What is not](docs/reference.md#what-is-not-guaranteed-and-not-provided) · [Example program](examples/table)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. It has been tested on Linux only, and damaged data is detected, not
> repaired, so keep backups. Read [what is not guaranteed](docs/reference.md#what-is-not-guaranteed-and-not-provided) before you
> trust it with data you can't lose.

- **Nothing to run beside your program.** The store is a directory that your process opens. It is written in Eider on `std`, with no C
  code.
- **Keys in order.** Scan a range or a prefix, forward or in reverse, with a limit. Cursors read long ranges a piece at a time.
- **All or nothing.** A batch of up to 1024 puts, deletes and checks is applied as a whole or not at all, also after a crash.
- **Writes that depend on what you read.** Every item has a version, and a write can require it. A transaction reads and writes, and
  by default its commit fails if anything it read has changed.
- **Readers never wait for the writer.** Tasks and threads share one store, and a snapshot keeps showing the moment it was taken.
- **Failure is tested.** The tests inject failed and short writes, failed fsyncs, full disks and power losses. You choose when writes
  are given to fsync; the default is before each write returns.

## Get started

```sh
eider add kv --git https://github.com/eider-lang/eider-kv.git --version 0.14.0
```

This grants the package `clock`, `fs` and `io`: files and fsync, descriptor reads and writes, and the clock of one sync option. Then
`import kv`. Keys and values are bytes (`List[u8]`), and every operation returns a `Result`.

## Examples

### Put, get, and a write that depends on a version

```rust
import kv

fn basics(dir: List[u8]) -> Result[bool, kv.Error] uses fs, io, clock {
    let st = kv.open(dir, kv.options())?

    let v1 = st.put("fruit/apple".bytes(), "green".bytes())?
    let v2 = st.put("fruit/plum".bytes(), "blue".bytes())?
    match st.get("fruit/apple".bytes())? {
        Some(item) => print("apple: {item.value.len()} bytes, version {item.version}")
        None => print("apple: absent")
    }

    // a write that depends on what was read: it goes through only if the item still has
    // the version that was read
    let seen = st.version("fruit/apple".bytes())?
    let v3 = st.put_if("fruit/apple".bytes(), "red".bytes(), kv.Version(seen))?
    match st.put_if("fruit/apple".bytes(), "brown".bytes(), kv.Version(seen)) {
        Ok(_) => print("written")
        Err(kv.Conflict(_, now)) => print("not written: the version is {now}, not {seen}")
        Err(e) => return Err(e)
    }

    let was_there = st.delete("fruit/plum".bytes())?
    print("versions {v1}, {v2}, {v3}; plum was there: {was_there}; {st.len()?} entry left")
    st.close()?
    Ok(true)
}

fn main() uses fs, io, clock {
    match basics("fruit.db".bytes()) {
        Ok(_) => {}
        Err(e) => print("failed: {e}")
    }
}
```

The first run prints:

```text
apple: 5 bytes, version 1
not written: the version is 3, not 1
versions 1, 2, 3; plum was there: true; 1 entry left
```

### A transaction

`commit` applies both puts or neither. If another task changed one of the accounts meanwhile, it returns `Conflict` and the loop tries
again.

```rust
import std.bytes
import kv

fn balance(item: Option[kv.Item]) -> u64 {
    match item {
        Some(it) => bytes.parse_u64(it.value).unwrap()
        None => 0
    }
}

fn transfer(st: kv.Store, from: List[u8], to: List[u8], amount: u64) -> Result[bool, kv.Error] uses fs, io, clock {
    while true {
        let mut t = st.begin()?
        let a = balance(t.get(from)?)
        let b = balance(t.get(to)?)
        if a < amount {
            t.rollback()
            return Ok(false)
        }
        let p1 = t.put(from, bytes.from_u64(a - amount))?
        let p2 = t.put(to, bytes.from_u64(b + amount))?
        match t.commit() {
            Ok(_) => return Ok(true)
            Err(kv.Conflict(_, _)) => {}       // an account was changed meanwhile: once more
            Err(e) => return Err(e)
        }
    }
    Ok(false)
}

fn main() uses fs, io, clock {
    let st = kv.open("bank.db".bytes(), kv.options()).unwrap()
    let v = st.put("account/a".bytes(), "100".bytes()).unwrap()
    let first = transfer(st, "account/a".bytes(), "account/b".bytes(), 30).unwrap()
    let second = transfer(st, "account/a".bytes(), "account/b".bytes(), 500).unwrap()
    print("moved 30: {first}, moved 500: {second}")    // moved 30: true, moved 500: false
    st.close().unwrap()
}
```

[examples/table](examples/table) is a longer program: a table with partition and sort keys, conditional puts, pages and a transaction
over two partitions.

## More in the reference

| Topic | |
|---|---|
| [Scans and cursors](docs/reference.md#scans), [snapshots](docs/reference.md#snapshots-and-read-modify-write), [batches](docs/reference.md#batches) | Reading ranges, and writes that belong together |
| [Transactions](docs/reference.md#transactions) | Two isolation levels, and exactly what each prevents |
| [Partition and sort keys](docs/reference.md#partition-key-and-sort-key) | `kv.keys`: two-part keys that sort correctly |
| [Options and upkeep](docs/reference.md#options-and-upkeep) | When to fsync, cache size, compaction, `check` |
| [Read-only opens](docs/reference.md#read-only-opens) | Several processes reading one store |
| [Salvage](docs/reference.md#salvage) | Copying what can be verified out of a damaged store |
| [When the operating system fails](docs/reference.md#when-the-operating-system-fails) | What each I/O error does to the store |
| [File format](docs/reference.md#the-file-format), [benchmark](docs/reference.md#benchmark) | The bytes on disk, and measured times |

## Limits

- One process opens a store for writing, and then no other process can open it, read-only included.
- With the sync options `Every(ms)` and `Never`, a power loss can lose the writes since the last fsync.
- `open` can go back many writes, without an error, when a file is damaged. If you suspect damage, run
  [salvage](docs/reference.md#salvage) before `open`, on a copy.
- Checksums find accidents. They do not protect against someone who can write the file.
- After a failed fsync, or a failed write that could not be taken back, the store refuses writes until it is opened again.
- The file grows until it is compacted, and writers wait for a compaction. Nothing is compressed, and there are no secondary indexes
  and no TTL.
- Keys are at most 4096 bytes, values 4 MiB, and a batch or transaction 1024 keys and 16 MiB.

The full lists are [what is guaranteed](docs/reference.md#what-is-guaranteed),
[what is not guaranteed](docs/reference.md#what-is-not-guaranteed-and-not-provided) and [limits](docs/reference.md#limits).

## Development

```sh
sh scripts/build.sh     # check every module
sh scripts/test.sh      # build, then run the tests and the example
```

[docs/development.md](docs/development.md) describes the tests, the modules and the versions.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).

<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-store: Records that change together, or not at all. The picture is of Harvest Moon, a dark red rattlesnake under an orange autumn moon.">
</p>

<h1 align="center">rattle-store</h1>

<p align="center">
  <b>Typed records for <a href="https://github.com/anthropics/rattle">Rattle</a> that change together, or not at all.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-store/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-store/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#what-a-change-promises">What a change promises</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Read some records, decide, and write some records. If anybody changed them in between, the store runs your code again with the new ones. There is no lock to take, and no half-finished change to clean up.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::io;
use std::process::ExitCode;

use json::{FromJson, ToJson};
use store::{Folder, Memory, Storage, Store};

#[derive(FromJson, ToJson)]
struct Account {
    cents: u64,
}

/// Both records change, or neither does.
fn pay<S: Storage>(store: &Store<S>, from: &str, to: &str, cents: u64) -> io::Result<bool> {
    let accounts = Folder::root().folder("accounts")?;
    let (from, to) = (accounts.key(from)?, accounts.key(to)?);
    store.change(|change| {
        let (Some(payer), Some(payee)) = (change.get::<Account>(&from)?, change.get::<Account>(&to)?) else {
            return Ok(false);
        };
        let (Some(less), Some(more)) = (payer.cents.checked_sub(cents), payee.cents.checked_add(cents)) else {
            return Ok(false);
        };
        change.put(&from, &Account { cents: less })?;
        change.put(&to, &Account { cents: more })?;
        Ok(true)
    })
}

fn run() -> io::Result<()> {
    let store = Store::new(Memory::new());
    let accounts = Folder::root().folder("accounts")?;
    store.change(|change| {
        change.put(&accounts.key("ana")?, &Account { cents: 500 })?;
        change.put(&accounts.key("ben")?, &Account { cents: 0 })
    })?;
    base::print(&format!("paid: {}, then: {}\n", pay(&store, "ana", "ben", 400)?, pay(&store, "ana", "ben", 400)?));
    for (name, account) in store.list::<Account>(&accounts, "", 10)? {
        base::print(&format!("{name}: {} cents\n", account.cents));
    }
    Ok(())
}

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        Err(_) => ExitCode::FAILURE,
    }
}
```

`pay` works the same with records in files, in PostgreSQL, and in memory. The app picks one when it is built, and carries only that one. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `Store::new(storage)` | Your records, kept in the storage that you give it |
| `change` | Read and write any number of records, all or nothing |
| `get`, `list` | One record, or one page of a folder, as your own types |
| `Folder`, `Key` | Names in folders, so that one person's records never mix with another's |
| `ready` | Whether the storage answers, for a health check |
| `Store::memory()` | The same store in memory, for a test of your app |
| `Storage`, `check` | Three functions to write for another kind of storage, and a test of everything that they promise |

Where the records can be:

| Library | Records in |
|---|---|
| [rattle-store-files](https://github.com/jtrefry/rattle-store-files) | Files on your server's disk |
| [rattle-store-postgres](https://github.com/jtrefry/rattle-store-postgres) | A PostgreSQL database |
| `Memory`, in this one | Memory, until the program ends |

## What a change promises

- **All of it is saved, or none of it**, also when the power goes out half way.
- **Nobody comes between.** If a record that it read has changed since, the work runs again on the new one. After 50 tries it gives up with an error.
- **An error is as good as an answer.** "Not enough money" always comes from records that were all there at one moment.
- **The work may run more than once.** So it should only read and write records. To send an email as well, add a job with [rattle-jobs](https://github.com/jtrefry/rattle-jobs).

After an error from the storage itself, such as a lost connection, the change was saved whole or not at all, and you cannot know which. To be safe, read the record again.

`list` is not part of a change. A name has 1 to 64 letters, digits, `-` or `_`, so a name that somebody sends can never leave its folder. Records are JSON, and a new field must be an `Option` if there are old records without it.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add store
```

In any other, add this to `MODULE.bazel`, and `@rattle_store//:store` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_store")
local_path_override(
    module_name = "rattle_store",
    path = "../rattle-store",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base` and `rattle-json` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its accounts, scores, and snakes are in the store of Rattle Tiny API today, which this library will replace. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **No queries.** It finds records by name and lists folders in order. For questions about many records at once, use your own tables with [rattle-postgres](https://github.com/jtrefry/rattle-postgres).

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on [rattle-json](https://github.com/jtrefry/rattle-json) and [rattle-base](https://github.com/jtrefry/rattle-base). [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Harvest Moon. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.

<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-store: Save several changes together, or none of them. The picture is of Harvest Moon, a dark red rattlesnake under an orange autumn moon.">
</p>

<h1 align="center">rattle-framework-store</h1>

<p align="center">
  <b>Saves the data of your <a href="https://github.com/anthropics/rattle">Rattle</a> app. Several changes are saved together, or not at all.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-store/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-store/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#what-does-a-store-do">What does a store do?</a> · <a href="#how-do-you-move-money-between-two-accounts">Example</a> · <a href="#what-does-this-library-include">What does this library include?</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## What does a store do?

A store keeps your app's data as records. A record is one of your own types, saved as JSON under a name such as `accounts/ana`.

You make changes inside a function that you pass to `change`. In that function, you read some records, decide what to do, and write some records. The store saves all of the writes together, or it saves none of them.

This library does not decide where the records are kept. You choose that by adding a second library:

| Library | Where records are kept |
|---|---|
| [rattle-framework-store-files](https://github.com/jtrefry/rattle-framework-store-files) | The records are kept in files on your server. |
| [rattle-framework-store-postgres](https://github.com/jtrefry/rattle-framework-store-postgres) | The records are kept in a PostgreSQL database. |
| `Memory`, which is included here | The records are kept in memory until the program ends. This is useful for tests. |

If you are building an app, start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why does the store save several changes together?

Imagine moving money between two accounts. If the program stops after taking money from the first account, the money is gone. If two people pay from the same account at the same moment, one of the payments could overwrite the other. Saving every write together, and checking that nobody else changed the records in the meantime, prevents both problems.

The place where the data is kept is a separate library, so that your app includes only the storage it uses. You can start with files and later move to PostgreSQL by changing one line.

## How do you move money between two accounts?

This program moves money between two accounts. The second payment fails because there is not enough money left, so nothing changes.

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

`pay` works the same way with files, with PostgreSQL, and in memory. CI builds this program on every change, and the compiler proves that it cannot panic.

## What does this library include?

| Name | What it does |
|---|---|
| `Store::new(storage)` | Creates a store that keeps records in the storage you give it. |
| `change` | Reads and writes any number of records, and saves them all together. |
| `get`, `list` | Reads one record, or one page of the records in a folder. |
| `list_text`, `rename` | Lists records with their text as it is saved, and moves a record as it is. Both also work for a record that is not valid JSON. |
| `Folder`, `Key` | These are the names for records. Give each user a folder of their own, so that their records never mix. |
| `ready` | Checks that the storage is working, for a health check. |
| `Store::memory()` | Creates a store in memory, to test your app. |
| `Storage`, `check` | `Storage` is the trait to implement for a new kind of storage. `check` is a test that checks your implementation. |

## What happens if two changes overlap?

Before it saves, the store checks whether any record that your function read has changed since. If one has, it throws the writes away and runs your function again with the new data. After 50 tries it returns an error. In a web app, the visitor gets a `503` response.

This has two consequences:

- Your function may run more than once, so it should only read and write records. To do something else as well, such as sending an email, add a job with [rattle-framework-jobs](https://github.com/jtrefry/rattle-framework-jobs).
- Errors that your function returns can be trusted too. If it answers "not enough money", that was true for the saved data at that moment.

## What else should you know?

- If the connection to the storage breaks during a save, you get an error, and the save either happened completely or not at all. Read the record again to find out which.
- You cannot use `list` inside `change`.
- If a record is damaged or has another type, `get` and `list` return an error. Use `list_text` to find it, and `rename` to move it out of the way.
- A name can have 1 to 64 letters, digits, `-` or `_`. Because of that, a name that comes from a visitor can never point outside its folder.
- If you add a field to a type that already has saved records, make it an `Option`. The old records do not have that field.

## How do I add this library to my app?

If you created the app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), a script adds this library and any other libraries that it needs. If you set up the app by hand, you clone this library and point Bazel at that folder, or you use the unofficial community registry. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) has the shared instructions for those two ways. This library's module is `rattle_framework_store`.

If you created your app with rattle-framework, run this in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add store
```

The script also adds `rattle-framework-base` and `rattle-framework-json`, because this library needs them.

If you set up your app by hand and you clone the library, put this library next to the app. Then add this to `MODULE.bazel`, and add `@rattle_framework_store//:store` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_store")
local_path_override(
    module_name = "rattle_framework_store",
    path = "../rattle-framework-store",
)
```

Add entries for `rattle-framework-base` and `rattle-framework-json` in the same way.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its accounts, scores, and snakes are saved with this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## What should you know before you use it in production?

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that a key or a folder is only ever made from names with 1 to 64 letters, digits, `-` or `_`, so no name can lead out of its folder. If a change writes the same key more than once, it is proved that only the last write is kept. For everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- Running out of memory still stops the program.

## Where can you read more?

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Harvest Moon. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and it is not in the game yet.

This library uses the MIT License. See [LICENSE](LICENSE). It is an independent project, and it is not affiliated with Anthropic.

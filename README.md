<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-store: Records that change together, or not at all. The picture is of Harvest Moon, a dark red rattlesnake under an orange autumn moon.">
</p>

<h1 align="center">rattle-store</h1>

<p align="center">
  <b>Typed records for <a href="https://github.com/anthropics/rattle">Rattle</a> that change together, or not at all.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

Read some records, decide, and write some records. If anybody changed them in between, the store runs your code again with the new ones. There is no lock to take, and no half-finished change to clean up.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use std::io;

use json::{FromJson, ToJson};
use store::{Folder, Storage, Store};

#[derive(FromJson, ToJson)]
pub struct Account {
    cents: u64,
}

/// Move money between two accounts: both records change, or neither does.
pub fn pay<S: Storage>(store: &Store<S>, from: &str, to: &str, cents: u64) -> io::Result<bool> {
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
```

The same function works with records in files, in PostgreSQL, and in memory for a test. The app picks one when it is built, and carries only that one.

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `change` | Read and write records, all or nothing |
| `get`, `list` | Read one record, or a page of them, as your own types |
| `Folder`, `Key` | Names in folders, so that one person's records never mix with another's |
| `Store::memory()` | A store for tests, with nothing to set up |
| `Storage` | Three functions to write for another kind of storage, and `check` to test it with |

The code inside `change` may run more than once, so it should only read and write records. To do something else as well, such as sending an email, add a job with [rattle-jobs](https://github.com/jtrefry/rattle-jobs).

## Until it is here

`Store` in [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) keeps records today. It saves one record at a time.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its accounts, scores, and snakes are in the store of Rattle Tiny API today, which this library will replace. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on `rattle-json`, `rattle-base`. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

The snake at the top is Harvest Moon. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.

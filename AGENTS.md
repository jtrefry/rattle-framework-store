# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: what storage must do, records that change together, and records in memory for tests. Anything else belongs in another library.
- It may be built on `rattle-framework-json`, `rattle-framework-base`, and nothing else.
- What storage must do is in `src/check.rt`. A new promise in `Storage` needs a line there, so that every kind of storage is tested for it.
- **A record's name can't lead out of its folder.** Every `Key` and every `Folder` but the first is made by `joined`, whose contract says which names are taken and which are refused.
- **A change writes each key once at most, and its last write counts.** `Change::write` has a contract for this, and `proofs/Writing.antt` proves it. Everything that writes goes through it.
- Test two changes that meet each other, a record that is read as another type, and one that is not JSON.
- `README.md` shows `examples/pay.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.

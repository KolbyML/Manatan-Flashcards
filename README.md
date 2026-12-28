# Manatan Flashcards extensions

> **SDK development has moved to [KolbyML/Manatan](https://github.com/KolbyML/Manatan).**
> Use the main repository for SDK issues and contributions. The new workspace
> paths are [`crates/manatan-flashcards-sdk/`](https://github.com/KolbyML/Manatan/tree/master/crates/manatan-flashcards-sdk) and [`docs/flashcards/`](https://github.com/KolbyML/Manatan/tree/master/docs/flashcards).

This repository continues to host [extensions](extensions/), the
[shared catalog](catalog/README.md), and the [update feed](updates/README.md)
for [Manatan Flashcards](https://manatan.com/srs). Existing installations
and crates.io dependencies need no changes.

## Building extensions in this checkout

The [SDK 0.1.0 developer preview](https://crates.io/crates/manatan-flashcards-sdk/0.1.0)
is available on crates.io. Standalone projects can use:

```toml
manatan-flashcards-sdk = "=0.1.0"
```

Use the local workspace dependency when developing this repository. The
extension protocol remains `manatan:srs`, preserving existing host compatibility.

The [local SDK](crates/manatan-flashcards-sdk/) and its [WIT interface](crates/manatan-flashcards-sdk/wit/world.wit)
remain available so the extensions here can build independently.

## Quickstart

```rust
use manatan_flashcards_sdk::{collection, Extension};

#[derive(Default)]
struct DeckCounter;

impl Extension for DeckCounter {
    fn render(&mut self, surface: String, _ctx: String) -> String {
        if surface != "dashboard" { return String::new(); }
        format!("<p>You have {} decks.</p>", collection::list_decks().len())
    }
}

manatan_flashcards_sdk::export_extension!(DeckCounter);
```

Then build it into a component and zip it with a `manifest.json` — see
[`docs/AUTHORING.md`](docs/AUTHORING.md).

For a complete standalone project and a local `.mext` packaging command, see
the [Deck Counter tutorial example](examples/deck-counter). It builds against
the published SDK and requests only read access to the collection.

## What an extension can do

See [the capability guide](docs/CAPABILITIES.md) for the available interfaces,
examples, and sandbox boundaries. The contract describes the extension API;
individual host versions and platforms can have different capabilities.

| Interface | Powers |
|---|---|
| `collection` | search; read/write notes, cards, decks, note types, tags; find-and-replace; **review history & forecast**; media |
| `scheduler` | answer, reschedule, bury/suspend, flags, deck options, custom scheduling |
| `reviewer` | current card, show answer, answer, bury/suspend, flag, mark, replay, undo, edit note |
| `ui` | menu/toolbar/shortcut commands, browser columns, editor buttons, notifications, dialogs, selection |
| `files` | user-mediated open/save (import/export — no ambient filesystem) |
| `media` | audio playback, text-to-speech, screenshot, clipboard |
| `net` | allowlisted `fetch` and host-managed local HTTP listeners |
| `store` | per-extension key-value + user-editable config |
| `tasks` | background timers |
| `host` | logging, time, theme, locale, API version |

Extensions react to ~30 lifecycle/event hooks (review, note/card data, editor,
browser, sync…), render HTML into **surfaces** (`dashboard`, `overview`,
`reviewer`, `browser`, `editor`, `stats`), transform card HTML, and implement
custom `{{filter:field}}` template filters.

## Repository guides

- [Extension authoring](docs/AUTHORING.md)
- [Permissions and capabilities](docs/CAPABILITIES.md)
- [Local verification](docs/RELEASING.md)

## License

MIT © Kolby Moroz Liebl. See [LICENSE](LICENSE).

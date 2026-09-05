# Chat Filter

## What it does

The chat filter censors **banned words** in chat messages before anyone else sees them.

- Banned words are loaded from `plugins/DuelPlugin/filter.yml` (`banned-words` list, ~55 words by default).
- Matching is **case-insensitive** and tolerates separators (spaces, dots, underscores, dashes, asterisks, commas, `!`, `?`).
- Offending letters are replaced with `*` (non-letters are kept).

## Configuration

Edit `plugins/DuelPlugin/filter.yml`:

```yaml
banned-words:
  - write
  - your
  - words
  - here
```

Reload with `/da reload` or a server restart / `/reload`.

## Behavior

- Censored text is what **everyone** sees (the sender keeps their own message).
- There is **no kick** and **no warning** for using filtered words.
- There is **no bypass permission** for the filter.

> **Note:** the `duelplugin.bugreport.bypass` permission only removes the `/bugreport` cooldown — it does not affect the chat filter.
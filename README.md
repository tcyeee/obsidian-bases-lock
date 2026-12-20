# Bases Lock

Keep your reading list in order as you browse your Obsidian notes. In **Reading view**, select **Lock** to hide an embedded base’s toolbar. A stray click on a column header can no longer reshuffle your list.

![Desktop illustration showing the reading list before and after locking. The toolbar disappears, the rows stay in order, and hovering reveals Locked above the table to restore the toolbar.](./assets/bases-lock-en.png)

![Screen recording showing how to select Lock to hide the toolbar, then hover and select Locked to restore it.](./assets/1.gif)

[简体中文](./i18n/README.zh.md) · [Install Bases Lock](https://community.obsidian.md/plugins/bases-lock)

## Install

1. In Obsidian 1.9.0 or later, open **Settings → Core plugins** and enable **Bases**.
2. Go to **Settings → Community plugins → Browse** and search for **Bases Lock**.
3. Select **Install**, then **Enable**.

For a manual install, download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/tcyeee/obsidian-bases-lock/releases/latest). Put all three in `.obsidian/plugins/bases-lock/` inside your vault, restart Obsidian and enable **Bases Lock** under **Community plugins**.

## Lock your first table

1. Open a note with an embedded base. Starting with an empty note? Open the **Command palette** and run **Bases: Insert new base**.
2. Switch the **note** to **Reading view**. Look for **Lock** at the right end of the embedded toolbar. In a narrow pane, look for an open padlock.
3. Select **Lock**. The toolbar disappears. You can still see the column names, but clicking them no longer changes the sort order.

To bring the toolbar and header controls back, **hover over the table** and select **Locked** just above its top-right corner. **On mobile**, tap the closed padlock there. It stays visible while locked.

**Can’t find the button?** Switch to Reading view in the note that contains the embed. The button won’t appear in the editor or in a standalone `.base` file. For a file embed, use a link ending in `.base` such as `![[Books.base]]`. Links to a specific view such as `![[Books.base#Table]]` are unsupported.

## What the lock changes

**This is a safeguard against stray clicks.** It doesn’t change permissions or make cells, notes or the underlying `.base` file read-only.

Each toggle writes a marker to the **Markdown note containing the embed**. That’s how the lock survives reopening. The plugin leaves the `.base` file alone and doesn’t scan your vault. If note A displays note B and the table is in B, the marker goes in B.

### File embeds

The link keeps its format. Locking adds `|x` and unlocking leaves `|o`. If the link has no display name, the plugin uses the file name without its extension.

| Original embed | Locked | Unlocked again |
| --- | --- | --- |
| `![[Books.base]]` | `![[Books.base\|Books\|x]]` | `![[Books.base\|Books\|o]]` |
| `![List](Books.base)` | `![List\|x](Books.base)` | `![List\|o](Books.base)` |

If you embed the same path more than once in a note, those copies share a lock state. Only the first matching link is rewritten, with Markdown links taking precedence over wiki links. Use separate notes if you need independent locks for the same file.

### Inline bases

You can also paste this block into a note and switch to Reading view to try the lock without creating a separate file.

````markdown
```base
views:
  - type: table
```
````

Locking changes the opening line to `` ```base x ``. Unlocking removes the `x`. Each block has its own lock, even alongside file embeds.

[License](./LICENSE) · [Contact](mailto:tcyeee@outlook.com)

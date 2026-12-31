# mint 🌿

Two people edit the same text, one of them goes offline, and they still end up with the same document. No server decides who wins.

This is a small text CRDT written from scratch in plain JavaScript, with a page that shows what it is doing. No dependencies, no build.

**[Try it in your browser](https://chrisdco.github.io/mint/crdt-playground/)** and press **Run offline demo**.

![Two editors holding the same text after an offline edit, with the operation log and the ID of every character](docs/demo.png)

## How it works

Every character gets an ID that never changes and sorts between its neighbours. Inserting between `10A` and `20A` might create `17B`: a number for the position, and a letter for who typed it. Every copy sorts by ID, so every copy ends up in the same order, whatever order the edits arrive in.

- **Room between any two characters.** When the numbers run out, the ID grows another level.
- **Same edit twice.** An insert that is already there is ignored.
- **Delete before insert.** Messages can arrive out of order, so an early delete is remembered until its character turns up.
- **Offline.** Edits wait in a queue and are swapped on reconnect.

The core is one file, [`crdt.js`](crdt-playground/crdt.js). The approach follows Logoot.

## What it gets wrong

Run the demo and look closely. One side types `hello `, the other types `world`, and the result is something like `hweolrlldo`.

Both copies agree, so the CRDT kept its promise. The text is still nonsense, because two words typed in the same place get shuffled together. **Agreeing is not the same as making sense**, and that gap is why real editors use algorithms that keep each person's run of typing together.

Other limits:

- Finding a position is a linear scan, which is fine here and slow for long documents.
- An insert delivered again after its delete would bring the character back. The demo network never does that.
- Plain text only, and a refresh clears it.

For a real product, use [Yjs](https://github.com/yjs/yjs) or [Automerge](https://github.com/automerge/automerge). I use Yjs in [VimTex](https://github.com/chrisdco/VimTex); I built this to understand what it does for me.

## Run it

Open `crdt-playground/index.html`, or run the tests with Node 22:

```bash
npm test
```

Six tests cover ID ordering, edits in the same place, offline merges, early deletes, and random editing on two copies.

## Licence

[MIT](LICENSE)

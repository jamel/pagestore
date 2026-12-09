# B+tree example

The B+tree uses PageStore's public API to store byte-string keys and values.
The `kv` command stores the tree in a directory and uses a write-ahead log
(WAL) to recover after a crash.

| File | Contents |
| --- | --- |
| [`btree.h`](btree.h) | Declares functions to create trees, put, get and delete entries, scan with cursors and check tree structure. |
| [`btree.c`](btree.c) | Implements the B+tree and documents its page layouts. |
| [`kv.c`](kv.c) | Implements the `kv` command. |
| [`test_btree.c`](test_btree.c) | Compares tree operations with a sorted-array model. |
| [`test_kv.sh`](test_kv.sh) | Tests `kv` commands and WAL replay end to end. |

## Run the example

From the repository root, run `./dev.py build --example` to build the library
and examples. The build puts `kv` at `build/debug/examples/btree/kv`. Add
`--release` to build under `build/release`. The commands below assume `kv` is
on your `PATH`.

```sh
$ kv data put user:1 alice
$ kv data put user:2 bob
$ kv data get user:1
alice
$ kv data scan --prefix user:
user:1	alice
user:2	bob
$ awk 'BEGIN { for (i = 0; i < 100000; i++) printf "key%06d\tvalue %d\n", i, i }' |
    kv data load -
loaded 100000 entries
$ kv data stats
keys            100002
height          3
leaf pages      647, 98% full
inner pages     4, 67% full
...
$ kv data check
ok: 100002 keys in 652 pages
```

Run `kv --help` for the full list of commands and options.

Use `--no-checkpoint` to leave the change in the WAL. The next time `kv`
opens the store, it replays the record.

```sh
$ kv --no-checkpoint data put late arrival
$ kv -v data get late
kv: store: WAL data/wal opened: ...
kv: store: recovered 1 WAL records (LSNs 100004..100004) above the durable LSN 100003
arrival
```

## Using PageStore

- **Writes.** `kv` starts a store operation at the next log sequence number
  (LSN). It changes the tree and appends a logical record to the WAL. For a
  single put or delete, it flushes the WAL before committing. `kv load`
  flushes it every 1,024 entries and at the end of the load. If an operation
  fails, `kv` aborts it and PageStore discards its page changes.
- **Recovery.** `kv` replays records with LSNs above the last checkpoint's
  LSN. It uses the same function to apply new records and replay old ones.
- **Reads.** Each reader uses a snapshot to see a consistent tree while
  another thread writes. The tests cover concurrent reads and writes.
- **Checkpoints.** By default, `kv` calls `ps_checkpoint` before closing the
  store. PageStore flushes the WAL through the checkpoint's LSN before
  writing pages.

The caller keeps the ID of the tree's meta page so it can open the tree.
`kv` uses page 1, the first page PageStore allocates to a caller in a new
store. Page 0 holds the allocator's bitmap. `kv` checks the ID when it
creates the tree. The B+tree API accepts any valid meta page ID.

## Pages

The tree uses three page types. The meta page records the root's page ID,
the tree's height and its key count. Inner nodes hold separator keys and
child page IDs. Leaves hold keys and values, and each leaf stores the ID of
the next leaf in key order.

![The meta page, page 1, points to the root on page 10. The root points to inner nodes on pages 4 and 9, and they point to leaves on pages 2, 7, 3, 5, 6 and 8, linked in key order. In the store's page IDs, page 0 holds the bitmap and the tree's page types mix from page 1 to page 10. Bars show the layout of each page type after the page header.](../../docs/images/btree-pages.svg)

The figure shows the tree after `kv load` inserts 16 keys of about 1,000
bytes in random order. Splits allocate pages as the tree grows, and a node
keeps its page ID, so the page types mix in the store and leaf order differs
from page order. When the root splits, the new root gets a new page, and the
meta page records its ID.

## Design notes

- Nodes store variable-length cells in slotted pages. With 4 KiB pages, a
  key can use up to 1,006 bytes. A key and value together can use up to
  1,008 bytes. The example stores the whole value in the leaf cell.
- Each leaf stores the ID of its right sibling. Scans follow those IDs.
- When a leaf splits, the B+tree adds the shortest key prefix that separates
  the two leaves to the parent.
- During a run of ascending or descending inserts, a node splits next to
  the new entry. The split leaves the old node full, even when a sorted load
  inserts into the middle of the tree. Other splits divide cells by byte
  count.
- If a delete leaves a node less than a quarter full, the B+tree tries to
  merge it with a sibling or move entries from that sibling.

## Tests

```sh
./dev.py test --example --label example
```

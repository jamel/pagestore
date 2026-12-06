# PageStore

PageStore is a C11 library for building data structures on fixed-size pages.
Build trees, indexes, logs or queues while PageStore handles page allocation,
caching, snapshots and checkpointing. You define the page contents and connect
pages by ID.

![A B+tree and a message log are pages that point to each other by ID. PageStore places them in one logical page space; each page has a 24-byte header and your payload. PageStore provides page access, operations, snapshots and checkpoints, and stores pages in files, memory or your own backend through ps_backend. An optional write-ahead log replays your records.](docs/images/page-store.svg)

Pages form a contiguous logical address space. Every page in a store has the
same size (4 KiB by default), with a 24-byte header followed by caller-owned
payload. Physical storage is up to the backend.

The [core API](include/pagestore/pagestore.h) provides:

- **Page access:** allocate, read, write and free pages by ID.
- **Operations:** one writer groups page changes and commits or aborts them
  together.
- **Snapshots:** concurrent readers see a consistent committed view.
- **Checkpoints:** write committed pages to the backend, explicitly or in the
  background.

Here two pages are linked by ID, committed together, read back through a
snapshot and written to disk. Error checks are left out: every call that
returns `int` gives 0 or an errno.

```c
ps_config cfg;
ps_config_init(&cfg);
ps_store *s;
ps_open("mystore", &cfg, PS_CREATE, &s);

/* One writer changes pages in an operation: all or nothing. */
ps_op_begin(s, ps_lsn_next(ps_committed_lsn(s)));
ps_page_id head, tail;
ps_page *hp, *tp;
ps_alloc(s, &head, &hp);
ps_alloc(s, &tail, &tp);
ps_put_le32((u8 *) hp + PS_PAGE_HEADER_SIZE, tail.raw); /* link by page ID */
strcpy((char *) tp + PS_PAGE_HEADER_SIZE, "hello");      /* payload is yours */
ps_op_commit(s);

/* Readers on any thread see a consistent committed view. */
ps_snapshot *snap;
ps_snapshot_open(s, &snap);
const ps_page *p;
ps_snapshot_read(snap, head, &p);
ps_page_id next = ps_page_id_from(ps_get_le32((const u8 *) p + PS_PAGE_HEADER_SIZE));
ps_snapshot_read(snap, next, &p);
printf("%s\n", (const char *) p + PS_PAGE_HEADER_SIZE); /* hello */
ps_snapshot_close(snap);

ps_checkpoint(s); /* write committed pages to disk */
ps_close(s);
```

A commit publishes changes in memory. On persistent storage, `ps_checkpoint`
makes the pages durable; closing the store does not checkpoint. The optional
[write-ahead log](include/pagestore/wal.h) stores caller-defined records for
replaying changes after the last checkpoint.

Storage plugs in through [`ps_backend`](include/pagestore/backend.h): seven
callbacks to open, read a page, begin/write/commit/abort a checkpoint, and close.
`ps_open` uses the built-in file backend; `ps_open_backend` accepts your own.
The tests include an [in-memory backend](tests/support/mem_backend.c) as a
working reference. A separate [VFS interface](include/pagestore/vfs.h) lets you
replace the file-system calls used by the file backend and WAL.

## Examples

- [B+tree](examples/btree): a key-value store with ordered scans and WAL recovery.
- [Message queue](examples/queue): a durable queue built from a radix array and
  message log, with concurrent producers and independent readers.

## Development

Requires Python 3.8+, CMake 3.20+, Ninja, and GCC or Clang.

```sh
./dev.py build                 # Build the library (debug)
./dev.py test                  # Build and run tests
./dev.py test --example        # Also build and test the examples
./dev.py test -p asan           # Run with ASan and UBSan
./dev.py fmt                   # Fix C formatting and includes
```

Use `--release` for optimized builds, `./dev.py presets` to list presets, and
`./dev.py test --help` for filtering and coverage options. Formatting requires
`clang-format` and `include-what-you-use`; enable the pre-commit checks with
`git config core.hooksPath scripts/hooks`.

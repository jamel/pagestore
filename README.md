# PageStore

PageStore is a C11 library for building data structures on fixed-size pages.
You define the page contents and store page IDs to link pages. PageStore
allocates and caches pages, provides snapshots, and writes checkpoints.

![A B+tree node and a message log's page map use page IDs to reference pages in the same store. The store puts a header on each page and uses a storage backend. An optional write-ahead log records changes for replay.](docs/images/page-store.svg)

Pages form a contiguous logical address space. All pages in a store have the
same size, 4 KiB by default. Each page starts with a 24-byte header. The rest
is available for your data. The backend handles physical storage.

Use the [core API](include/pagestore/pagestore.h) to manage pages and
coordinate readers and writers.

- Allocate, read, write and free pages by ID.
- Group page changes in an operation. One writer commits or aborts the group.
- Read concurrently through snapshots. Each snapshot shows the committed pages
  as they were when it opened.
- Checkpoint committed pages to the backend on demand or in the background.

The example links two pages by ID and commits them in one operation. It then
reads both pages through a snapshot and checkpoints the store. The example
omits error checks. Functions that return `int` return 0 on success or a
positive `errno` value on failure.

```c
ps_config cfg;
ps_config_init(&cfg);
ps_store *s;
ps_open("mystore", &cfg, PS_CREATE, &s);

/* Both page changes commit together. */
ps_op_begin(s, ps_lsn_next(ps_committed_lsn(s)));
ps_page_id head, tail;
ps_page *hp, *tp;
ps_alloc(s, &head, &hp);
ps_alloc(s, &tail, &tp);
ps_put_le32((u8 *) hp + PS_PAGE_HEADER_SIZE, tail.raw); /* link by page ID */
strcpy((char *) tp + PS_PAGE_HEADER_SIZE, "hello");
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

A commit publishes changes in memory. `ps_checkpoint` writes committed pages
to the backend and makes them durable. `ps_close` does not checkpoint, so call
`ps_checkpoint` first to keep recent commits. To recover changes since the
last checkpoint, record them in the optional
[write-ahead log](include/pagestore/wal.h).

`ps_open` uses the built-in file backend. `ps_open_backend` takes a custom
backend with seven callbacks. One opens the store, one closes it and one
reads pages. The other four begin a checkpoint, write pages, commit the
checkpoint and abort it. See the [`ps_backend` interface](include/pagestore/backend.h)
and the [in-memory backend used by the tests](tests/support/mem_backend.c).

To replace the file-system calls used by the file backend and write-ahead log,
implement the [virtual file system interface](include/pagestore/vfs.h).

## Examples

- The [B+tree](examples/btree) implements a key-value store with ordered scans
  and write-ahead log recovery.
- The durable [message queue](examples/queue) uses a radix array and a message
  log. Concurrent producers append messages, and readers track their
  positions independently.

## Development

You need Python 3.8 or later, CMake 3.20 or later, Ninja, and GCC or Clang.

```sh
./dev.py build                 # Build the library (debug)
./dev.py test                  # Build and run tests
./dev.py test --example        # Also build and test the examples
./dev.py test -p asan          # Run with ASan and UBSan
./dev.py fmt                   # Fix C formatting and includes
```

Use `--release` for optimized builds. Run `./dev.py presets` to list presets
or `./dev.py test --help` for filtering and coverage options.

Formatting requires `clang-format` and `include-what-you-use`. To enable the
pre-commit checks, run `git config core.hooksPath scripts/hooks`.

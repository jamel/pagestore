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

The example stores a message in one page and that page's ID in another.
`write_message` commits both pages and returns the head page ID. `read_message`
follows the link in a snapshot and returns a pointer to the message. Use the
pointer while the snapshot is open. The example omits error checks. PageStore
functions that return `int` return 0 on success or a positive `errno` value
on failure.

```c
#include "pagestore/bytes.h"
#include "pagestore/pagestore.h"

static ps_page_id write_message(ps_store *store, const char *message)
{
    ps_lsn next_lsn = ps_lsn_next(ps_committed_lsn(store));
    ps_op_begin(store, next_lsn);

    ps_page_id head_id, tail_id;
    ps_page *head_page, *tail_page;
    ps_alloc(store, &head_id, &head_page);
    ps_alloc(store, &tail_id, &tail_page);

    u8 *link_bytes = (u8 *) head_page + PS_PAGE_HEADER_SIZE;
    char *tail_payload = (char *) tail_page + PS_PAGE_HEADER_SIZE;
    ps_put_le32(link_bytes, tail_id.raw);
    strcpy(tail_payload, message);

    ps_op_commit(store);
    return head_id;
}

static const char *read_message(ps_snapshot *snapshot, ps_page_id head_id)
{
    const ps_page *head_view;
    ps_snapshot_read(snapshot, head_id, &head_view);

    const u8 *link_bytes = (const u8 *) head_view + PS_PAGE_HEADER_SIZE;
    ps_page_id tail_id = ps_page_id_from(ps_get_le32(link_bytes));

    const ps_page *tail_view;
    ps_snapshot_read(snapshot, tail_id, &tail_view);
    return (const char *) tail_view + PS_PAGE_HEADER_SIZE;
}

int main(void)
{
    /* (1) Open or create the store. */
    ps_config config;
    ps_config_init(&config);
    ps_store *store;
    ps_open("mystore", &config, PS_CREATE, &store);

    /* (2) Write and commit the linked pages. */
    ps_page_id head_id = write_message(store, "hello");

    /* (3) Read the message through a snapshot. */
    {
        ps_snapshot *snapshot;
        ps_snapshot_open(store, &snapshot);
        const char *message = read_message(snapshot, head_id);
        puts(message);
        ps_snapshot_close(snapshot);
    }

    /* (4) Make the committed pages durable and close the store. */
    ps_checkpoint(store);
    ps_close(store);
    return 0;
}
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

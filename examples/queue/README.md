# Message queue example

This durable message queue uses PageStore's public API. Producers append
messages concurrently. Each named reader reads messages in order and
acknowledges the ones it has processed. The queue retains the newest `cap`
messages. If the queue drops messages before a reader reaches them, the next
read reports how many it missed. The `mq` command includes a benchmark that
runs producer and reader threads in one process.

| File | Contents |
| --- | --- |
| [`radix.h`](radix.h) | Declares the radix array API for mapping dense 64-bit indexes to fixed-width values. |
| [`radix.c`](radix.c) | Implements the radix array and documents its node layout. |
| [`msglog.h`](msglog.h) | Declares the message log API for reading by sequence number, setting capacity and tracking reader positions. |
| [`msglog.c`](msglog.c) | Implements the message log and documents its page layouts. |
| [`mq.h`](mq.h) | Declares the thread-safe queue API, including blocking reads. |
| [`mq.c`](mq.c) | Implements write-ahead logging, recovery and group commit. Its opening comment explains durability and locking. |
| [`mqtool.c`](mqtool.c) | Implements the `mq` command. |
| [`test_msglog.c`](test_msglog.c) | Compares the radix array and message log against models. |
| [`test_mq.c`](test_mq.c) | Tests the queue API, concurrent access, snapshot cutoffs and power loss. |
| [`test_mq.sh`](test_mq.sh) | Tests `mq` commands and log replay end to end. |

## Run the example

From the repository root, run `./dev.py build --example` to build the library
and examples. The build puts `mq` at `build/debug/examples/queue/mq`. Add
`--release` to build under `build/release`. The commands below assume `mq` is
on your `PATH`.

```sh
$ mq data sub billing
$ mq data push hello world
0
1
$ mq data read billing --ack
0	hello
1	world
$ mq data read billing          # acknowledged, so nothing new
$ mq data readers
billing	2	0
$ mq --cap 3 small sub slow
$ mq small push a b c d e >/dev/null
$ mq small read slow
mq: slow missed 2 messages
2	c
3	d
4	e
$ mq data bench --producers 16 --readers 2
pushed 20000 messages of 100 bytes in 2.94 s: 6797 messages/s, 0.6 MiB/s
bench-0 read 20000 messages, missed 0, done at 2.94 s
bench-1 read 20000 messages, missed 0, done at 2.94 s
```

Without `--ack`, `mq read` leaves the stored reader position unchanged. The
next read starts at that position again. Run `mq --help` for the full list of
commands and options.

Every push waits for its write-ahead log (WAL) record to become durable.
Throughput depends on how long `fsync` takes and how many pushes share a
flush. On a disk where `fsync` takes about 1 ms, throughput is about 1,000
messages per second with one producer, 2,500 with four and 6,800 with
sixteen. Four producers reach about 17,600 messages per second when they
push in batches of 16.

## Layers

The queue stores messages and reader positions in the message log. The
message log uses radix arrays to find message bytes. The queue handles
thread synchronization, the WAL and recovery. It uses group commit and tracks
the highest message sequence number that is durable.

The message log and radix array write within operations that their callers
begin and commit. They read through snapshots. `mq` uses page 1 for the
log's meta page. PageStore allocates that page first in a new store, and
`mq` checks the ID when it creates the log.

## Pages

The log uses meta and data pages, and its radix arrays use leaf and inner
nodes. The meta page holds the log's state, the reader table and the page
IDs of both radix array roots and of the tail data page. Data pages hold
message bytes. Radix array leaves hold values, and inner nodes hold child
page IDs.

![The meta page, page 1, points to the message index on page 2, the page map on page 4 and the tail data page. The page map lists data pages 8, 3, 5 and 6 in log order, with two messages each. In the store's page IDs, page 0 holds the bitmap and page 7 is free between data pages. Bars show the layout of each page type after the page header.](../../docs/images/queue-pages.svg)

The figure shows a queue created with `--cap 8` after 16 pushes of messages
that fill half a data page each. Trims freed the oldest data pages, and
new data pages reused their IDs. In log order, the data pages are now pages
8, 3, 5 and 6, and the page map records that order. Page 7 stays free until
the log needs another data page.

## Using PageStore

- **Message layout.** The log stores message bytes back to back across data
  pages. A message can span multiple pages. One radix array, the message
  index, maps each message's sequence number to its byte offset. Another,
  the page map, maps each logical data page number to a PageStore page ID.
  The log computes the message length by subtracting its offset from the
  next offset. For the newest message it uses the end of the log as the
  next offset.
- **Writes.** `mq` takes the writer lock and starts an operation at the next
  log sequence number (LSN). It applies the change, appends the logical
  record to the WAL and commits. Records include pushes, subscriptions,
  unsubscriptions and acknowledgments.
- **Group commit.** Writers release the writer lock before flushing the WAL.
  One waiting thread flushes through the newest committed LSN. Each call
  waits for its record to become durable before returning success.
- **Reads.** Readers use snapshots without taking the writer lock. A reader
  sees only messages with durable WAL records and can wait for the next one.
  If PageStore cuts off a snapshot to free memory, the reader opens a new one
  and resumes from its current position.
- **Recovery.** `mq` replays records with LSNs above the last checkpoint's
  LSN. It uses the same function to apply new records and replay old ones.
- **Trimming.** The log frees data pages and radix array nodes once they hold
  only dropped messages or entries. PageStore skips checkpoint writes for
  pages allocated and freed between checkpoints. Only the WAL records the
  message bytes those data pages held.

## Design notes

- A radix array computes each value's slot from its index and stores only
  the value. Entries can fill a leaf without causing a split or merge. With
  4 KiB pages, a leaf holds 507 offsets or 1,014 page IDs. An inner node
  holds 1,014 children. The root always covers index 0, so trimming leaves
  the height unchanged. Three levels cover about 521 million messages.
- PageStore preserves page IDs across writes. To append within existing
  pages, the log updates the meta page, the rightmost message index leaf and
  the tail data page. Adding a data page also updates the page map. An inner
  node changes only when the radix array adds or frees a child.
- The queue delivers retained messages at least once. Acknowledging a
  message also acknowledges every earlier message. When a reader reopens,
  it resumes after the last message it acknowledged.
- The log trims messages based on capacity. If a reader's position is below
  the oldest retained sequence number, it has missed the messages in between.
- With 4 KiB pages, the reader table holds up to 125 readers. Each name can
  use up to 23 bytes. `max_batch` limits the total payload of a push or batch
  to 1 MiB by default.

## Tests

```sh
./dev.py test --example --label example
```

The power-loss test runs producers and readers on a test file system. It
simulates a crash at a random point and reopens the store after dropping or
partially writing unsynced data. The test verifies that successful pushes and
acknowledgments survived. It checks that retained messages are intact and in
order for each producer. Every message a reader received must have a sequence
number below the recovered end of the log.

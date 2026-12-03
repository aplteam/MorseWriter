# MorseWriter

MorseWriter is a Tatin package that an application calls to report something: a crash, a published package, anything that somebody should hear about. It appends one record to a notifications file and returns. It does not know how, or whether, the record will be delivered.

Delivery is the job of [Morse](https://github.com/aplteam/Morse), a program of its own that reads the file and hands each record to a delivery function: one that sends an email, an SMS or anything else. Morse's [design document](https://github.com/aplteam/Morse/blob/main/docs/design.md) explains why the two are separate.

## Usage

```
      parms←MorseWriter.CreateParms '/path/to/notifications'
      parms.period←'month'                ⍝ 'year' (default), 'month', 'week' or 'day'
      parms.stem←'notifications'          ⍝ the default
      record←⎕NS ''
      record.type←'published'
      record.subject←'Package was published: aplteam-Foo-1.2.0'
      parms MorseWriter.Write record      ⍝ returns the name of the file, shy
```

`Write` creates the folder when needed. `parms MorseWriter.Filename ts` returns the name of the file that a record written at `ts` (a `⎕TS`-like vector in UTC) belongs to.

## The file format

The format is the contract between MorseWriter and Morse, or any other program that reads the files.

### One file per period

A new file is started each period: a year by default, or a month, a week or a day. The file name is the stem, a hyphen, the period and `.txt`:

| Period | File name |
|---|---|
| year (default) | `notifications-2026.txt` |
| month | `notifications-2026-11.txt` |
| week | `notifications-2026-W47.txt` |
| day | `notifications-2026-11-22.txt` |

Weeks are ISO 8601 weeks, so around New Year the ISO year can differ from the calendar year: 31 December 2026 falls into `2026-W53`, and so does 1 January 2027.

The file is chosen by the time of writing, in UTC. The first record of a new period starts a new file; nothing has to rotate anything. Old files stay until somebody deletes them.

### Records

Each record is one line of plain JSON (`⎕JSON` with `Compact←1`), not JSON5, so every record occupies exactly one line and any tool can read it. JSON escapes line breaks, so a multi-line body still fits on one line.

```json
{"type":"published","created":"2026-11-22T14:03:11","subject":"Package was published: aplteam-Foo-1.2.0","body":"…"}
{"type":"crash","created":"2026-11-22T14:05:40","attachments":["…/Errors/2026-11-22-140540.html"],"body":"…"}
```

* `type` is mandatory: a character vector that is not empty. The reader uses it to decide who gets what.
* `created` is added as an ISO 8601 timestamp in UTC unless the record has one already.
* Everything else is written as it is, so it must be something `⎕JSON` can express. The caller's namespace is not changed.

### How the file is written

* The file is append-only. MorseWriter never changes or removes what is already there, and readers never write to it, so neither side needs a lock.
* Each record is appended with `⎕NTIE`, `⎕NAPPEND` and `⎕NUNTIE`, as UTF-8 followed by an explicit LF. The bytes on disk are the same on every platform, because a reader keeps its position as a byte offset.
* Threads within the application are serialised with a `:Hold`. The file name is worked out inside it, so records arrive in time order even at the boundary between two periods.
* A line without a final LF is a record that is still being written.

## Licence

MIT; see [LICENSE](LICENSE).

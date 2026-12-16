Beta

Lakewatch is in [Beta](/aws/en/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page. See  [Manage workspace-level previews](/aws/en/admin/workspace-settings/manage-previews#workspace).

A parser is a YAML document that describes the output columns of a security log source. A parser is versioned and stored in a folder in your Lakewatch [environment](/aws/en/lakewatch/admin/access-control/access-control-model#environments-and-folders). Editing a parser appends a new immutable version, so a datasource that pins a version isn't affected by later edits. This page describes the parser syntax that Lakewatch accepts.

## Document structure

YAML

```
description: Product audit events # what this log source is

fields:

- name: event_name

type: STRING

required: true

validate:

in: ['sale', 'buy']

- name: source_ip

type: STRING

observables: [ip]

- name: actor

type: VARIANT

fields:

- name: id

type: STRING

observables: [actor_id]

time:

coalesce:

- path: published

time_formats: ['#rfc3339']
```

You can provide `description` in the YAML as shown here, or set it in the UI when you create the parser (recommended).

## Extract fields from text logs

Some sources write plain-text logs, one event per line, rather than a structured format such as JSON or CSV. To parse them, read the files with the **Text** file format and add a `pre_parse` block to the parser. The block holds regular expressions with named capture groups, and each group becomes a path that `fields` and the top-level `time` block can read.

### Read text files

A parser with `pre_parse` can be attached only to a datasource whose **File format** is **Text**. To set the file format, see [Cloud storage](/aws/en/lakewatch/ingest-data/ingestion-methods/cloud-storage). Lakewatch reads each line of a file as one record. Lines can end with `\n`, `\r\n`, or `\r`, and files are read as UTF-8. The **Text** format has no format options.

On a Text datasource, each `path` in `fields` and `time.coalesce` must be one of the following:

* A named group from the parser's patterns.
* `value`, which holds the whole line.
* A file metadata field: `_metadata.file_path`, `_metadata.file_name`, `_metadata.file_size`, `_metadata.file_block_start`, `_metadata.file_block_length`, or `_metadata.file_modification_time`.

A path can't read inside `value`. Because a group captures one string, a field that reads a group must have a scalar type, such as `STRING` or `INT`, rather than `VARIANT`, `STRUCT`, or `ARRAY`.

### Write patterns

Add a top-level `pre_parse.regexp_extract` block. `patterns` is required, and `null_if` is optional:

YAML

```
fields:

- name: user_name

type: STRING

path: userName

- name: source_ip

type: STRING

required: true

path: srcIp

observables: [ip]

time:

coalesce:

- path: ts

pre_parse:

regexp_extract:

patterns:

- '^(?<ts>\S+) user=(?<userName>\S*) src=(?<srcIp>\S+)$'

null_if: ['-']
```

For the line `2026-12-04T12:00:00Z user=serviceA src=192.0.2.5`, this pattern captures `ts` as `2026-12-04T12:00:00Z`, `userName` as `serviceA`, and `srcIp` as `192.0.2.5`. The `user_name` and `source_ip` fields read the `userName` and `srcIp` groups, and the top-level `time` block reads the event time from `ts`. A field's `name` can differ from the group it reads.

Group names follow these rules:

* A name starts with an ASCII letter and contains only ASCII letters and digits. Use camelCase, such as `srcIp` instead of `src_ip`.
* Each name in a pattern must be unique. You can reuse a name in other patterns, but spell it with the same case each time. Names that differ only in case are rejected.
* `value` is reserved for the whole line, so you can't name a group `value`.

In the parser editor's UI mode, select **Set up** next to **Patterns** to enter patterns and **Null values**. Select **Add pattern** for each additional pattern. The editor lists the groups in each pattern and flags group names that Lakewatch rejects on save, such as `user_name`. In YAML mode, write the `pre_parse` block directly.

### How patterns match a line

Lakewatch tries the patterns in the listed order and uses the first one that matches the line. A group is NULL when the matching pattern doesn't define it, when it captures an empty string, or when its value equals an entry in `null_if`. In the example, the line `2026-12-04T12:00:00Z user=- src=192.0.2.5` produces a NULL `user_name`. When a line matches no pattern, every group is NULL.

The parser then matches the line as described in [Classification](#classification). If a `required` field is NULL, or a group's value doesn't convert to its field's type, the line doesn't match this parser, and Lakewatch tries the next parser on the datasource. To keep lines that match none of your patterns out of the parser, mark at least one field that reads a group as `required`, as `source_ip` is in the example. A line that no parser matches counts under **Unmatched rows**.

To test patterns, run Preview on a Text sample. Parsed Preview shows only the lines that the parser matches, and it doesn't show which pattern matched each line.

### Pattern syntax and limits

Patterns use the [RE2 regular expression syntax](https://github.com/google/re2/wiki/Syntax). When you save a parser, Lakewatch rejects a pattern that uses syntax outside RE2 or a few other unsupported constructs, and the error message usually suggests a rewrite. For example, Lakewatch rejects the following:

* Word boundaries, `\b` and `\B`. Match the separator next to the word instead, such as `(?:^|[ ;])src:` for `\bsrc:`. Unlike `\b`, the separator becomes part of the match.
* A literal backslash right before `b`, `B`, `p{`, or `P{`, as in `C:\\Users\\Bob`. Write that backslash as `[\\]` or `\x5C` instead, such as `C:\\Users[\\]Bob`. Inside a character class, write it as `\x5C`.
* A `[` inside a `\Q...\E` quote. Write it as `\[` outside the quote instead.
* Lookarounds, such as `(?=...)` or `(?<!...)`. Match the neighboring text instead.
* Backreferences, such as `\1` or `\k<name>`.
* Character properties, such as `\p{L}`. List the characters in a class instead, such as `[A-Za-z]`.
* Python-style named groups, `(?P<name>...)`. Write `(?<name>...)` instead.
* The `(?U)` flag. Make quantifiers lazy instead, such as `a+?`.
* The verbose flag, `(?x)`.
* A character class nested inside another, such as `[[:alpha:]]`. Write a single class instead, such as `[A-Za-z]`.
* A pattern that can match an empty string. Make it match at least one character, such as `\d+` instead of `\d*`.
* A literal `${`. Write `\$\{` instead.

A `regexp_extract` block can have at most 16 `patterns` and 16 `null_if` values, and each pattern can have at most 128 named groups. A counted repetition, such as `{2,5}`, can repeat a part at most 1,000 times, with the counts nested inside it multiplied. For example, `(?:a{50}){30}` repeats `a` 1,500 times and is rejected. Use smaller counts, or `+` or `*`. A pattern can be at most 10,000 characters long with each counted repetition written out to its largest count.

Lakewatch extracts each named group with a separate pass over every line that the pattern matches, so each additional group adds processing cost. For parts of a line that no field reads, use a non-capturing group, `(?:...)`, instead of a named group.

## Event time

Every parser produces a `time` column: the event timestamp Lakewatch clusters on. You must define it with a top-level `time` block rather than a field in `fields`. A custom parser without one is rejected. Because Lakewatch produces the `time` column for every parser as a `TIMESTAMP`, you don't set its `name`, `type`, or `required`. Don't add a `time` field to `fields`: the name is reserved for the column that the top-level `time` block produces, and a parser that declares it as a field is rejected.

The top-level `time` block takes a `coalesce` list: a prioritized list of sources that Lakewatch evaluates in order, using the first value that parses as a timestamp. If no source produces a timestamp, Lakewatch falls back to the ingestion time. Each source is one of the following:

* **Path**: Read the value from a source location:

  YAML

  ```
  time:

  coalesce:

  - path: published

  time_formats: ['#rfc3339']
  ```
* **Path with a regular expression**: Extract the value from a source location with a regex:

  YAML

  ```
  time:

  coalesce:

  - path: raw_message

  regexp: '<pattern>'

  match_group_index: 1 # which capture group holds the value; defaults to 1

  time_formats: ['#unix']
  ```

`time_formats` uses the same format sets and patterns as a `TIMESTAMP` field. See [Timestamps](#timestamps). Unlike a field, a `time` source with `time_formats` uses only the listed formats, with no `#extended` fallback. A value that matches none of them doesn't parse, and Lakewatch moves on to the next source.

Because `time` isn't a field, it isn't used in [classification](#classification). To require the source event-time field to be present for an event to match, add it as a `required` field in `fields`.

## Field attributes

| Attribute | Applies to | Description |
| --- | --- | --- |
| `name` | All fields | Output column name. Also the default source key, unless `path` is set. |
| `type` | All fields | Output column type. See [Supported types](#supported-types). |
| `required` | All fields | If `true`, the field must be present for an event to match this parser. Defaults to `false`. |
| `path` | Top-level fields | Source location to read the value from, when it differs from `name`, such as `published` or `actor.id`. |
| `comment` | All fields | Description of the field, surfaced to help you write detection rules. |
| `time_formats` | `TIMESTAMP` types | List of formats to parse the timestamp with. See [Timestamps](#timestamps). |
| `validate` | `STRING` | A single validator. See [Validators](#validators). |
| `observables` | `STRING` | One or more observable types to extract. See [Observables](#observables). |
| `scan_for_observables` | `VARIANT` | Key-matching rules for extracting observables from nested content. See [Scan for observables](#scan-for-observables). |
| `fields` | `VARIANT`, `STRUCT` | Nested field definitions. A `STRUCT` requires at least one member. |
| `copy_event` | Top-level `VARIANT` | Set to `whole` to bind the entire event to the field. Can't be combined with `path`. |
| `element` | `ARRAY` | The element definition of the array. |

←✕

| Attribute | Applies to | Description |
| --- | --- | --- |
| `name` | All fields | Output column name. Also the default source key, unless `path` is set. |
| `type` | All fields | Output column type. See [Supported types](#supported-types). |
| `required` | All fields | If `true`, the field must be present for an event to match this parser. Defaults to `false`. |
| `path` | Top-level fields | Source location to read the value from, when it differs from `name`, such as `published` or `actor.id`. |
| `comment` | All fields | Description of the field, surfaced to help you write detection rules. |
| `time_formats` | `TIMESTAMP` types | List of formats to parse the timestamp with. See [Timestamps](#timestamps). |
| `validate` | `STRING` | A single validator. See [Validators](#validators). |
| `observables` | `STRING` | One or more observable types to extract. See [Observables](#observables). |
| `scan_for_observables` | `VARIANT` | Key-matching rules for extracting observables from nested content. See [Scan for observables](#scan-for-observables). |
| `fields` | `VARIANT`, `STRUCT` | Nested field definitions. A `STRUCT` requires at least one member. |
| `copy_event` | Top-level `VARIANT` | Set to `whole` to bind the entire event to the field. Can't be combined with `path`. |
| `element` | `ARRAY` | The element definition of the array. |

## Supported types

`STRING`, `BOOLEAN`, `TINYINT` (`BYTE`), `SMALLINT` (`SHORT`), `INT` (`INTEGER`), `BIGINT` (`LONG`), `FLOAT` (`REAL`), `DOUBLE`, `DECIMAL(p,s)`, `TIMESTAMP`, `TIMESTAMP_LTZ`, `TIMESTAMP_NTZ`, `DATE`, `BINARY`, `VARIANT`, `STRUCT`, and `ARRAY`.

Only the types listed above are supported. To model nested objects, use `VARIANT` with inner `fields`. A `VARIANT` tolerates additional, undeclared fields without breaking the parser.

### Choose between STRUCT and VARIANT

`STRUCT` and `VARIANT` both model nested data, but they make opposite trade-offs. A `STRUCT` declares the shape up front: you list its members and their types, and the parsed column holds exactly what you declare. A `VARIANT` keeps the raw, semi-structured value whole, and you read into it by path at query time, for example with `try_variant_get`. You can still declare `fields` under a `VARIANT`, but that only attaches validation and observables to those paths. It doesn't drop the rest of the value.

Use `STRUCT` when you know the shape and want a stable, typed contract:

* The shape lives in the parser spec, so it's versioned and reviewed. Queries, detections, and dashboards read each member as a known type and don't break when the source data shifts.
* Reads are cheaper. A `STRUCT` is a real typed column that you access with dot notation and that Spark can prune, whereas a `VARIANT` is decoded on every read.
* The cost is rigidity: anything you don't declare is dropped, and you must update the parser when the shape changes.

Use `VARIANT` when the shape is unknown, evolving, or too large to model field by field:

* It keeps up with schema changes on its own. Sources such as AWS CloudTrail and Okta add fields with no parser change.
* It handles mixed or conflicting shapes, such as a path that's an object in one event and a string in another, which a single `STRUCT` type can't represent.
* It preserves the original payload for later reprocessing, so you can land data first and model it later.
* It scales to payloads with hundreds of fields without declaring each one.
* The cost is that you get no typing or validation at ingest, and you pay t
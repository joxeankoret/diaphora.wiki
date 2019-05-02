Diaphora can be used from within an interactive IDA or it can be used in batch mode with either IDA or Radare2. In order to export a binary file to a SQLite database in batch mode, one needs to set some specific environment variables and then run the script corresponding to the specific backend used. See below for how to do so for each specific tool.

# Exporting with IDA

First, set the following environment variables:

```
$ export DIAPHORA_EXPORT_FILE=/path/to/store/the/export/database.db
$ export DIAPHORA_AUTO=1
```

Then, run IDA in batch mode passing the path to diaphora. For IDA 7.0:

```$ ida -A -B -S/path/to/diaphora.py your_binary```

or

```$ ida64 -A -B -S/path/to/diaphora.py your_binary```

...and for <= IDA 6.95:

```$ idaq -A -B -S/path/to/diaphora.py your_binary```

or

```$ idaq64 -A -B -S/path/to/diaphora.py your_binary```

Please remember that only IDA >= 6.8 is supported.

# Exporting with Radare2

Exporting with Radare2 is a process similar to IDA. First, set the environment variables:

```
$ export DIAPHORA_EXPORT_FILE=/path/to/store/the/export/database.db
$ export DIAPHORA_AUTO=1
```

...and then, just run Radare2 with the specific Diaphora's R2 backend:

```$ /path/to/diaphora/diaphora_r2.py your_binary```

# Diffing in batch mode

The process is similar as to exporting: set environment variables, then run a tool. The process is the same for both IDA and Radare2:

```
$ export DIAPHORA_AUTO=1
$ export DIAPHORA_AUTO_DIFF=1
$ export DIAPHORA_DIFF_OUT=/path/to/store/the/diffing/results/database.db
$ export DIAPHORA_DB1=/first/database/to/diff.db
$ export DIAPHORA_DB2=/second/database/to/diff.db
$ python /path/to/diaphora/diaphora.py
```

Or, if you prefer, you can just do the following:

```
$ python /path/to/diaphora/diaphora.py first.db second.db -o output.db
```

## Other environment variables for batch diffing

* DIAPHORA_MAX_PROCESSED_ROWS: Maximum number of rows to process from a heuristic query.
* DIAPHORA_TIMEOUT_LIMIT: Timeout (in seconds) to stop processing a heuristic.

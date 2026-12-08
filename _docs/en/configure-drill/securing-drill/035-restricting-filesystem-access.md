---
title: "Restricting Filesystem Access"
slug: "Restricting Filesystem Access"
parent: "Securing Drill"
---

A file storage plugin such as `dfs` gives query users read access to every path the
Drillbit process itself can read. On a default installation this includes files
outside any directory you intended to expose:

```sql
SELECT * FROM dfs.`/etc/hosts`;
```

This page explains why that query succeeds, what the `allowAccessOutsideWorkspace`
option does and does not do, and how to confine filesystem access.

## Why the Default Configuration Is Permissive

The `dfs` plugin ships with a `root` workspace whose location is `/`:

```json
"workspaces": {
  "root": {
    "location": "/",
    "writable": false,
    "allowAccessOutsideWorkspace": false
  }
}
```

`allowAccessOutsideWorkspace: false` rejects a path that resolves outside the
workspace location. It is a prefix comparison between the workspace location and
the resolved path, not an access-control decision. When the location is `/`, no
path is outside the workspace, so the option has nothing to reject.

Removing the `root` workspace does not change this. Drill adds a workspace named
`default`, located at `/`, whenever the plugin configuration does not already
contain a workspace with that name. An unqualified path such as
``dfs.`/etc/hosts` `` resolves through that workspace.

## Set the Default Workspace to a Safe Path

Define a workspace named `default` and point it at a directory that holds only
data you intend to expose. Because a workspace named `default` is present, Drill
does not add one at `/`.

```json
"workspaces": {
  "default": {
    "location": "/var/lib/drill/data",
    "writable": false,
    "allowAccessOutsideWorkspace": false
  },
  "tmp": {
    "location": "/var/lib/drill/tmp",
    "writable": true,
    "allowAccessOutsideWorkspace": false
  }
}
```

With this configuration, ``dfs.`/etc/hosts` `` resolves to
`/var/lib/drill/data/etc/hosts`, which does not exist, and the query fails with
`VALIDATION ERROR: Unable to find table [/etc/hosts]`.

Note that a blocked path reports a missing table rather than a permission error.
An attempt to read outside the workspace is not distinguishable in the logs from
a mistyped path.

Two further points:

* **Remove or narrow every other workspace located at `/`.** Setting `default`
  only governs paths that do not name a workspace. If a workspace at `/` remains
  in the configuration, a qualified path such as ``dfs.root.`/etc/hosts` ``
  still reaches the file.
* **Do not use a home directory as the workspace location.** A home directory
  typically contains `.ssh`, `.aws`, and other credential files, all of which
  become readable as relative paths under the workspace. Use a directory created
  for Drill data.

The `~` character is not expanded. A workspace location is used as a Hadoop
path, so `"location": "~"` refers to a directory named `~` relative to the
Drillbit working directory rather than to any user's home directory. Always
write an absolute path.

## Run the Drillbit as an Unprivileged User

Workspace configuration is stored in the persistent store and can be changed by
anyone with access to the Web UI or the REST API. It confines queries; it does
not confine the process.

Run the Drillbit under a dedicated service account that owns its data
directories and has no read access to anything else, and keep that account's
home directory empty. Filesystem permissions then apply to every read Drill
attempts, whatever a query or a plugin configuration asks for. This is the only
control in this page that holds when the plugin configuration is wrong.

See [Configuring User Impersonation]({{site.baseurl}}/docs/configuring-user-impersonation/)
to have Drill read files as the querying user rather than as the service
account, so that per-user filesystem permissions apply.

## Format Plugins Are Not an Access Boundary

Removing format configurations from a storage plugin reduces what Drill resolves
implicitly. Without a `text` format registered for an extension, a query that
names a path and no format has no reader to match it with.

It is not a confinement boundary. A table function supplies its own format
configuration rather than naming one from the plugin, and Drill creates a format
plugin for a configuration that is not already registered. A query of this form
therefore selects a reader regardless of the plugin's `formats` map:

```sql
SELECT * FROM table(dfs.`/etc/hosts`(type => 'text'));
```

Trim the `formats` map to the formats you actually use, but treat workspace
location and filesystem permissions as the controls that confine access.

## Hidden Files

Drill skips files and directories whose names begin with `.` or `_` when it
lists the contents of a directory. A path that names such a file directly is not
filtered, so a dotfile under a workspace remains readable:

```sql
SELECT * FROM table(dfs.`.aws/credentials`(type => 'text'));
```

Choose a workspace location that contains no files you would not expose.

---
title: Syncfiles
tags:
  - deployment
---

The file `/var/lib/confluent/public/os/<profilename>/syncfiles` lists files that confluent copies or merges from the
deployment server to the nodes of that profile.

The server and the nodes need `rsync`. Run `osdeploy initialize -a` once to set up the automation SSH key.

## Syntax

Each line has a source path on the server and an optional destination path on the node:

```text
# Copy to the same path
/etc/hosts

# Copy to a different path
/etc/confluent/sync/motd -> /etc/motd

# Copy only to nodes in a noderange
/etc/confluent/sync/slurm-gpu.conf -> gpu:/etc/slurm/slurm.conf

# Copy several files, the destination needs a trailing slash
/etc/confluent/sync/conf.d/*.conf -> /etc/myapp/conf.d/

# Copy a directory recursively
/etc/confluent/sync/munge -> /etc/munge

# Include another list, relative to this file unless absolute
</etc/confluent/sync/common.syncfiles>
```

Always use `->` for directories. Without it, the contents go to the parent directory.

## Sections

A section header applies to all lines up to the next header:

- `REPLACE:` overwrites the destination file. This is the default.
- `APPENDONCE:` appends the source file unless the destination already contains its exact content.
- `MERGE:` supports only `/etc/passwd`, `/etc/group` and `/etc/hosts`.
    - For `/etc/passwd` and `/etc/group`, the node keeps its system accounts. All other accounts are replaced with those
      of the source file and get a locked password.
    - For `/etc/hosts`, entries with a matching IP or hostname are replaced and new entries are appended.

```text
APPENDONCE:
/etc/confluent/sync/limits.conf -> /etc/security/limits.conf

MERGE:
/etc/passwd
/etc/group
/etc/hosts
```

## Permissions and ownership

The `confluent` user must be able to read every source file. Use `sudo -u confluent bash` to test access. Do not put
sensitive files under `/var/lib/confluent/public/`, which is served without authentication.

Files keep their permissions, ownership, timestamps and ACLs, but the directories containing them do not. The
`confluent` user and group become `root` on the node.

Options in parentheses override the owner, group or mode:

```text
/etc/confluent/sync/munge.key -> compute:/etc/munge/munge.key (owner=munge,group=munge,permissions=400)
```

They apply only to the destination path itself, not to files inside a destination directory.

## When syncfiles runs

- Nodes with an installed OS run it once, in the `post` phase of the deployment.
- Diskless nodes run it in the `onboot` phase of every boot.

Use [`nodeapply`](../manuals/nodeapply.md) to run it again on deployed nodes:

```bash
nodeapply -F <noderange>
```

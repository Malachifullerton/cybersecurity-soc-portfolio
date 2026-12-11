# Linux File Permissions – Managing Access Controls

## Overview

This project involved reviewing and modifying Linux file and directory permissions within an organisation's `projects` directory.

The objective was to bring existing permissions in line with the organisation's security requirements by identifying inappropriate access and applying changes using Linux command-line tools.

This was a guided practical exercise completed as part of the Google Cybersecurity Professional Certificate.

## Objectives

- Inspect file and directory permissions.
- Understand Linux permission strings.
- Identify excessive permissions.
- Modify permissions using `chmod`.
- Verify permission changes using `ls -la`.
- Apply access restrictions to files and directories.

## Tools and Commands

| Command | Purpose |
|---|---|
| `ls -la` | Lists files, hidden files, directories and permission details. |
| `chmod` | Changes file and directory permissions. |
| `u` | Refers to the file owner (user). |
| `g` | Refers to the group. |
| `o` | Refers to others. |
| `r` | Read permission. |
| `w` | Write permission. |
| `x` | Execute permission. |

## Tasks Completed

### 1. Inspecting File and Directory Permissions

Used `ls -la` to inspect the contents of the `projects` directory, including hidden files.

The output identified a directory named `drafts` and a hidden file named `.project_x.txt`.

The permission string was used to understand the access assigned to the owner, group and other users.

### 2. Understanding Linux Permission Strings

Reviewed the structure of the ten-character Linux permission string.

Example:

```bash
-rw-r-----
```

| Characters | Meaning |
|---|---|
| 1 | File type (`-` for regular file, `d` for directory) |
| 2–4 | Owner permissions |
| 5–7 | Group permissions |
| 8–10 | Other permissions |

In this example:
- Owner: read and write.
- Group: read only.
- Others: no permissions.

### 3. Removing Write Access from Others

The organisation's policy did not allow other users to have write access to files.

Identified that `project_k.txt` had write permission assigned to others and removed that permission using `chmod`.

The permission change was checked using `ls -la`.

### 4. Updating Permissions on a Hidden File

Worked with a hidden file beginning with a period in its filename.

The required access was to remove write permissions from the owner and group, while ensuring the group retained read access.

The following symbolic permission operations were used:

```bash
u-w
g-w
g+r
```

These operations demonstrate how individual permission settings can be modified without replacing the entire permission string.

### 5. Restricting Directory Access

Updated permissions on the `drafts` directory to restrict group access.

Used:

```bash
chmod g-x drafts
```

The change removed execute permission from the group. The exercise identified that `researcher2` already had execute permission.

## Security Relevance

Linux file permissions are an important part of access control and system hardening.

Incorrect permissions can expose sensitive files, allow unauthorised modification, or give users more access than their responsibilities require.

This exercise demonstrates practical familiarity with:

- File-system access controls.
- User, group and other permission categories.
- Least-privilege principles.
- Reviewing permissions for potentially excessive access.
- Applying and verifying permission changes.

These skills are relevant to SOC work when reviewing Linux systems, investigating suspicious file access, and understanding how users can interact with files and directories.

## Skills Demonstrated

- Linux command-line navigation and administration.
- Reading Linux permission strings.
- Using `ls -la` to inspect permissions.
- Applying symbolic permission changes with `chmod`.
- Understanding file and directory access controls.
- Applying least-privilege concepts.

## Coursework Context

This project was completed as part of the Google Cybersecurity Professional Certificate. It documents a guided practical exercise and demonstrates foundational Linux permission-management skills. It is not presented as an independently deployed production security solution.

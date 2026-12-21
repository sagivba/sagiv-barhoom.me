---
layout: post
title: "Bash Brackets in Practice"
author: "Sagiv Barhoom"
date: 2026-12-21
categories: LINUX
---

When writing Bash scripts or preparing commands for an interactive terminal, choosing the right bracket syntax determines whether commands share the current shell, run in an isolated shell environment, or produce a value for later use. Although parentheses and braces look similar, understanding their behavior is particularly useful for Git maintenance, system reporting, and operational scripts.

## Quick reference

| Syntax | Purpose |
|---|---|
| `( commands )` | Isolate shell state |
| `{ commands; }` | Group commands |
| `$(command)` | Capture standard output |
| `(( expression ))` | Evaluate arithmetic and return status |
| `$(( expression ))` | Expand to an arithmetic value |

## Parentheses: a subshell

```bash
(
    set -e
    cd "$HOME/projects/my_repository"
    git status --short --branch
    git diff --check
)
```

The working directory and shell options of the parent remain unchanged. An `exit` inside this block exits the subshell, not the interactive parent. A subshell is not a sandbox or a transaction: files and Git commits created inside it persist.

## Curly braces: command grouping

```bash
{
    hostname
    date
    df -h
    free -m
} > system_health.log 2>&1
```

The group shares one redirection. The report is created or overwritten. In an ordinary standalone group, commands execute in the current shell. A group used as a pipeline component normally runs in a subshell instead (Bash's `lastpipe` option can affect the last component).

![Comparison of parent shell state after a subshell and a brace group](/img/posts/bash-brackets/shell-scope.png)

A simple comparison, intended for an interactive Bash terminal:

```bash
x=10
( x=20; cd /tmp; )
echo "$x"   # Expected: 10
{ x=20; }
echo "$x"   # Expected: 20
```

Braces also help group error-handling commands inside a script:

```bash
cd /oracle/scripts || {
    echo "Directory not found" >&2
    exit 1
}
```

Here `exit` terminates the current shell, so do not paste this error handler into an interactive terminal unless that is intended. A one-line brace group requires a separator before `}` and whitespace around the reserved words.

## Command substitution: capture output

```bash
timestamp=$(date +%Y%m%d-%H%M%S)
server=$(hostname -s)
archive="backup_${server}_${timestamp}.tar.gz"
printf '%s\n' "$archive"
```

`$(...)` captures standard output, removing trailing newline characters. Standard error is not captured unless redirected. Quote expansions when passing values as arguments. The command runs in a subshell environment; its variable assignments do not propagate back.

## Arithmetic evaluation and expansion

```bash
usage=87
threshold=85
if (( usage >= threshold )); then
    echo "WARNING: disk usage ${usage}%"
fi

size_mib=512
size_bytes=$(( size_mib * 1024 * 1024 ))
printf '%s\n' "$size_bytes"
```

`((...))` evaluates integer arithmetic and returns status 0 for a nonzero result, or 1 for zero. `$((...))` expands to the calculated value. This distinction matters with `set -e`: `(( counter++ ))` returns status 1 when the previous value is zero.

[Open the interactive shell-scope demo](/demos/bash-brackets.html). It is a deterministic teaching model, not a shell emulator.

For error handling and shell options, see the companion post, **Bash Strict Mode and Error Handling**.

## References

- [GNU Bash manual: Command Grouping](https://www.gnu.org/software/bash/manual/html_node/Command-Grouping.html)
- [GNU Bash manual: Command Substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html)
- [GNU Bash manual: Shell Arithmetic](https://www.gnu.org/software/bash/manual/html_node/Shell-Arithmetic.html)

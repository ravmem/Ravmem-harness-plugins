# Security policy

## Reporting a vulnerability

Please do not report security problems in public issues, pull requests or discussions.

Email **support@ravmem.com** instead, and include:

- what the problem is and what it could allow
- which plugin is affected (Claude Code, Cursor, Codex CLI, Antigravity or Claude Desktop) and its version or commit
- steps to reproduce it

Please remove real tokens, license keys and private code from anything you send.

## Scope

This repository contains the client-side plugins, installers and hook scripts. The RavMem server is not in this
repository, but you can report server vulnerabilities to the same address.

## If a token leaks

Do not commit your RavMem token or license key. If one is exposed, replace it on your server; deleting the commit is
not enough.

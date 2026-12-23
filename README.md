```text
 ____  _____ _   _  ___ _____ ____  _____ ____    _    __  __ _____
|  _ \| ____| \ | |/ _ \_   _|  _ \| ____|  _ \  / \  |  \/  | ____|
| | | |  _| |  \| | | | || | | |_) |  _| | | | |/ _ \ | |\/| |  _|
| |_| | |___| |\  | |_| || | |  _ <| |___| |_| / ___ \| |  | | |___
|____/|_____|_| \_|\___/ |_| |_| \_\_____|____/_/   \_\_|  |_|_____|
```

```console
$ whoami
denotredame  ·  postgres dba  ·  kigali, rwanda  ·  a.k.a. night_knight

$ cat about.txt
I keep production PostgreSQL alive in banking: failover clusters, backups
and restores, replication, and the 3 a.m. questions nobody else wants.
Off the clock I build tools that guard databases. I see myself as an
artist who happens to write code.
```

```sql
postgres=# SELECT area, tools FROM stack;
    area    |                         tools
------------+----------------------------------------------------------
 databases  | PostgreSQL, EDB EFM, Barman, PgBouncer, HAProxy, MongoDB
 also run   | MSSQL, Oracle
 platforms  | Red Hat Enterprise Linux, OpenShift
 code       | Rust (Tokio, Ratatui), Python, Bash
 cloud      | AWS Lambda, DynamoDB, SAM
(5 rows)
```

```console
$ pgwdog status
┌─ PgWatchdog v0.1 ── guard post ──────────────────────────── ● CALM ─┐
│ A guard dog for PostgreSQL. It checks every door, learns who        │
│ belongs, and wakes the right phone when a stranger walks in.        │
│                                                                     │
│ [ OK ] house check · 20 rules · Rust                                │
│ [ OK ] kennel · Lambda + DynamoDB                                   │
│ [ .. ] daemon · learns its pack                                     │
│ [ .. ] teeth · bites only when armed                                │
└─────────────────────────────────────────────────────────────────────┘
```
**→ [github.com/DENOTREDAME/PgWatchDog](https://github.com/DENOTREDAME/PgWatchDog)**

```console
$ systemctl list-units --type=learning
UNIT                     ACTIVE    DESCRIPTION
rhcsa.service            running   Red Hat Certified System Administrator
cryptography.service     running   cryptography, from first principles
iac.service              running   cloud infrastructure as code

$ ls ~/beyond-the-terminal
scouting/   world-jamboree-japan/   english/   français/   art/

denotredame@kigali:~$ █
```

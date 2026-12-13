<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Database Backup and Recovery --- Step-by-Step Deep Dive

A practical guide to backing up a production database so that you can
actually get the data back: after a dead disk, a lost region, a
ransomware attack, or the most common disaster of all, someone running
`DELETE FROM orders` without a `WHERE`.

All SQL and shell here is Postgres 16 on a laptop. The point-in-time
recovery, the restore point, the `pg_stat_archiver` alert, the
`pg_dump` / `pg_restore` drill and the `openssl` encryption round trip
were all run before writing this. The S3, pgBackRest and WAL-G parts
were not run (no cloud account in the test), so treat those as config
to check against your own setup. MySQL, SQL Server, MongoDB and managed
cloud databases are noted where they differ. The full PITR setup is in
Section 10.

The key principle:

> **A backup is only real once you have restored it. Decide how much
> data and time you can lose, keep every change (not just a nightly
> copy), keep copies an attacker cannot delete, and prove the restore
> on a schedule.**

``` mermaid
flowchart LR
    DB[("Primary DB")] -->|"weekly"| BASE["Base backup"]
    DB -->|"every WAL file"| WAL["WAL archive"]
    BASE --> ENC["Encrypt"]
    WAL --> ENC
    ENC --> S3[("Object storage<br/>other region<br/>Object Lock")]
    S3 --> DRILL["Weekly restore drill<br/>row counts + timing"]
    S3 --> PITR["Point in time recovery<br/>to any second"]
    DB -.-> MON["Alert on<br/>pg_stat_archiver"]
```

The 8 steps covered here:

``` text
1. Set RPO and RTO
2. Follow 3-2-1
3. Archive the WAL
4. Restore to a minute (PITR)
5. Encrypt every backup
6. Lock them away
7. Test the restore
8. Alert on failures
```

------------------------------------------------------------------------

# 1. Step 1 --- Set RPO and RTO

Every backup decision (tool, frequency, storage, cost) follows from two
numbers. Pick them first, or the tool picks them for you.

| Term | Question it answers | Example |
|------|---------------------|---------|
| **RPO** (Recovery Point Objective) | How much data can we lose? | 5 minutes of orders |
| **RTO** (Recovery Time Objective) | How long can we be down? | 30 minutes |

## 1.1 The Wrong Way

``` bash
# cron: 0 2 * * * /opt/backup.sh
# RPO? RTO? nobody knows
```

What this really promises, without anyone saying it out loud:

- **RPO of up to 24 hours.** A crash at 1:59 AM loses a whole day.
- **RTO of "however long it takes".** Nobody has timed a restore, so
  nobody knows if it is 10 minutes or 10 hours.

The database dies at 6 PM. The newest backup is from 2 AM. Sixteen
hours of orders are gone, and the first time anyone discusses whether
that is acceptable is during the incident.

## 1.2 The Right Way

Write the targets down, per database, and get the business to agree:

``` yaml
orders_db:
  rpo: 5m          # max data we can lose
  rto: 30m         # max downtime
  method: base backup + WAL archive
  retention: 30d   # how far back we can go
analytics_db:
  rpo: 24h         # can be rebuilt from orders
  rto: 4h
  method: nightly pg_dump
```

``` mermaid
flowchart LR
    LB["Last good backup<br/>or archived WAL"] -->|"RPO<br/>data lost"| X["Disaster<br/>14:03"]
    X -->|"RTO<br/>downtime"| UP["Service back<br/>14:33"]
```

## 1.3 How the Numbers Pick the Method

| RPO | RTO | Method that fits |
|-----|-----|------------------|
| 24 h | hours | Nightly `pg_dump` to object storage |
| ~1 min | 30-60 min | Base backup + continuous WAL archive (PITR) |
| ~0 | minutes | PITR **plus** a streaming replica you can promote |
| 0 | seconds | Synchronous replica + automatic failover, still with PITR |

Two things people get wrong here:

- **A replica is not a backup.** A `DELETE` without `WHERE` replicates
  to every replica in milliseconds. Replicas fix hardware failure
  (RTO). Only backups fix human and software mistakes (RPO back in
  time).
- **RTO includes everything**, not just `pg_restore`: noticing the
  problem, deciding to restore, finding the right backup, downloading
  it, replaying WAL, checking the data, pointing the app at it. The
  restore command is usually the shortest part.

## 1.4 Tier Your Data

Not every database needs a 1-minute RPO. Spending the same on all of
them wastes money where it does not matter and under-protects where it
does.

| Tier | Example | Typical RPO / RTO |
|------|---------|-------------------|
| 1 | orders, payments, users | 1 min / 30 min |
| 2 | product catalog, CMS | 1 h / 2 h |
| 3 | analytics, search index, cache | rebuild from tier 1 |

------------------------------------------------------------------------

# 2. Step 2 --- Follow 3-2-1

**3** copies of the data, on **2** different kinds of storage, with
**1** copy offsite (another region, another account). The rule is old
because it keeps being right.

## 2.1 The Wrong Way

``` bash
pg_dump shop > /var/lib/bk/shop.sql
# one disk, one server, one region
```

The disk dies and takes the database and the backup with it. Or the
server is deleted by a bad Terraform apply. Or the whole region has an
outage. Every one of these kills both copies at once because they share
a failure.

## 2.2 The Right Way

``` bash
pg_dump -Fc shop -f /var/lib/bk/shop.dump          # copy 2, local, fast restore
aws s3 cp /var/lib/bk/shop.dump \
  s3://bk-shop-mumbai/daily/shop-$(date +%F).dump    # copy 3, object storage
# bucket has cross-region replication to Hyderabad (copy 4, other region)
```

``` mermaid
flowchart TB
    subgraph R1["Region A"]
        DB[("Live DB<br/>copy 1")]
        L["Local disk backup<br/>copy 2"]
        S3A[("Object storage<br/>copy 3")]
    end
    subgraph R2["Region B, separate account"]
        S3B[("Replicated bucket<br/>copy 4, locked")]
    end
    DB --> L
    DB --> S3A
    S3A -->|"cross-region<br/>replication"| S3B
```

## 2.3 What Each Failure Takes Out

| Failure | Same-disk backup | Same-region bucket | Other region + other account |
|---------|:---:|:---:|:---:|
| Disk dies | lost | safe | safe |
| Server deleted | lost | safe | safe |
| Region outage | lost | unavailable | safe |
| App cloud keys stolen | lost | **deletable** | safe |
| Bad `DELETE` | needs PITR | needs PITR | needs PITR |

The last row matters: 3-2-1 protects against losing the backup, not
against backing up the mistake. That is what Steps 3 and 4 are for.

## 2.4 Logical vs Physical Backups

| | Logical (`pg_dump`) | Physical (base backup + WAL) |
|---|---|---|
| What it copies | SQL objects and rows | The data files themselves |
| Point in time recovery | No, only the moment of the dump | Yes, to any second |
| Restore one table | Easy (`pg_restore -t`) | Restore whole cluster, then copy out |
| Cross-version restore | Yes (dump old, restore newer) | Same major version only |
| Speed on large DBs | Slow to restore (rebuilds indexes) | Fast (copy files, replay WAL) |
| Good for | Small DBs, migrations, extra safety copy | Production RPO in minutes |

Most teams want both: physical for PITR, plus a periodic logical dump
because it is portable and easy to restore one table from.

------------------------------------------------------------------------

# 3. Step 3 --- Archive the WAL

Postgres writes every change to the Write-Ahead Log (WAL) before it
touches the data files. If you keep a base backup and **every WAL file
since**, you can rebuild the database at any moment in between.

## 3.1 The Wrong Way

``` text
# nightly pg_dump at 2 AM
# crash at 6 PM -> 16 hours lost
```

Every change between 2 AM and 6 PM was written to the WAL. Postgres
recycles those WAL files once it no longer needs them for crash
recovery. Nobody kept them, so they are gone.

## 3.2 The Right Way

``` ini
# postgresql.conf
wal_level = replica          # default since PG 10, enough for PITR
archive_mode = on            # needs a restart
archive_timeout = 60         # force a WAL switch at least every 60s
archive_command = 'test ! -f /wal/%f && cp %p /wal/%f'
```

Then take a base backup (weekly is common):

``` bash
pg_basebackup -D /backups/base-$(date +%F) -Fp -X none -c fast
# -X none: rely on the archive for WAL
# use -X stream if this backup must work on its own without the archive
```

``` mermaid
sequenceDiagram
    participant App
    participant PG as Postgres
    participant WAL as pg_wal folder
    participant AR as WAL archive
    App->>PG: INSERT / UPDATE / DELETE
    PG->>WAL: write change to current segment
    Note over WAL: segment full (16 MB)<br/>or archive_timeout hit
    PG->>AR: archive_command copies segment
    AR-->>PG: exit 0
    PG->>WAL: segment can now be recycled
```

When I ran this on Postgres 16, `pg_basebackup -X none` printed
`all required WAL segments have been archived`, and
`pg_stat_archiver` showed 4 archived segments and 0 failures a few
seconds later.

## 3.3 Rules for archive_command

| Rule | Why |
|------|-----|
| Return non-zero on any failure | Postgres retries and keeps the WAL. Exit 0 on failure means a silent gap. |
| Never overwrite an existing file | `test ! -f` stops two servers (or a restored copy) from clobbering each other's history. |
| Make the copy durable | Plain `cp` does not fsync. Real tools (pgBackRest, WAL-G, Barman) do. |
| Keep it fast | Archiving is one file at a time by default. A slow command makes WAL pile up in `pg_wal`. |

What happens when it keeps failing: Postgres will **not** delete WAL
that has not been archived. `pg_wal` grows until the disk is full, and
then the database stops. So a broken archive is both an RPO problem
and an outage waiting to happen (see Step 8).

## 3.4 archive_timeout Trade-off

WAL is archived one 16 MB segment at a time. On a quiet database a
segment might take an hour to fill, so your real RPO would be an hour.
`archive_timeout = 60` forces a switch so RPO is at most about a
minute. The cost: each forced switch archives a full-size segment
file, mostly empty. Tools like pgBackRest and WAL-G compress them so
this is cheap in practice.

If you need an RPO near zero, stream WAL instead with
`pg_receivewal` or a replica, rather than setting `archive_timeout` to
a few seconds.

## 3.5 Tools

| Tool | What it does well |
|------|-------------------|
| **pgBackRest** | Full, differential and incremental backups, parallel, compression, encryption, retention, async archiving |
| **WAL-G** | Simple WAL and base backups straight to S3, GCS or Azure |
| **Barman** | A central backup server for many Postgres instances |
| **Managed DBs** | RDS, Cloud SQL, Azure do base + WAL for you and expose PITR in the console |

Example pgBackRest archive setting (not run in my test):

``` ini
archive_command = 'pgbackrest --stanza=main archive-push %p'
```

WAL-G equivalent (not run in my test):

``` ini
archive_command = 'wal-g wal-push %p'
restore_command = 'wal-g wal-fetch %f %p'
```

## 3.6 Other Databases

| Database | The "WAL" | PITR tool |
|----------|-----------|-----------|
| MySQL | binary log (`log_bin`, `binlog_format=ROW`) | XtraBackup or `mysqldump --single-transaction`, then `mysqlbinlog --stop-datetime` |
| SQL Server | transaction log (full recovery model) | Full + log backups, `RESTORE LOG ... WITH STOPAT` |
| MongoDB | oplog | Atlas continuous backup, or `mongodump --oplog` + `mongorestore --oplogReplay` |
| SQLite | none built in | Litestream streams the WAL to S3 |

------------------------------------------------------------------------

# 4. Step 4 --- Restore to a Minute (PITR)

Point-in-time recovery restores a base backup and then replays WAL up
to a moment you choose, usually just before the mistake.

## 4.1 The Wrong Way

``` bash
pg_restore -d shop shop.dump
# back to 2 AM, every good write since then is gone
```

Someone ran `DELETE FROM orders` at 2:03 PM. Restoring last night's dump
undoes the delete, and also undoes every real order from 2 AM to 2 PM.

## 4.2 The Right Way

On a **new** server (never on top of the live one):

``` bash
# 1. copy the base backup into a fresh data directory
cp -R /backups/base-2026-12-07 /restore/data && chmod 700 /restore/data
```

``` ini
# 2. /restore/data/postgresql.conf
restore_command = 'cp /wal/%f %p'
recovery_target_time = '2026-12-11 14:02:00+05:30'
recovery_target_action = 'promote'
```

``` bash
# 3. tell Postgres to start in recovery, then start it
touch /restore/data/recovery.signal
pg_ctl -D /restore/data start
```

What I saw when I ran this: 1000 rows in the base backup, 500 more
inserted after it, then `DELETE FROM orders`. The live table had 0
rows. The restored server logged:

``` text
recovery stopping before commit of transaction 734
archive recovery complete
```

and `SELECT count(*) FROM orders` returned **1500**. The delete was
transaction 734; recovery stopped right before its commit.

``` mermaid
sequenceDiagram
    participant Ops
    participant New as New server
    participant AR as WAL archive
    Ops->>New: copy base backup, add recovery.signal
    Ops->>New: start with recovery_target_time
    loop each WAL segment
        New->>AR: restore_command fetches next file
        AR-->>New: segment
        New->>New: replay changes
    end
    Note over New: next commit is after the target time
    New->>New: stop, promote, new timeline
    Ops->>New: check row counts, then switch the app
```

## 4.3 The Settings That Bite

| Setting | Default | What to know |
|---------|---------|--------------|
| `recovery.signal` file | must create it | Without it Postgres does normal crash recovery and ignores your target. PG 12+ only; older versions used `recovery.conf`. |
| `recovery_target_action` | `pause` | With the default, the server stops at the target and waits read-only until you call `pg_wal_replay_resume()`. Use `pause` when you want to inspect before committing to the result, `promote` when you are sure. |
| `recovery_target_inclusive` | `on` | `on` stops just after the target, `off` just before. For a time target this only matters for commits at exactly that timestamp. |
| Time zone | server time zone | Always write the offset, e.g. `+05:30`. A target read in the wrong zone can be hours off. |
| `archive_mode` on the restored server | copied from base | Turn it off or point it elsewhere, or the restored copy writes into the live archive. |

## 4.4 Recovery Targets

| Target | Use when | Example |
|--------|----------|---------|
| `recovery_target_time` | You know roughly when it happened | `'2026-12-11 14:02:00+05:30'` |
| `recovery_target_xid` | You found the exact bad transaction id | `'734'` |
| `recovery_target_lsn` | You found the WAL position (e.g. with `pg_waldump`) | `'0/3012208'` |
| `recovery_target_name` | You created a restore point before a risky job | `'before_cleanup'` |
| `recovery_target = 'immediate'` | Just make the base backup consistent and stop | |

Restore points are cheap insurance before a risky migration or a data
cleanup script:

``` sql
SELECT pg_create_restore_point('before_cleanup');
```

I tested this too: restoring with `recovery_target_name =
'before_cleanup'` logged `recovery stopping at restore point
"before_cleanup"` and brought back all 1500 rows.

## 4.5 Finding the Exact Moment

- **App logs or audit table**: the request that triggered it usually
  has a timestamp.
- **`pg_stat_statements`** shows the statement text, but not when it ran.
- **`pg_waldump`** on the archived WAL lists each record with its
  transaction id and LSN; look for the burst of `DELETE` records.
- When unsure, use `recovery_target_action = 'pause'`, check the data,
  and if you went too far or not far enough, restart from the base
  backup with a new target. You cannot go backwards from a paused
  recovery, only forwards.

## 4.6 Restore One Table, Not the Whole Database

PITR restores the whole cluster. If only one table was damaged:

``` bash
# on the restored server (port 5433), dump just that table's rows
pg_dump -p 5433 -d shop -t orders --data-only -Fc -f orders_fix.dump
# load into a side table on production, then merge with SQL you review
```

Never restore on top of production. Restore beside it and copy back
what you need.

------------------------------------------------------------------------

# 5. Step 5 --- Encrypt Every Backup

A backup holds every row of the database. It needs the same protection
as production, and it usually sits somewhere with weaker access control.

## 5.1 The Wrong Way

``` bash
pg_dump shop > shop.sql
aws s3 cp shop.sql s3://team-files/
# plain text, in a shared bucket
```

An old dump in a misconfigured bucket is one of the most common ways
customer data leaks without anyone breaking in.

## 5.2 The Right Way

Encrypt **before** the file leaves the server, and keep the key
somewhere other than the bucket.

pgBackRest (not run in my test):

``` ini
[global]
repo1-type=s3
repo1-s3-bucket=bk-shop-mumbai
repo1-cipher-type=aes-256-cbc
repo1-cipher-pass=<from your secret store>
repo1-retention-full=4
```

Plain `pg_dump` with `openssl` (run in my test):

``` bash
pg_dump -Fc shop -f shop.dump
openssl enc -aes-256-cbc -pbkdf2 -salt \
  -in shop.dump -out shop.dump.enc -pass file:/run/secrets/backup_key
# decrypt for a restore
openssl enc -d -aes-256-cbc -pbkdf2 \
  -in shop.dump.enc -out shop.dump -pass file:/run/secrets/backup_key
```

In my test the decrypted file was byte-for-byte identical to the
original (`cmp` found no difference), and `pg_restore --list` refused
to read the encrypted file.

## 5.3 Where the Key Lives

``` mermaid
flowchart LR
    DB[("DB server")] -->|"encrypt with key"| F["backup.enc"]
    F --> B[("Backup bucket")]
    V["Secret store<br/>KMS or Vault"] -->|"key, read only<br/>by backup role"| DB
    V -.->|"separate access<br/>separate audit log"| R["Restore server"]
```

| Choice | Notes |
|--------|-------|
| Server-side encryption with KMS (S3 SSE-KMS) | Easy, but anyone who can read the bucket with KMS access reads the data. Protects the disk, not the access. |
| Client-side encryption (pgBackRest cipher, `openssl`, `age`) | The bucket only ever sees ciphertext. Better. |
| Both | Common in practice. |

Edge cases:

- **Lose the key, lose every backup.** Store the key in two places
  (e.g. KMS plus a sealed offline copy) and include "fetch the key" in
  your restore drill.
- **Key rotation**: old backups still need the old key until they
  expire. Keep old keys until the retention window has passed.
- **WAL is data too.** Encrypt the WAL archive, not just the base
  backups. pgBackRest and WAL-G do both when configured.

## 5.4 Retention

Keep backups long enough to notice a slow problem, and no longer than
you need (old backups are liability, and they cost money).

| Data | Common retention |
|------|------------------|
| PITR window (base + WAL) | 7 to 35 days |
| Monthly logical dump | 6 to 12 months |
| Legal or audit data | whatever the regulation says |

Also remember deletion requests: if a user asks to be deleted, their
data still lives in backups until those expire. Document that the
retention window is how long it takes.

------------------------------------------------------------------------

# 6. Step 6 --- Lock Them Away

Modern ransomware goes for backups first. If the credentials your app
uses can delete backups, an attacker with those credentials can too.

## 6.1 The Wrong Way

``` json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "arn:aws:s3:::bk-*"
}
```

The app's IAM user can do anything to the backup buckets. One leaked
key, one compromised CI runner, and the attacker deletes the backups,
then encrypts the database.

## 6.2 The Right Way

Three layers:

1. **A separate backup account** (or project). Production has no
   credentials in it.
2. **Write-only access** from production: it can put new objects, it
   cannot delete or change lifecycle rules.
3. **Object Lock** (WORM) on the bucket, so even an admin cannot
   delete before the retention ends.

Object Lock default retention (JSON parsed, not applied in my test):

``` json
{"ObjectLockEnabled": "Enabled",
 "Rule": {"DefaultRetention": {"Mode": "COMPLIANCE", "Days": 30}}}
```

Write-only policy for the production role (JSON parsed, not applied):

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AppCanOnlyWriteNewBackups",
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": "arn:aws:s3:::bk-shop-mumbai/*"
    },
    {
      "Sid": "NobodyInTheAppAccountDeletes",
      "Effect": "Deny",
      "Action": ["s3:DeleteObject", "s3:DeleteObjectVersion",
                 "s3:PutBucketObjectLockConfiguration",
                 "s3:PutLifecycleConfiguration"],
      "Resource": ["arn:aws:s3:::bk-shop-mumbai",
                   "arn:aws:s3:::bk-shop-mumbai/*"]
    }
  ]
}
```

``` mermaid
flowchart LR
    subgraph PROD["Production account"]
        APP["App + DB<br/>write-only role"]
    end
    subgraph BK["Backup account"]
        B[("Bucket<br/>versioning on<br/>Object Lock 30 days")]
    end
    APP -->|"PutObject only"| B
    ATK["Attacker with<br/>app keys"] -.->|"DeleteObject<br/>denied"| B
    ADM["Backup admin<br/>MFA, few people"] -->|"restore"| B
```

## 6.3 Object Lock Modes

| Mode | Who can delete before expiry | Use when |
|------|------------------------------|----------|
| **Governance** | Users with `s3:BypassGovernanceRetention` | Testing the setup, or you need an escape hatch |
| **Compliance** | Nobody, not even the root user | Real protection. Be sure about the days; you cannot shorten it. |
| **Legal hold** | Until someone removes the hold | Investigations, litigation |

Edge cases:

- Object Lock requires **versioning**. An "overwrite" creates a new
  version; the locked one stays.
- Lifecycle rules still work, but cannot delete a version before its
  lock expires. Set the lock a bit shorter than the lifecycle expiry.
- Compliance mode + a wrong `Days` value means paying for storage you
  cannot delete. Start with Governance, switch once it works.

## 6.4 Equivalents

| Platform | Immutable storage |
|----------|-------------------|
| AWS | S3 Object Lock, AWS Backup Vault Lock |
| Azure | Immutable blob storage (time-based retention) |
| GCP | Bucket retention policy with lock, Backup vault |
| Cloudflare R2 | Bucket locks |
| On-prem | Tape, or an offline disk rotated out of the building |

------------------------------------------------------------------------

# 7. Step 7 --- Test the Restore

Backup jobs report success when they finish writing. That says nothing
about whether the file can be restored.

## 7.1 The Wrong Way

``` bash
backup.sh && echo 'backup OK'
# never restored, not once
```

Ways a backup that "succeeded" turns out empty or useless:

- The dump wrote 0 bytes because the password expired, and the script
  did not check exit codes (`set -e` missing, or a pipe hid the error).
- WAL archiving had a gap, so PITR stops early.
- The encryption key was rotated and the old one deleted.
- The backup is fine, but restoring takes 9 hours against a 1-hour RTO.

## 7.2 The Right Way

``` bash
createdb drill
pg_restore -d drill -j 4 shop.dump
psql drill -tAc 'SELECT count(*) FROM orders'
```

In my test `pg_restore -j 4` loaded the dump into a fresh `drill`
database and `count(*)` returned 700, the same as the source at dump
time.

``` mermaid
flowchart TD
    S["Scheduled drill<br/>weekly"] --> N["Spin up a fresh server"]
    N --> K["Fetch key + latest backup"]
    K --> R["Restore, replay WAL<br/>to a recent time"]
    R --> C{"Row counts match<br/>within tolerance?"}
    C -->|no| P["Page on-call"]
    C -->|yes| T{"Restore time<br/>under RTO?"}
    T -->|no| P
    T -->|yes| SM["App smoke test<br/>login, checkout"]
    SM --> REC["Record result + duration<br/>destroy server"]
```

## 7.3 What a Drill Should Check

| Check | How |
|-------|-----|
| Files restore at all | `pg_restore` / PITR exits 0 |
| Data is recent | `max(created_at)` close to the drill's target time |
| Row counts | Compare key tables with prod counts taken at the target time |
| Constraints and indexes exist | `pg_restore` errors, or compare `\d` output |
| RTO | Time the whole thing, including download and WAL replay |
| App works | Point a staging app at it, log in, place an order |
| People know how | Rotate who runs it, use the written runbook |

Row counts on a live table move during the drill. Compare against a
count recorded at the target time, or allow a small tolerance, or
compare a table that is append-only by date (`WHERE created_at <
target`).

## 7.4 Useful Checks on a Dump File

``` bash
pg_restore --list shop.dump | head        # table of contents, fails on a corrupt file
pg_restore --list shop.dump | grep -c "TABLE DATA"
```

A quick `--list` is a cheap daily check, but it only proves the header
and table of contents are readable. Only a real restore proves the data.

------------------------------------------------------------------------

# 8. Step 8 --- Alert on Failures

Backup jobs fail silently because nobody reads their output. A failure
you find out about on restore day is the worst possible time.

## 8.1 The Wrong Way

``` bash
0 2 * * * backup.sh >/dev/null 2>&1
# errors go nowhere
```

A real pattern: the archive disk fills up, `archive_command` starts
failing, WAL quietly piles up in `pg_wal`, and nobody notices for days.
The RPO went from 1 minute to "since the disk filled", and then the
primary's own disk fills and the database stops.

## 8.2 The Right Way

Postgres tracks archiving for you:

``` sql
SELECT archived_count,
       failed_count,
       last_archived_wal,
       last_failed_wal,
       now() - last_archived_time AS lag
FROM pg_stat_archiver;
-- alert if lag > 10 min, or last_failed_time > last_archived_time
```

I broke archiving on purpose in my test (`archive_command = 'false'`)
and forced a WAL switch. Within seconds `failed_count` was above 0,
`last_failed_wal` was set, and `last_failed_time` was newer than
`last_archived_time`. After resetting the command, the archiver caught
up and `last_archived_wal` moved past the failed one.

`failed_count` only goes up (until stats are reset), so alert on "the
latest failure is newer than the latest success", not on
`failed_count > 0`.

## 8.3 A Small Monitor in Node

Syntax-checked with `node --check`; not run against a live database in
my test (the `pg` package was not installed).

``` javascript
// backup-monitor.js: run every 5 minutes from cron or a scheduler
const { Client } = require('pg');

const MAX_ARCHIVE_LAG_SEC = 10 * 60;        // RPO budget for WAL
const MAX_BASE_AGE_SEC = 8 * 24 * 3600;     // weekly base + 1 day slack

async function checkArchiver(client) {
  const { rows } = await client.query(`
    SELECT failed_count,
           last_failed_time,
           last_archived_time,
           EXTRACT(EPOCH FROM now() - last_archived_time)::int AS lag_sec
    FROM pg_stat_archiver`);
  const r = rows[0];
  const problems = [];
  if (r.last_archived_time === null) problems.push('WAL has never been archived');
  else if (r.lag_sec > MAX_ARCHIVE_LAG_SEC) problems.push(`last WAL archived ${r.lag_sec}s ago`);
  if (r.last_failed_time && (!r.last_archived_time || r.last_failed_time > r.last_archived_time)) {
    problems.push(`archive_command is failing since ${r.last_failed_time.toISOString()}`);
  }
  return problems;
}

function checkBaseBackup(newestBaseTime) {
  if (!newestBaseTime) return ['no base backup found'];
  const age = (Date.now() - newestBaseTime.getTime()) / 1000;
  return age > MAX_BASE_AGE_SEC ? [`newest base backup is ${Math.round(age / 3600)}h old`] : [];
}

async function main(page) {
  const client = new Client();               // PG* env vars
  await client.connect();
  try {
    const problems = [
      ...(await checkArchiver(client)),
      ...checkBaseBackup(new Date(process.env.NEWEST_BASE_ISO || 0)),
    ];
    if (problems.length) await page(problems.join('; '));
  } finally {
    await client.end();
  }
}

module.exports = { main, checkBaseBackup };
```

Edge case: on a very quiet database with `archive_timeout` unset, no
WAL is archived for hours and the lag alert fires falsely. Either set
`archive_timeout` or compare the lag with `pg_current_wal_lsn()`
movement.

## 8.4 What to Alert On

``` mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Lagging: no WAL archived for 10 min
    Healthy --> Failing: last failure newer than last success
    Lagging --> Healthy: archive catches up
    Failing --> Healthy: archive_command fixed
    Failing --> DiskRisk: pg_wal keeps growing
    DiskRisk --> Outage: primary disk full
    Healthy --> Stale: newest base backup too old
    Stale --> Healthy: new base backup
```

| Alert | Threshold | Why |
|-------|-----------|-----|
| WAL archive lag | > RPO budget (e.g. 10 min) | RPO is broken right now |
| Archive failing | latest failure newer than latest success | Gap in the chain |
| `pg_wal` size | > 50% of disk | Archive failures turn into an outage |
| Newest base backup age | > schedule + slack | WAL replay gets longer, RTO grows |
| Last restore drill | failed, or older than 2 weeks | Backups may not work |
| Backup size | dropped > 50% from last time | Empty or partial backup |

Route these to a pager, not just a log or a Slack channel nobody reads
at night.

------------------------------------------------------------------------

# 9. Common Backup Bugs and Their Fix

| Bug | What happens | Fix |
|-----|--------------|-----|
| Backup on the same disk as the DB | Both die together | 3-2-1, copy to another region |
| Only nightly dumps | Up to 24 h of data lost | Base backup + WAL archive |
| Treating a replica as the backup | `DELETE` replicates instantly | PITR from archived WAL |
| `archive_command` returns 0 on failure | Silent WAL gap | Let it fail loudly, use a real tool |
| Forgot `recovery.signal` | Postgres ignores the recovery target | Create it before starting |
| Default `recovery_target_action = pause` | Restored server waits read-only, looks "stuck" | Set `promote`, or call `pg_wal_replay_resume()` |
| Restored copy still has `archive_mode` on | Writes into the live archive | Disable archiving on restore servers |
| Target time without a time zone | Restore stops hours off | Always add the offset |
| Plain-text dump in a shared bucket | Data leak without a breach | Encrypt before upload |
| App keys can delete backups | Ransomware deletes them first | Separate account, write-only role, Object Lock |
| Never restored | You find out on the worst day | Weekly automated drill |
| Pipe hides `pg_dump` errors | 0-byte "successful" backups | `set -euo pipefail`, check size |

------------------------------------------------------------------------

# 10. The Full PITR Setup

This is the script I ran on my laptop (Postgres 16, macOS) to prove
the PITR and drill steps. It creates a throwaway cluster on port 5499,
archives WAL to a folder, takes a base backup, adds rows, deletes
everything, and then restores to just before the delete. Change `S` to
a scratch folder. Do not run it against a real server.

``` bash
set -e
export LC_ALL=en_US.UTF-8
S=/tmp/pitr-demo; rm -rf $S; mkdir -p $S/wal ~/.pgs
P() { psql -h $HOME/.pgs -p 5499 -U postgres -X -qtA "$@"; }

# 1. a primary with WAL archiving
initdb -D $S/db -U postgres >/dev/null 2>&1
cat >> $S/db/postgresql.conf <<EOF
wal_level = replica
archive_mode = on
archive_timeout = 60
archive_command = 'test ! -f $S/wal/%f && cp %p $S/wal/%f'
EOF
pg_ctl -D $S/db -o "-p 5499 -k $HOME/.pgs" -l $S/log1 start -w >/dev/null

# 2. data, base backup, more data
P -c "CREATE DATABASE shop"
P -d shop -c "CREATE TABLE orders(id int primary key, amt int);
              INSERT INTO orders SELECT g, g FROM generate_series(1,1000) g;"
pg_basebackup -h $HOME/.pgs -p 5499 -U postgres -D $S/base -Fp -X none
P -d shop -c "INSERT INTO orders SELECT g,g FROM generate_series(1001,1500) g;"
P -c "SELECT pg_create_restore_point('before_cleanup')"

# 3. remember a time, then the mistake
sleep 1.2; T=$(P -c "SELECT now()::timestamptz(0)"); sleep 1.5
P -d shop -c "DELETE FROM orders;"
P -c "SELECT pg_switch_wal()" >/dev/null; sleep 2
echo "after delete: $(P -d shop -c 'select count(*) from orders')"   # 0
P -c "SELECT archived_count, failed_count,
       now() - last_archived_time < interval '1 min' FROM pg_stat_archiver"

# 4. a logical dump for the drill
P -d shop -c "INSERT INTO orders SELECT g,g FROM generate_series(1,700) g;"
pg_dump -h $HOME/.pgs -p 5499 -U postgres -Fc shop -f $S/shop.dump
pg_ctl -D $S/db stop -w >/dev/null

# 5. PITR: base backup + WAL replay to time T on a new data dir
cp -R $S/base $S/r; chmod 700 $S/r
sed -i '' '/^archive_/d' $S/r/postgresql.conf      # macOS sed; on Linux use sed -i
cat >> $S/r/postgresql.conf <<EOF
restore_command = 'cp $S/wal/%f %p'
recovery_target_time = '$T'
recovery_target_action = 'promote'
EOF
touch $S/r/recovery.signal
pg_ctl -D $S/r -o "-p 5499 -k $HOME/.pgs" -l $S/log2 start -w >/dev/null; sleep 2
echo "restored rows: $(P -d shop -c 'select count(*) from orders')"   # 1500
grep -i "recovery stopping\|archive recovery complete" $S/log2

# 6. restore drill from the logical dump
P -c "CREATE DATABASE drill"
pg_restore -h $HOME/.pgs -p 5499 -U postgres -d drill -j 4 $S/shop.dump
echo "drill rows: $(P -d drill -c 'select count(*) from orders')"     # 700
pg_ctl -D $S/r stop -w >/dev/null
```

What it printed for me:

``` text
NOTICE:  all required WAL segments have been archived
after delete: 0
4|0|t
restored rows: 1500
recovery stopping before commit of transaction 734
archive recovery complete
drill rows: 700
```

To restore to the named restore point instead of a time, replace the
`recovery_target_time` line with
`recovery_target_name = 'before_cleanup'`. I ran that variant as well
and it also returned 1500 rows.

For production, swap the `cp` commands for pgBackRest or WAL-G so WAL
goes to encrypted, locked object storage (Steps 5 and 6), and run the
restore half of this script on a schedule as your drill (Step 7).

------------------------------------------------------------------------

# 11. Backup and Recovery Checklist

``` text
[ ] RPO and RTO written down per database, agreed with the business
[ ] Data tiered: not everything needs a 1-minute RPO
[ ] 3 copies, 2 kinds of storage, 1 in another region
[ ] Backups in a separate account; production can only write
[ ] wal_level = replica, archive_mode = on, archive_timeout set
[ ] archive_command fails loudly and never overwrites
[ ] Base backup at least weekly (pgBackRest / WAL-G / managed)
[ ] Logical dump as a second, portable copy
[ ] Encrypted before upload; key stored outside the bucket, in 2 places
[ ] Object Lock (or equivalent) with a retention you have checked
[ ] Retention window documented (also answers "when is deleted data gone")
[ ] PITR runbook: new server, recovery.signal, target with time zone
[ ] Restore points created before risky migrations and cleanups
[ ] Weekly automated restore drill: row counts, timing, smoke test
[ ] Alerts: archive lag, archive failing, pg_wal size, base age, drill
[ ] Alerts page a person, not just a channel
```

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. What are RPO and RTO, and how do they change the design?** RPO is
how much data you can lose, RTO is how long you can be down. A 24-hour
RPO allows nightly dumps; a 1-minute RPO needs continuous WAL archiving;
near-zero needs a synchronous replica. A short RTO needs fast restores
(physical backups, parallel restore, a warm standby) and a practised
runbook.

**Q2. Is a read replica a backup?** No. A replica copies every change,
including the bad ones, within milliseconds. It protects against
hardware failure and helps RTO. Only backups with history (base backup +
WAL, or snapshots over time) protect against mistakes, bugs and
ransomware.

**Q3. Someone ran `DELETE FROM orders` with no `WHERE` at 2:03 PM. Walk
me through the recovery.** Stop the bleeding (block the job or user).
Find the time or transaction id from logs. On a new server, restore
the latest base backup before 2:03, set `restore_command`,
`recovery_target_time` just before the delete, create
`recovery.signal`, and start it (pause first if unsure). Verify the
rows. Then either switch the app to the restored server (losing writes
after 2:03 unless you replay them) or copy just the deleted rows back
into production. Afterwards, add a restore drill and stricter access so
it cannot happen as easily.

**Q4. Logical vs physical backups: when do you use each?** Logical
(`pg_dump`) is portable across versions and lets you restore one table,
but it is a single moment in time and slow to restore on large
databases. Physical (base backup + WAL) restores fast and supports PITR
but only to the same major version and the whole cluster. Production
usually runs physical for PITR plus a periodic logical dump.

**Q5. How do you protect backups from ransomware?** Keep them in a
separate account, give production only write access, turn on immutable
storage (S3 Object Lock in compliance mode or a locked backup vault),
encrypt with a key the attacker cannot reach, and keep one offline or
air-gapped copy. Then test restores, because an attacker may also
corrupt data slowly before acting.

**Q6. How would you know a backup is broken before you need it?**
Monitor `pg_stat_archiver` lag and failures, watch `pg_wal` size,
alert on base backup age and on sudden size drops, and run an
automated restore drill that checks row counts, data freshness and
restore time against the RTO.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Targets       RPO = data you can lose    RTO = time to be back
3-2-1         3 copies, 2 media, 1 offsite (other region + account)
Archive       wal_level=replica  archive_mode=on  archive_timeout=60
Base backup   pg_basebackup -D dir -Fp -X none   (or pgBackRest / WAL-G)
PITR          restore_command + recovery_target_time + recovery.signal
              recovery_target_action = 'promote' (default is pause)
Restore pt    SELECT pg_create_restore_point('before_cleanup');
Logical       pg_dump -Fc db -f db.dump   pg_restore -d new -j 4 db.dump
Encrypt       client-side before upload; key outside the bucket
Lock          separate account, write-only role, Object Lock COMPLIANCE
Drill         weekly: restore, row counts, time vs RTO, smoke test
Alert         pg_stat_archiver lag + failures, pg_wal size, base age
```

> **Nobody needs backups. Everybody needs restores. Practise the restore.**

In the standard read-replica setup (also called leader–follower, primary–replica, or master–slave replication) there is exactly one leader. Every write (INSERT, UPDATE, DELETE, schema change) goes to it. The leader records each change in its replication log, which is the WAL in Postgres or the binlog in MySQL, and streams that log to the replicas. Each replica replays the log to stay in sync. Replicas only serve reads. If a client sends a write to a replica, the replica rejects it.

This is why read replicas help with **read-heavy** workloads but not write-heavy ones. Adding replicas increases how many reads you can serve. Write throughput stays capped at what one leader can handle.

A few follow-ups interviewers usually ask about:

- **Replication lag.** With asynchronous replication, which is the common default, a replica can be milliseconds to seconds behind the leader. A user who writes and then reads right away from a replica might not see their own write. The usual fixes are to send that user's reads to the leader for a short time after they write (read-your-writes consistency), or to pin a user to one replica so their reads stay consistent (monotonic reads).
- **Sync vs. async.** Synchronous replication means the leader waits for a replica to confirm before acknowledging the write. That's more durable but slower, and a slow replica blocks writes. Many systems compromise with *semi-synchronous* replication: one replica is synchronous and the rest are async.
- **Failover.** If the leader dies, one replica is promoted to be the new leader. This can happen automatically, as in AWS RDS Multi-AZ or Patroni for Postgres. The risks are losing writes that hadn't replicated yet, and *split-brain*, where two nodes both think they're the leader.

For comparison, other replication models exist. **Multi-leader** setups let several nodes accept writes, often one per region, and have to resolve write conflicts. **Leaderless** systems like Cassandra and DynamoDB send writes to multiple nodes and use quorums (W + R > N). Those are different designs, though. When someone says "read replicas," they mean the single-leader model.

If you need to scale writes rather than reads, replication won't do it. The answer there is **sharding**, where each shard has its own leader and its own replicas.

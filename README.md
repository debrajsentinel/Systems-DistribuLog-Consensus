# DistribuLog — Local Consensus and WAL Research Prototype

DistribuLog is a Java 21 research prototype exploring node-state transitions, loopback RPC handling, and a checksummed append-only write-ahead log. It is **not a production Raft implementation** and must not be used as a production distributed database or consensus service.

## What is implemented

- A binary WAL record format containing a magic byte, CRC32 checksum, term, index, payload length, and UTF-8 command payload.
- WAL append, replay, checksum verification, and index-based rewrite/truncation.
- Node state labels for FOLLOWER, CANDIDATE, and LEADER, with a simplified local election routine.
- Loopback TCP handlers for vote requests, heartbeat-like messages, and client commands.
- An in-memory key/value state machine for simple `key=value` commands.
- Java 21 virtual threads for server and request handling.

## Important correctness limitations

The current implementation does **not** provide the Raft safety or durability guarantees implied by the full Raft protocol:

- Vote handling does not enforce the candidate log-up-to-date rule, despite receiving last-log metadata.
- Election timers are periodic rather than reset by valid leader contact; nodes can repeatedly start elections.
- The APPEND_ENTRIES handler does not validate previous log terms/indexes or append replicated entries.
- A leader's `clientWrite` appends and applies locally; it does not replicate to peers or wait for a quorum.
- The network client handler accepts commands only when the receiving node is already leader; there is no authenticated client identity or secure transport.
- Commit indexes, replicated state-machine application, snapshots, and crash-safe consensus recovery are not fully implemented.
- The integration test uses `forceLeader()` and local writes; it does not prove leader election, quorum replication, or linearizability.

CRC32 detects accidental corruption; it is not cryptographic authentication and does not protect against deliberate tampering.

## Build

Requires JDK 21 or later.

```bash
mkdir -p target/classes target/test-classes
javac -d target/classes src/main/java/factory/*.java
javac -cp target/classes -d target/test-classes src/test/java/factory/*.java
```

## Run tests

```bash
java -cp target/classes:target/test-classes factory.CoreTest
java -cp target/classes:target/test-classes factory.IntegrationTest
```

The integration test currently checks local node lifecycle and local state-machine behavior only. Passing it is not evidence of distributed consensus correctness.

## Security and deployment

- Bindings are configured for loopback addresses in the current implementation.
- There is no TLS, authentication, authorization, or hostile-network hardening.
- Do not expose this prototype to untrusted networks or store important production data in it.

## Roadmap before any production claim

1. Implement full RequestVote log freshness and one-vote-per-term persistence.
2. Implement AppendEntries consistency checks, log replication, conflict repair, and quorum commit.
3. Apply only committed entries, with persistent commit metadata and recovery tests.
4. Reset randomized election deadlines on valid leader contact.
5. Add protocol framing limits, timeouts, authentication, and TLS.
6. Add multi-process fault-injection tests for partitions, restarts, stale logs, and linearizability.

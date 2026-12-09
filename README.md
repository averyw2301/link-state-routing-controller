# Link-State Routing Controller

A Java-based network routing controller that calculates forwarding tables and responds to network topology changes, link failures, and network recovery.

Developed as part of my CSC 138 Computer Networks coursework at Sacramento State.

## Features

- Link-state topology management
- Dijkstra shortest-path computation
- Next-hop forwarding table construction
- Atomic forwarding snapshot publication
- Network partition and recovery handling
- Event generation tracking
- Computation and publication timing

## Architecture

Topology Event → Graph Snapshot → Dijkstra Solver → Forwarding Table Builder → Atomic Publication

## My Contribution

I implemented two core methods:

- `RoutingController.handle()` — processes topology events, coordinates route computation, and publishes complete forwarding snapshots.
- `ForwardingTableBuilder.build()` — determines next hops, path costs, and destination reachability.

The Dijkstra solver, TCP server, JSON parser, topology graph, and forwarding store were provided as coursework infrastructure.

## Build and Run

Requirements: Java 21 or newer.

Compile:

```bash
javac --release 21 cpe.java ForwardingTests.java
```

Start the routing controller:

```bash
java cpe 8080
```

Run forwarding tests:

```bash
java ForwardingTests
```

## Testing and Verification

```text
PASS  self route
PASS  direct neighbor
PASS  multi-hop route
PASS  unreachable destination
PASS  complete table
PASS  selected equal-cost predecessor tree
PASS  large path cost
PASS  unmodifiable result
PASS  rebuild without obsolete routes

9/9 cases passed
```

Additional topology simulator testing verified network failures, partitions, recovery, and preservation of installed state following rejected events.

## Engineering Tradeoffs

- Synchronized event processing prevents overlapping computations and stale publications.
- Immutable forwarding tables protect previously published routing information.
- Complete table reconstruction prevents obsolete routes from remaining active.
- Atomic publication ensures readers observe a consistent forwarding snapshot.
- Full recomputation simplifies consistency but increases computational work as the network grows.

## Future Improvements

- Incremental route computation
- Interactive topology visualization
- Performance benchmarking across larger networks

## Technologies

Java 21, TCP, Dijkstra's Algorithm, Graph Theory, Concurrency, AtomicReference, Computer Networking.

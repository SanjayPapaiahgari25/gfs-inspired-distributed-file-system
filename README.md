# GFS-Inspired Distributed File System

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Distributed%20Storage-2563EB)
![Networking](https://img.shields.io/badge/Networking-TCP%2FIP-475569)
![Status](https://img.shields.io/badge/Status-Academic%20Prototype-orange)

A distributed file storage prototype written in Python, inspired by the [Google File System (GFS) paper](https://research.google/pubs/the-google-file-system/). Originally developed as an Operating Systems course project at IIIT Hyderabad, it explores how a distributed storage system manages file metadata, partitions data into chunks, distributes replicas, and responds to storage-node failures.

The system separates metadata coordination from file-data transfer: clients obtain chunk locations from a master server and communicate directly with storage nodes to read and write data.

> **Project status:** Educational implementation, intended for local experimentation. The original implementation is preserved here; the improvements in the roadmap are not yet implemented.

## Key features

| Feature | Implementation |
| --- | --- |
| Chunk-based storage | Files are divided into 2 KiB chunks and distributed across storage nodes. |
| Centralized metadata | The master tracks file names, chunk identifiers and replica locations. |
| Load-aware allocation | Chunk placement uses the recorded number of chunks per available node. |
| Replication | Placement logic targets two copies of each chunk on different nodes. |
| Direct data transfer | Clients exchange file data with chunk servers rather than routing it through the master. |
| Failure detection | Periodic TCP connectivity checks track available chunk servers. |
| Replica repair | Recovery logic attempts to copy affected chunks from surviving replicas to available nodes. |
| Metadata recovery | File and replica metadata are persisted in a local text snapshot. |
| Backup master | Clients attempt to contact the secondary master if connection to the primary fails. |
| Concurrent connections | Servers use Python threads to handle incoming connections. |
| File operations | Interactive commands for upload, download, listing, experimental append and lease management. |

The features above describe mechanisms present in the source, not verified availability, consistency or durability guarantees.

## Architecture

```mermaid
flowchart TD
    C[Client CLI]
    M[Primary master :7082]
    B[Backup master :7083]
    L[(Local metadata snapshot)]
    subgraph S[Storage nodes]
        S1[Chunk server 1 :6467]
        S2[Chunk server 2 :6468]
        S3[Chunk server 3 :6469]
        S4[Chunk server 4 :6470]
    end
    C -->|Metadata requests| M
    C -.->|Connection fallback| B
    M --- L
    B --- L
    M -.->|Health checks and repair coordination| S
    C ==>|Direct chunk transfers| S
    S1 <-->|Example replica transfer| S2
```

### Components

| Component | Responsibility |
| --- | --- |
| Primary master | Maintains file-to-chunk and chunk-to-replica mappings, coordinates placement and monitors storage nodes. |
| Backup master | Provides an alternative metadata endpoint and reads the shared metadata snapshot; it is not a consensus-based standby. |
| Chunk servers | Persist chunks to local directories, serve reads and exchange replica data. |
| Client | Exposes an interactive command interface, splits files into chunks and reconstructs downloaded files. |

### Upload flow

1. The client sends the file name and size to the master.
2. The master determines the chunk count, assigns storage locations and records replica mappings.
3. The client splits the file and sends chunks to their assigned storage nodes over TCP.
4. A receiving node queries the master for the replica destination and forwards a copy to that node.

### Download flow

1. The client requests the file's chunk locations from the master.
2. The master selects replica locations using its view of active nodes and returns an ordered chunk list.
3. The client retrieves the chunks directly from the selected storage nodes.
4. The client reconstructs the file in its local `Client/` directory.

### Failure detection and recovery

The masters periodically probe the chunk servers (the primary uses a six-second sleep between checks). When a node becomes unavailable, the repair logic attempts to identify its affected chunks and arrange copies from their remaining replicas to other available nodes. This is a best-effort recovery mechanism; replica acknowledgement, retry handling and recovery under multiple simultaneous failures need further work.

## Technology stack

- **Language:** Python 3
- **Networking:** TCP sockets and a custom application-level message format
- **Concurrency:** `threading`
- **Storage:** Local filesystem and in-memory metadata structures
- **Persistence:** Text-based metadata snapshot
- **Serialization:** Python `pickle` (legacy implementation; trusted local environment only)

## Repository structure

```text
Google-File-System-implementation/
├── Master_Server.py              # Primary metadata server and recovery logic
├── Backup_Master_Server.py       # Secondary metadata server
├── chunk_server.py               # Chunk storage and replica transfers
├── client.py                     # Interactive file-system client
├── gfs.conf                      # Original configuration reference
├── Google_file_system_report.pdf # Academic project report
└── README.md
```

## Getting started

### Prerequisites

- Python 3 and Git
- Seven terminal sessions, all using the same repository directory
- A trusted local development environment

The current scripts use standard-library modules, so no third-party Python packages are required. The code is legacy Python 3; compatibility with recent Python releases has not been fully validated. In particular, the lease implementation calls `time.clock()`, which was removed in Python 3.8.

### 1. Clone the repository

```bash
git clone https://github.com/SanjayPapaiahgari25/Google-File-System-implementation.git
cd Google-File-System-implementation
```

Create the storage directories before starting the servers so that a node can receive replica data even before its first client upload:

```bash
mkdir -p 1 2 3 4 Client
```

### 2. Start the four chunk servers

Run one command per terminal from the repository directory:

```bash
# Terminal 1
python3 chunk_server.py 6467

# Terminal 2
python3 chunk_server.py 6468

# Terminal 3
python3 chunk_server.py 6469

# Terminal 4
python3 chunk_server.py 6470
```

### 3. Start the master servers

```bash
# Terminal 5 — primary master
python3 Master_Server.py

# Terminal 6 — backup master
python3 Backup_Master_Server.py
```

Allow the initial health-check cycle to complete before issuing file operations. Check the master logs for the active node list.

### 4. Start the client

```bash
# Terminal 7
python3 client.py
```

### Default ports

| Service | Port |
| --- | ---: |
| Primary master | 7082 |
| Backup master | 7083 |
| Chunk server 1 | 6467 |
| Chunk server 2 | 6468 |
| Chunk server 3 | 6469 |
| Chunk server 4 | 6470 |

**Configuration note:** The current Python scripts use the hardcoded ports above. The original `gfs.conf` contains different chunk-server ports and is not the effective runtime configuration. Changing that file alone will not reconfigure the cluster.

## Client commands

Enter these commands inside the interactive client, not in the shell.

| Command | Description |
| --- | --- |
| `upload sample.txt` | Upload a local file to the cluster. |
| `listfiles` | List files registered with the master. |
| `download sample.txt` | Retrieve the file into `Client/sample.txt`. |
| `update sample.txt extra.txt` | Append a local file's contents to the first local file and attempt to update distributed chunks (experimental). |
| `lease sample.txt` | Request a file-level lease (experimental). |
| `unlease sample.txt` | Release a file-level lease. |
| `exit` | Exit the client. |

Use simple file names without spaces, colons or directory components with the current command protocol. The experimental update command modifies the first local file before contacting the master; use disposable files. Lease commands are not a guarantee of mutual exclusion and require modernization on recent Python versions.

## Suggested local smoke test

The following steps are a manual validation procedure, not published test results.

Create a disposable multi-chunk file in a separate shell:

```bash
python3 -c "from pathlib import Path; Path('sample.txt').write_bytes(b'GFS demo data\\n' * 1000)"
```

Inside the running client:

```text
upload sample.txt
listfiles
download sample.txt
```

Allow replica transfers to settle, then check the original and downloaded data from a shell:

```bash
cmp sample.txt Client/sample.txt
```

A successful `cmp` produces no output. Repeat the download after stopping one chunk-server process to investigate recovery behavior; allow the health-check and repair cycles to run first. Verify the bytes again and inspect the storage directories and server logs. These checks are intended to reveal issues as well as demonstrate the design; success is not guaranteed by the current prototype.

### Generated local state

The scripts create or use `1/`, `2/`, `3/`, `4/` for chunk data, `Client/` for downloaded files, and `log_file.txt` for metadata. Run experiments using disposable data. Preserve these files when investigating restart behavior; avoid committing generated data or metadata to the repository.

## Engineering trade-offs and current limitations

| Design decision | Trade-off / limitation |
| --- | --- |
| Central metadata coordinator | Simplifies location lookup but introduces a metadata bottleneck and a single-master dependency. |
| Small fixed chunks (2 KiB) | Convenient for experimentation but increases request and metadata overhead for large files. |
| Direct client-to-node transfers | Keeps file bytes off the master but requires reliable client and storage-node protocols. |
| Two-replica placement | Explores redundancy without the cost of more copies; repair is best effort and unverified. |
| Thread-per-connection handling | Simple concurrency model, but shared metadata is not consistently synchronized. |
| Local snapshot and backup endpoint | Demonstrates recovery concepts but lacks atomic metadata commits, continuous synchronization and leader fencing. |

Additional limitations:

- TCP reads and writes do not consistently handle partial messages; files may be truncated or corrupted.
- Metadata can become visible before chunk writes have been acknowledged. Interrupted uploads are not transactional.
- Leases and append operations are experimental; concurrent mutation correctness is not guaranteed.
- Node addresses and chunk size are hardcoded. The prototype simulates a cluster on one machine rather than independent failure domains.
- The scripts use unsafe deserialization (`pickle` and `eval`) and have no authentication or transport encryption. Run only in an isolated, trusted environment; the server sockets may bind to all interfaces.
- No automated test suite, reproducible benchmark results or formal reliability guarantees are currently provided.

## Roadmap

Planned improvements for evolving the academic prototype into a more robust distributed storage engine:

- [ ] Add baseline unit, integration and failure-injection tests using pytest.
- [ ] Fix partial TCP transfers and shared-state race conditions.
- [ ] Introduce structured messages, safer serialization and a modern Python package layout.
- [ ] Make chunk size, node addresses and replication factor configurable.
- [ ] Add dynamic storage-node registration and heartbeat-based membership tracking.
- [ ] Implement staged uploads, write acknowledgements and transactional metadata persistence.
- [ ] Verify chunk integrity with checksums and implement idempotent retries and replica repair.
- [ ] Containerize the local cluster and add CI, structured logging and metrics.
- [ ] Benchmark throughput, concurrent clients, chunk sizes, failure detection and recovery time.
- [ ] Explore PyTorch checkpoint storage and restoration as an ML infrastructure use case.

These items are future work, not features of the current implementation.

## References

- [The Google File System](https://research.google/pubs/the-google-file-system/) — Sanjay Ghemawat, Howard Gobioff and Shun-Tak Leung, SOSP 2003.
- [Original academic project report](Google_file_system_report.pdf).

## Acknowledgements

Originally developed as part of the Operating Systems course at the International Institute of Information Technology, Hyderabad (IIIT Hyderabad). This is an independent educational implementation inspired by the published GFS architecture, not Google's production file system.

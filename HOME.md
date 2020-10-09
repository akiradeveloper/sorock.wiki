# Welcome! lol is the best Raft library ever

This is a set of documents to understand how lol is designed and how to make your own application with this library.

Table of Contents:

- Architecture
  - Overview: RaftApp, RaftCore and companion threads
  - Log and snapshot: How the design's evolved
  - Storage abstraction
  - Two types of making snapshot: Copy and Fold
- Client Interaction
  - Various type of interactions
  - Processing queries
  - Gateway: Track the cluster membership from outside
- Cluster Management
  - Single-server changes: No joint consensus
  - Example
- Tools
  - lol-admin
  - lol-monitor
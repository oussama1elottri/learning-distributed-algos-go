# Distributed Systems & Algorithms in Go

This repository documents my journey in mastering **Distributed Algorithms** and **High-Performance Computing (HPC)** using the **Go (Golang)** programming language. 

Created as part of the Master 1 Computer Science curriculum (USTHB).

## 🚀 Project Overview

The goal of this project is to move from basic concurrency primitives to complex distributed architectures. It focuses on the **CSP (Communicating Sequential Processes)** model used by Go.

## 📂 Modules

### 1. Concurrency Patterns
Implementation of fundamental synchronization patterns without locks (Mutex), relying instead on Go Channels.
- **Worker Pools:** Dividing a large array sum across multiple Goroutines using `sync.WaitGroup`.
- **Producer-Consumer:** Asynchronous data processing pipelines.

### 2. Distributed Topologies
Simulating network graphs where nodes (Goroutines) communicate via message passing.
- **Ring Network:** A simulation of $N$ nodes connected in a unidirectional ring. Implements a Client-Server logic where messages are routed hop-by-hop to a specific server node.

### 3. Future Work
- Implementation of Leader Election (Chang-Roberts, Bully Algorithm).
- Logical Clocks (Lamport, Vector Clocks).
- Microservices Architecture using REST/gRPC.

## 🛠️ Tech Stack
- **Language:** Go (Golang)
- **Key Concepts:** Goroutines, Channels, Select, WaitGroups, Mutex.

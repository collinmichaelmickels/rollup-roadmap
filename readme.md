ROLLUP
Distributed Computing. Quantum Infrastructure. Open Access.

Building the foundation for publicly accessible quantum computing.

Website | X | GitHub

Overview

Rollup is developing distributed computing infrastructure designed to bring next-generation computational capabilities to a broader audience.

The project combines virtualized server infrastructure, distributed processing, high-performance computing, and quantum computing technologies into a unified architecture.

Our long-term objective is to advance publicly accessible quantum computing infrastructure, creating a foundation for developers, researchers, and organizations to access emerging computational technologies.

We believe the next generation of computing infrastructure should be accessible, scalable, and globally distributed.

Infrastructure
Distributed Virtual Computing Network

The Rollup infrastructure is designed around interconnected virtual servers that operate as distributed computing nodes.

Rather than relying on a single centralized machine, computational workloads can be allocated across multiple virtualized environments.

The architecture is designed around the following components:

Virtual Compute Nodes: Independent virtual server instances providing distributed computational resources.
Orchestration Layer: Coordinates workloads and manages communication between computing nodes.
Distributed Processing: Enables computational tasks to be allocated across available infrastructure.
Quantum Simulation: Supports quantum circuit simulation using classical computing resources.
Hardware Integration: Provides an architectural pathway toward connecting physical quantum processing units.
System Architecture
text
                  ROLLUP NETWORK
                        |
                CONTROL PLANE
                        |
                COMPUTE ORCHESTRATOR
                        |
             DISTRIBUTED SCHEDULER
                        |
          +-------------+-------------+
          |             |             |
       NODE 01       NODE 02       NODE 03
       Virtual       Virtual       Virtual
       Server        Server        Server
          |             |             |
          +-------------+-------------+
                        |
                COMPUTE CLUSTER
                        |
             +----------+----------+
             |                     |
        CLASSICAL HPC        QUANTUM SIMULATION
             |                     |
             +----------+----------+
                        |
                   ROLLUP API
                        |
              FUTURE QUANTUM QPU

Deployment

The initial reference architecture uses containerized virtual services to demonstrate distributed infrastructure.

Requirements
Docker Engine
Docker Compose
Python 3.11 or later
Linux-based host or compatible environment
Repository Setup
bash
git clone https://github.com/rollup/rollup.git

cd rollup

Infrastructure Configuration

Create a docker-compose.yml file:

yaml
services:

  orchestrator:
    image: python:3.11-slim
    container_name: rollup-orchestrator
    working_dir: /app
    volumes:
      - ./app:/app
    command: python orchestrator.py
    ports:
      - "8000:8000"
    restart: unless-stopped
    networks:
      - rollup-network

  compute-node-01:
    image: python:3.11-slim
    container_name: rollup-node-01
    command: python -m http.server 9001
    restart: unless-stopped
    networks:
      - rollup-network

  compute-node-02:
    image: python:3.11-slim
    container_name: rollup-node-02
    command: python -m http.server 9001
    restart: unless-stopped
    networks:
      - rollup-network

  compute-node-03:
    image: python:3.11-slim
    container_name: rollup-node-03
    command: python -m http.server 9001
    restart: unless-stopped
    networks:
      - rollup-network

networks:
  rollup-network:
    driver: bridge

Start the Infrastructure
bash
docker compose up -d


Verify the running services:

bash
docker compose ps


Monitor resource utilization:

bash
docker stats


This configuration provides a basic containerized reference environment. Production deployments would require additional workload scheduling, service discovery, authentication, monitoring, and fault tolerance.

Quantum Computing Integration

Rollup's architecture is designed to support the integration of quantum computing software and hardware.

Potential software integrations include:

Qiskit
CUDA-Q
PennyLane
Cirq

The initial focus is on enabling quantum simulation through classical computing infrastructure, with future compatibility for physical quantum processing units.

Virtualized computing infrastructure provides the classical processing layer; it does not itself constitute quantum hardware.

Development Roadmap
Stage	Development Objective
01	Distributed virtual server infrastructure
02	Compute orchestration and workload distribution
03	High-performance computing integration
04	Quantum simulation environment
05	Public developer infrastructure
06	Physical quantum hardware integration
Open Infrastructure

Our vision extends beyond conventional cloud computing.

We aim to develop infrastructure that makes advanced computational technologies more accessible through an open, distributed, and scalable architecture.

Rollup represents a step toward a future in which access to next-generation computing is not restricted to centralized research facilities.

Project

ROLLUP

Building the infrastructure for the next generation of computing.

X: https://x.com/rollup

GitHub: https://github.com/rollup

This repository contains an illustrative reference architecture. Deployment examples are not evidence of operational quantum hardware or a production-scale supercomputer.

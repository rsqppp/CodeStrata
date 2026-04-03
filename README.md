# CodeStrata

A static source code visualization tool that maps execution layers and data flows.

## What it does

- **Execution Layer**: Call graphs, control flow graphs, module dependency graphs
- **Data Layer**: Data flow visualization, variable lifecycle, I/O path tracing
- **Stress Testing**: Input-based performance profiling with visual heatmap overlay

## Supported Languages

- Python
- JavaScript / TypeScript
- Go

## Architecture

See [wiki/code-visualizer-v1.0.md](../wiki/code-visualizer-v1.0.md) for full design documentation.

## Quick Start

> Coming soon

## Tech Stack

- **Backend**: Python FastAPI + tree-sitter + Neo4j
- **Frontend**: React 18 + TypeScript + Cytoscape.js
- **Storage**: Neo4j + Redis + InfluxDB

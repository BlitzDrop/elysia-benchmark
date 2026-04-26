# Performance Benchmark: ElysiaJS vs. Express

This repository contains a simple performance comparison between ElysiaJS (running on Bun) and Express (running on Node.js). The goal is to measure the throughput and efficiency of a modern runtime and framework compared to the industry standard.

## Prerequisites

To run these benchmarks, you need to have the following tools installed on your system:

* Node.js (v20 or higher recommended)
* Bun (latest version)
* oha (HTTP benchmarking tool)

## Installation

Before running the servers, you must install the necessary dependencies for both environments.

1. Install Express for the Node.js server:
   npm install express

2. Install Elysia for the Bun server:
   bun add elysia

## Project Structure

* server-express.js: A standard Express server running on Node.js (Port 3000).
* server-elysia.ts: A modern Elysia server running on Bun (Port 3001).

## How to Run the Benchmark

### 1. Start the Servers

Open two separate terminal windows and run each server:

Terminal 1 (Express):
node server-express.js

Terminal 2 (Elysia):
bun run server-elysia.ts

### 2. Execute the Test

Once both servers are up and running, use the "oha" tool to simulate traffic. The following commands will simulate 100 concurrent users for a duration of 10 seconds.

Run test for Express:
oha -z 10s -c 100 http://localhost:3000

Run test for Elysia:
oha -z 10s -c 100 http://localhost:3001

## Expected Results

While results may vary depending on your hardware, you should observe a significant difference in:

* Requests per second (RPS): Elysia/Bun typically handles a much higher volume of requests.
* Latency: The response time for the Bun-based server is generally lower.
* Resource Consumption: Bun is optimized for lower memory usage under high load.
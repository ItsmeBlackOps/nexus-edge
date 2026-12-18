# Feasibility review

The first engineering decision is whether one traffic engine can support the required workloads. All items below are open. See [section 13 of the proposal](Nexus_Edge_Technical_PRD.pdf) for the complete Stage 0 scope.

| Question | Evidence needed |
| --- | --- |
| Which features require custom work? | A versioned comparison of required behavior across existing projects, identifying native support, adapters, gaps and proposed exclusions. |
| Which engine fits? | Compare pinned Envoy and Pingora builds under identical conditions. Record protocol coverage, latency percentiles, throughput, error rates, CPU and memory. Include HTTP/1.1, HTTP/2, HTTP/3, gRPC, WebSocket, TCP and UDP. |
| Can a node recover? | Record the route served before, during and after an agent restart and a rejected update. Verify the revision with a live request alongside control-plane acknowledgments. |
| Can integrations preserve access controls? | Document test cases for static files, FastCGI, certificate challenges, WAF and cache behavior. Include a protected response that must never be served to another user. |
| What can be redistributed? | For every proposed dependency record its exact version, source, license, notices, transitive dependencies and planned distribution method. |

## A first review case

Imagine two nodes serving revision A. One accepts revision B and the second rejects it. What should the operator see, and what should clients receive during recovery?

A useful review includes a timeline, observable responses from each node and a proposed rollback criterion. Label expected behavior separately from observed results. A diagram or a short table is enough to start.

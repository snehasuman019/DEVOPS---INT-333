# Puppet Architecture – Unit I

## Overview

Puppet uses an agent-server architecture in its common centralized deployment model. The server compiles a catalog for a node, and the agent applies that catalog locally.

## Main components

- **Puppet Server / Master:** Receives agent requests and compiles catalogs.
- **Puppet Agent / Client:** Runs on each managed node, collects facts, requests a catalog, and applies it.
- **Manifest:** Puppet code used to declare resources and desired states.
- **Catalog:** The compiled set of resources and relationships that describes the desired state for a particular node.
- **Facter:** Collects facts about the node for use during catalog compilation.
- **Certificate Authority:** Supports certificate signing and trusted agent-server communication.
- **Templates and files:** Supply static or dynamically rendered configuration content.

## Workflow

1. An administrator writes and maintains manifests on the server-side environment.
2. An agent starts a configuration run.
3. Facter gathers facts from the managed node.
4. The agent authenticates to the Puppet Server using certificate-based trust.
5. The agent sends facts and requests a catalog.
6. The server compiles a node-specific catalog.
7. The server returns the catalog.
8. The agent applies the catalog locally.
9. The agent reports the run status.

## Diagram

```text
Administrator
     |
     v
Manifests / Modules / Data
     |
     v
+-------------------------+
|      Puppet Server      |
| Catalog compilation     |
| Certificate services    |
+-------------------------+
     ^               ^
     |               |
 Catalog request   Catalog request
 + facts           + facts
     |               |
+-----------+   +-----------+
| Agent A   |   | Agent B   |
| Facter    |   | Facter    |
+-----------+   +-----------+
     |               |
 Apply catalog   Apply catalog
     |               |
 Managed host   Managed host
```

## Certificate trust (high level)

- A new agent requests a certificate.
- The CA records a pending certificate signing request.
- An administrator verifies the node identity and approves the request according to lab policy.
- The signed certificate is used for trusted communication.

## Important distinction

The Puppet Server compiles and serves catalogs; the agent applies the catalog on the managed machine. The agent is responsible for enforcing the resources described in its catalog.

## Revision questions

1. What is the purpose of the Puppet Server?
2. What work is performed by the Puppet Agent?
3. Why does the agent send facts to the server?
4. What is a catalog?
5. Why is certificate signing part of the agent-server setup?

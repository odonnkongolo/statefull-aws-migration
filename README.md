# ☁️ AWS Application Migration (MGN): Enterprise Windows Lift & Shift

## 📌 Overview

This project documents the live, **48-hour Proof of Concept (PoC)** migration of a stateful, on-premise Windows Server into the AWS Cloud using the **AWS Application Migration Service (MGN)**.

The workload is an **Enterprise Video Management System** (Exacq Enterprise Manager) backed by a **PostgreSQL** database, actively managing **4 physical NVR (Network Video Recorder)** appliances located in an external office environment.

> **Objective:** Validate that a legacy Windows workload can be lifted and shifted to AWS with zero data loss, while maintaining secure, real-time connectivity to on-premise edge devices — without relying on expensive, legacy AWS Site-to-Site IPsec VPN gateways.

---

## 🏗️ Architecture Stack

| Component | Details |
|---|---|
| **Cloud Provider** | AWS (Target Region) |
| **Compute** | `t3.large` (8GB RAM, 2 vCPU) — Required for Windows Server & Postgres caching |
| **Migration Tool** | AWS Application Migration Service (MGN) / Block-Level Replication |
| **Operating System** | Windows Server |
| **Database** | PostgreSQL (Locally Hosted on VM) |
| **Networking Strategy** | Tailscale Mesh VPN (WireGuard) |

---

## ⚙️ The SRE Networking Strategy: Tailscale over IPsec

Traditional enterprise migrations require heavy network engineering — Virtual Private Gateways, Customer Gateways, BGP routing — to allow the newly migrated cloud server to communicate back to physical on-premise hardware.

To bypass this legacy bottleneck, this architecture leverages **Tailscale** as an overlay mesh network:

1. The on-premise Windows VM is injected into the Tailscale mesh.
2. The AWS MGN agent performs a **continuous, block-level sync** of the entire `C:` drive to AWS.
3. Upon the final **Cutover launch**, the AWS Windows instance boots up, the Tailscale daemon initializes automatically as a Windows Service, and the server seamlessly rejoins the mesh network.
4. The cloud server instantly regains **line-of-sight to the 4 local NVR edge devices** via WireGuard tunnels, completely bypassing AWS inbound security group restrictions and NAT traversal issues.

---

## 🚀 Migration Runbook (Execution Phases)

- [ ] **Agent Provisioning** — Generate restricted AWS IAM credentials for the MGN replication agent.
- [ ] **Initial Sync** — Install the agent on the source Windows VM and initiate the block-level volume sync.
- [ ] **Test Instance Launch** — Provision an isolated test instance in the target AWS subnet to verify the Windows boot sequence and Postgres integrity.
- [ ] **Tailscale Validation** — Verify the test instance successfully authenticates to the control plane and establishes a direct tunnel to the local NVRs.
- [ ] **The Cutover** — Finalize state replication, shut down the on-premise source server, and promote the AWS instance to production.
- [ ] **FinOps Teardown** — Terminate all AWS resources post-validation to enforce a strict **Zero-Cost / PoC** cloud lifecycle.
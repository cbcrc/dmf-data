<!--
SPDX-FileCopyrightText: 2026 CBC/Radio-Canada
SPDX-License-Identifier: CC-BY-4.0
-->

# Network and transport

Studies of moving media between hosts: RDMA, MXL fabrics, network cards, ST 2110, and time synchronisation (PTP).

- [Moving MXL video between servers over RDMA](2026-10-rdma-grain-transit/) (September-November 2026): a 1080p
  grain crosses to another server in about 0.7 ms over RDMA (Verbs), far steadier than TCP and, with the CPU
  governor set to `performance`, twice as fast (five times on an untuned server), with no loss on either.

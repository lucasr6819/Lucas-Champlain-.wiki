# Lab 7-1 - Planetary Pharmaceuticals VLSM

## Objective:
To redesign the IP subnet scheme using Variable Length Subnet Masking (VLSM) to efficiently allocate subnets based on the number of hosts required in each division of Planetary Pharmaceuticals.

## Background:
Planetary Pharmaceuticals Corporation (PPC) utilizes the private Class B space of 172.16.0.0/16. Currently, all hosts are on the same network, ## causing network performance issues. The goal is to allocate subnets appropriately using VLSM to optimize IP address utilization.

## Mumbai Divisions:

Manufacturing requires 612 hosts
Engineering requires 31 hosts
North American Divisions:

Sales, the largest division, requires 1200 hosts
HR needs 10 hosts
Accounting requires space for 24 hosts (including gateways)
Class Activity:
Complete the following table, reviewing lecture slides and charts:
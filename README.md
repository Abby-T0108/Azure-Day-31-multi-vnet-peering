# Azure-Day-31-multi-vnet-peering

Project Overview

This project demonstrates the design and deployment of an enterprise-grade multi-network architecture in Azure using Virtual Network Peering.
It connects isolated development and production environments with secure, low-latency communication while maintaining proper segmentation and scalability.

Architecture Implemented
1. Development VNet – 192.168.0.0/16
2. Subnets: DevWebTier (192.168.1.0/24), DevDatabaseTier (192.168.2.0/24)
3. Production VNet – 172.16.0.0/16
4. Subnets: ProdWebTier (172.16.1.0/24), ProdDatabaseTier (172.16.2.0/24)
5. VNet Peering – Bidirectional (Dev-to-Prod, Prod-to-Dev) with system-managed routing
6. Security – NSGs applied per subnet with deny-by-default rules

Security & Connectivity Outcomes
1. Development and production remain isolated but securely connected via peering
2. Non-overlapping address spaces avoid routing conflicts
3. Low-latency, high-bandwidth communication between VNets
4. NSG rules validated for least-privilege access
5. Connectivity confirmed using Azure Network Watcher diagnostics

Skills Demonstrated
1. Multi-VNet architecture design and IP planning
2. Azure VNet peering configuration and validation
3. Subnet segmentation and NSG policy enforcement
4. Cross-environment connectivity testing
5. Enterprise cloud networking design patterns

Learning Outcomes
1. Advanced from single-VNet setups to multi-environment architectures
2. Gained hands-on experience with Azure Network Watcher diagnostics
3. Validated enterprise network scalability and segmentation strategies

Project Status
* Day: 31 of 100 Days of Cloud Deployment
* Status: Complete



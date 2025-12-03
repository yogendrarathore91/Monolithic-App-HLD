# Monolithic-App-HLD

Monolithic Application – High Level Design (Azure)
Architecture Overview

This architecture represents a monolithic application deployed on Microsoft Azure.
The application is accessed by external users through secure network entry points and hosted on virtual machines inside an Azure Virtual Network. All components are grouped inside a single Resource Group within a Subscription and Management Group for governance and control.

Traffic Flow

User (Internet)
End users access the application via browser or client devices over HTTPS.

Azure Firewall
The first security boundary. Only approved inbound traffic is allowed forward.

Azure Application Gateway (WAF Enabled)
Provides SSL termination, routing, and basic web vulnerability filtering (WAF).
Routes valid traffic to application VMs inside the Virtual Network.

Virtual Network (VNet)
Contains application workloads and ensures secure internal communication.

Frontend Subnet (Virtual Machines)
Hosts the first layer of the monolithic application—UI/Web components.
Multiple VMs provide availability and request distribution.

Backend Subnet (Virtual Machines)
Hosts business logic and application processing components of the same monolith.
Communicates internally with frontend servers and the database.

Azure SQL Database
Central database storing all application data.
Only backend subnet is allowed access.

Monitoring

Application Insights → Performance, telemetry, request tracking

Log Analytics Workspace → Centralized logging and diagnostics

Resource Governance
Layer	Component
Management	Management Group
Subscription Control	Subscription
Logical Workload Container	Resource Group

All resources (VNet, VMs, SQL, Monitoring, App Gateway, Firewall) exist inside the same Resource Group.

Security Layers
Security Control	Purpose
Firewall	Internet boundary control
Application Gateway WAF	Layer 7 threat protection, SSL termination
NSG	Subnet and VM-level inbound/outbound rules
Private IP Communication	No direct exposure of compute resources
Key Characteristics
Feature	Description
Architecture Type	Monolithic
Compute	Azure Virtual Machines
Availability	Multiple VMs in each tier
DB	Azure SQL managed database
Observability	Log Analytics + App Insights
Internet Entry	Firewall → Application Gateway → VM
Benefit	Simple deployment & centralized maintenance
Use Case

Suitable for small to medium applications with:

Unified code base & single deployment lifecycle

Moderate scaling needs

Controlled security perimeters

Traditional enterprise architecture

✨ Summary

![Monolithic-app-Hld](https://github.com/user-attachments/assets/4264ac67-bdba-4ed6-a8ab-5dad13a23429)


Users access the application securely through Firewall → Application Gateway, which forwards requests to VMs inside Frontend & Backend subnets in a Virtual Network.
Application data is stored in Azure SQL, and performance & logs are captured using Application Insights and Log Analytics. All resources are centrally managed via Management Group, Subscription, and Resource Group structure.

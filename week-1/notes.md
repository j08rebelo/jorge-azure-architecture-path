# Week 1 — Azure Fundamentals & First VM

## What I did
- Watched John Savill AZ-104 Study Cram (first 2 hours)
- Created Azure Free Account
- Deployed first Resource Group: rg-learning-week1
- Deployed first VM: vm-learning-week1 (Ubuntu 24.04, B2s v2, West Europe)

## What I learned
- Deploying one VM automatically creates 6 resources:
  VNet, Subnet, NIC, Public IP, NSG, and Disk
- To delete cleanly, delete the Resource Group — not just the VM
- B1s was not available in most regions for free trial accounts
- SSH port is open by default — not recommended for production

## Questions I still have
- How do NSG rules work in detail?
- What is the difference between Public IP static vs dynamic?

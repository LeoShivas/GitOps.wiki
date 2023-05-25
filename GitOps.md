# Introduction
The aim of this project is to build from nothing a production-like Kubernetes cluster on a unique machine, in a full GitOps way.

In real life, Kubernetes clusters are not on a unique machine. So, this project is more for training, experimenting, sharing, rather than really hosting critical applications.

# Let'go !
## Build
Here are the ordered pages to follow for building the infrastructure :
1. Order an OVH dedicated server
2. Create the different needed SSH keys
3. [[Set the GitHub secrets and environment variables|Set GitHub secrets and environment variables]]
4. Install the OVH dedicated server
5. Create the Ansible user on the OVH dedicated server
6. Create the Proxmox admin user on the OVH dedicated server
7. Create the Terraform Proxmox user
8. Create the pfSense VM template
9. Deploy the pfSense VM
10. Configure pfSense
11. Create the Rocky Linux VM template

## Run
Here are the different pages to follow for operating the solution :
* Deploy a Rocky Linux VM
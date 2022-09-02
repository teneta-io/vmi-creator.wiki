# Virtual Machine Image creator
This service provides an opportunity to create customized Virtual Machine Images from base images, such as [Ubuntu Cloud Images](https://cloud-images.ubuntu.com)

## Mission
Provide a simple way to create Virtual Machine Images, that can be used on TENETA

## Goal
Solution with a Web Interface that provides an opportunity to choose the base cloud image, add a Cloud-Init script, and get the resulting Image

***

The simplest setup:
1. Take the base cloud Ubuntu LTS image, create a Virtual Machine (VM) from it
2. Deploy [Health Checker](https://github.com/teneta-io/healthchecker) service inside the VM
3. Install additional software via Cloud-Init scripts
4. Prepare Operation System to take the Image from the VM
5. Shut down VM and create an image
6. Put the image to the [IPFS](https://ipfs.tech). This step can be simplified with web3.storage solution
7. Provide IPFS-CID to the user

The IPFS-CID is needed for the [Decentralized Cloud Consumer](https://github.com/teneta-io/dcc) to create the tasks.
The IPFS-CID will be used to download Virtual Machine Image by [Decentralized Cloud Provider](https://github.com/teneta-io/dcp) and run the Virtual Machine from it
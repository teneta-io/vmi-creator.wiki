# This repository provides an opportunity to create customized Virtual Machine Images from base images, such as [Ubuntu Cloud Images](https://cloud-images.ubuntu.com)

The simplest setup:
1. Take the base cloud Ubuntu LTS image, create a Virtual Machine (VM) from it 
2. Install additional software via Cloud-Init scripts
3. Prepare Operation System to take the Image from the VM
4. Shut down VM and create an image
5. Put the image to the [IPFS](https://ipfs.tech). This step can be simplified with web3.storage solution
6. Provide IPFS resource ID to the user
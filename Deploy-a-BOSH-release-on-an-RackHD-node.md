Prerequisites

First, follow the instructions for making a RackHD CPI release.

To complete deployment, your workstation (the computer that you created the RackHD release on) needs network access to two machines: an available RackHD node, onto which the BOSH director will be deployed, and the RackHD server.

To configure your network, follow the instructions in the RackHD documentation.

If you have configured a physical network for deployment, follow the steps in the Deploy to a physical environment section. If you want to deploy to a virtual network, follow the steps in the Deploy to a virtual environment section.

Deploy to a physical environment

Download BOSH release tarball

From the BOSH website, download a BOSH release tarball and a stemcell tarball that are compatible with your environment. (We've been testing against BOSH 219 and the OpenStack KVM stemcell.)

Generate a public/private key pair

To access the machines that BOSH provisions for you via ssh, you will need to generate a valid public/private key pair.

Generate a key pair using ssh-keygen.

$ ssh-keygen -f director-ssh-key
After prompting you for a passphrase, the command creates a public key, director-ssh-key.pub, and a matching private key, director-ssh-key, in your current directory. Later, if you want to log into provisioned machines on your network, you can specify the key explicitly with ssh -i /path/to/director-ssh-key ..., or you can configure a tool like ssh-agent to manage your keys for you.
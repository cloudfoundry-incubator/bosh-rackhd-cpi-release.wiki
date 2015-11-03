### Prerequisites
First, follow the instructions for [making an OnRack CPI release](Make an OnRack CPI Release).

If you want to deploy to a physical environment, follow the steps in the [Deploy to a physical environment](#physical) section.

If you want to deploy to a virtual environment, follow the steps in the [Deploy to a virtual environment](#virtual) section.


### Deploy to a physical environment<a name="physical"></a>
#### Configure your network
Your workstation (the computer that you created the OnRack release on) needs network access to two machines for the following steps: an available node, onto which the BOSH director will be deployed, and the OnRack server.

To configure your network, follow the instructions in the [RackHD documentation](http://rackhd.readthedocs.org/en/latest/index.html).

#### Create manifest
In your project's root directory, make a directory called ```manifests```.
    $ cd /path/to/bosh-onrack-cpi-release 
    $ mkdir -p manifests

#### Deploy from manifest
Use ```bosh-init``` to deploy the director to a physical environment.
    
    $ bosh-init deploy manifests/director.yml

### Deploy to a virtual environment<a name="virtual"></a>
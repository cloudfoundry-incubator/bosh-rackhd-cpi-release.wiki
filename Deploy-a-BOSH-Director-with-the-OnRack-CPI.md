### Prerequisites
First, follow the instructions for [making an OnRack CPI release](Make an OnRack CPI Release).

In your project's root directory, make a folder called ```director```.
    $ cd /path/to/bosh-onrack-cpi-release 
    $ mkdir -p director

If you want to deploy to a physical environment, follow the steps in the [Deploy to a physical environment](#physical) section.

If you want to deploy to a virtual environment, follow the steps in the [Deploy to a virtual environment](#virtual) section.


### Deploy to a physical environment<a name="physical"></a>
#### Create manifest

Make a direc
#### Deploy from manifest
Use ```bosh-init``` to deploy the director to a physical environment.
    
    $ bosh-init deploy director

### Deploy to a virtual environment<a name="virtual"></a>
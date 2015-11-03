### Prerequisites
First, follow the instructions for [making an OnRack CPI release](Make an OnRack CPI Release).

### Deploy to a physical environment
Use ```bosh-init``` to deploy the director to a physical environment.

    $ cd /path/to/bosh-onrack-cpi-release
    $ bosh-init deploy director

### Deploy to a virtual environment
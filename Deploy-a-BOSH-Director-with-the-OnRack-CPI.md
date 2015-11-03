### Prerequisites
First, follow the instructions for [making an OnRack CPI release](Make an OnRack CPI Release).

To complete deployment, your workstation (the computer that you created the OnRack release on) needs network access to two machines: an available OnRack node, onto which the BOSH director will be deployed, and the OnRack server.

To configure your network, follow the instructions in the [RackHD documentation](http://rackhd.readthedocs.org/en/latest/index.html).

If you have configured a physical network for deployment, follow the steps in the [Deploy to a physical environment](#physical) section. If you want to deploy to a virtual network, follow the steps in the [Deploy to a virtual environment](#virtual) section.

### Deploy to a physical environment<a name="physical"></a>
#### Download BOSH release tarball
From the [BOSH website](http://bosh.io/), download a BOSH release tarball and a stemcell tarball that are compatible with your environment. (We've been testing against BOSH 219 and the OpenStack KVM stemcell.)

#### Generate a public/private key pair
To access the machines that BOSH provisions for you via `ssh`, you will need to generate a valid public/private key pair.

Generate a key pair using `ssh-keygen`.

    $ ssh-keygen -f director-ssh-key

After prompting you for a passphrase, the command creates a public key, `director-ssh-key.pub`, and a matching private key, `director-ssh-key`, in your current directory. Later, if you want to log into provisioned machines on your network, you can specify the key explicitly with `ssh -i /path/to/director-ssh-key ...`, or you can configure a tool like `ssh-agent` to manage your keys for you.

#### Create manifest
In your project's root directory, copy the file `director.yml.template` to a new file called `director.yml`.

    $ cd /path/to/bosh-onrack-cpi-release/manifests
    $ cp director.yml.template director.yml

Open the file in a text editor, and add information about your system to the incomplete lines in the file:
* Change line 1 to something else
* Change line 3 to something else
* Change line 6 to your OnRack CPI release name, e.g. `onrack-cpi`
* Change line 7 to the path to your OnRack CPI release tarball.
* Change line 8 to the path of your BOSH release tarball.
* Change line 16 to the range of IPs on your network, e.g. `xxx.xxx.xxx.xxx/xx`
* Change line 17 to the gateway IP of your network
* Change line 18 to the director IP

#### Deploy from manifest
Use `bosh-init` to deploy the director to a physical environment.
    
    $ bosh-init deploy manifests/director.yml

### Deploy to a virtual environment<a name="virtual"></a>
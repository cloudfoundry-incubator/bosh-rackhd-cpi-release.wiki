## Prerequisites

First, follow the instructions for making a [RackHD CPI release](https://github.com/EMC-CMD/bosh-rackhd-cpi-release/wiki/Make%20an%20RackHD%20CPI%20Release).

Then, follow the instructions for deploying a [BOSH Director](https://github.com/EMC-CMD/bosh-rackhd-cpi-release/wiki/Deploy%20a%20BOSH%20Director%20with%20the%20RackHD%20CPI).

## Deploy to a physical environment

### Download release tarball

From the BOSH website, download a BOSH release tarball and a stemcell tarball that are compatible with your environment. (We're using [redis](https://bosh.io/releases/github.com/cloudfoundry-community/redis-boshrelease?all=1) as our release and the OpenStack KVM stemcell.)

### Generate a public/private key pair

To access the machines that BOSH provisions for you via ssh, you will need to generate a valid public/private key pair.

### Generate a key pair using ssh-keygen.

$ ssh-keygen -f director-ssh-key
After prompting you for a passphrase, the command creates a public key, director-ssh-key.pub, and a matching private key, director-ssh-key, in your current directory. Later, if you want to log into provisioned machines on your network, you can specify the key explicitly with ssh -i /path/to/director-ssh-key ..., or you can configure a tool like ssh-agent to manage your keys for you.

#### Create manifest
In your project's root directory, copy the file `director.yml.template` to a new file called `director.yml`.

    $ cd /path/to/bosh-rackhd-cpi-release/manifests
    $ cp director.yml.template director.yml

Open the file in a text editor, and add information about your system to the incomplete lines in the file:
* On line 1, specify something else
* On line 3, specify something else
* On line 6, specify your RackHD CPI release name, e.g. `rackhd-cpi`
* On line 7, specify the path to your RackHD CPI release tarball.
* On line 8, specify the path of your BOSH release tarball.
* On line 16, specify the range of IPs on your network, e.g. `xxx.xxx.xxx.xxx/xx`
* On line 17, specify the gateway IP of your network
* On line 18, specify the director IP.
* On line 24, specify your base64-encoded public key, i.e., the output of the command `base64 director-ssh-key.pub`.
* On line 26, specify the path to your stemcell tarball.
* On line 84, specify the IP address of your RackHD server.
* On line 86, specify a URL of the form: `nats://nats:nats-password@${RACKHD_SERVER_IP}:4222`, where `${RACKHD_SERVER_IP}` is the IP address of your RackHD server.
* On line 90, specify a URL of the form: `http://${DIRECTOR_IP}:25250`, where `${DIRECTOR_IP}` is the IP address of your director.
* On line 96, specify a URL of the form: `https://mbus:Pbc7ssdfh8w2@${DIRECTOR_IP}:6868`, where `${DIRECTOR_IP}` is the IP address of your director.
* On line 100, specify the IP address of your RackHD server.

#### Upload the stemcell

    $ bosh upload stemcell ~/Downloads/bosh-stemcell-2131-vsphere-esxi-centos.tgz

#### Upload the release

    $ bosh upload release ~/Downloads/redis-bosh-release.tgz

#### Add the deployment manifest

    $ bosh deployment manifests/redis-job.yml

#### Deploy from manifest
Use `bosh-init` to deploy the director to a physical environment.
    
    $ bosh-init deploy manifests/director.yml
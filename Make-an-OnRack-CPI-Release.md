### Set up the BOSH CLI
Follow the instructions in the BOSH documentation for [setting up the BOSH CLI.](https://bosh.io/docs/bosh-cli.html)

### Download the OnRack CPI
In a terminal window, clone the Git repository for the OnRack CPI:

    git clone https://github.com/EMC-CMD/bosh-onrack-cpi-release.git


### Add your credentials to the project configuration
In the ```config``` subdirectory, add a file called ```private.yml``` that contains credentials for your blobstore.

    cp /path/to/your/private.yml ./bosh-onrack-cpi-release/config/

### Make a release
From the project's root directory, use ```bosh create``` to create the release:

    cd ./bosh-onrack-cpi-release
    bosh create release --force --with-tarball

A release tarball named ```{release-name}-{release-version}.tgz``` appears in the project's root directory.

If you are creating a release for the first time, you will be prompted for the ```{release-name}``` during execution. For example, if you enter ```onrack-cpi``` as the release name, the corresponding release tarball is named ```onrack-cpi-0+dev.1.tgz```. The ```{release-version}``` string will increment automatically for subsequent builds.
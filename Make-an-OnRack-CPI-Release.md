### Set up the BOSH CLI
Follow the instructions in the BOSH documentation for [setting up the BOSH CLI.](https://bosh.io/docs/bosh-cli.html)

### Download the OnRack CPI
In a terminal, navigate to your desired project root, and clone the Git repository:

    git clone https://github.com/EMC-CMD/bosh-onrack-cpi-release.git

### Make a release
Change directories into the project root directory, and use ```bosh create``` to create the release:

    cd ./bosh-onrack-cpi-release
    bosh create release --force --with-tarball

A release named ```onrack-cpi-0+dev.{n}.tgz```, where ```{n}``` is the release version, appears in your project's root directory. For example, If you are creating a release for the first time, the file is named ```onrack-cpi-0+dev.1.tgz```.
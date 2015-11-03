### Set up the BOSH CLI
Follow the instructions in the BOSH documentation for [setting up the BOSH CLI.](https://bosh.io/docs/bosh-cli.html)

### Download the OnRack CPI
Open a terminal, navigate to your desired project root, and clone the Git repository:

    cd path/to/project/root/
    git clone https://github.com/EMC-CMD/bosh-onrack-cpi-release.git

### Make a release
Execute the following command to create the release.

    bosh create release --force --with-tarball

If you are creating a release for the first time, the file ```cool.file``` appears in your current directory.
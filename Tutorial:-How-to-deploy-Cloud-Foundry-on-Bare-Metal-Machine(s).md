### How to deploy Cloud Foundry on Bare-Metal Machine(s)
Deploying Cloud Foundry on Bare-Metal Machine(s) require 3 steps:

1. Set up RackHD

2. Set up Bosh Director with RackHD CPI

3. Deploying Cloud Foundry

In this tutorial, we will do the example with vSphere, but the same steps can be applied with other IaaS or Bare-Metal environment. Let's begin!

### Setting up RackHD
The first step is to set up [RackHD](https://github.com/rackhd), an open source solution that manage your Bare-Metal environment. Please reference the [RackHD documentation](http://rackhd.readthedocs.org/) if you would like to learn more about RackHD. 

In a nutshell, RackHD provides DHCP service and picks up iPXE boot signal from Bare-Metal machines. Once RackHD receives signal from machines, a new entry will be added to the RackHD database. RackHD will then be able to fully control the machines through IPMI and AMT. (See diagram 1)





### Further Reading
For more information on how to set up RackHD: 

### Questions
There is a slack channel. 
Slack Organization: cloudfoundry.slack.com 
Slack Channel: #bosh-rackhd-cpi
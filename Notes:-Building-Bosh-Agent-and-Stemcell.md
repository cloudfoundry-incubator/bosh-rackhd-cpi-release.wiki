###To Build stemcells, follow instructions found here: 
```
https://github.com/cloudfoundry/bosh/blob/master/bosh-stemcell/README.md
```

###To Compile Agent:
1. Go into the bosh-agent directory
```
~/workspace/bosh/go/src/github.com/cloudfoundry/bosh-agent
```
2. Get vagrant running
```
vagrant up --provider=virtualbox
```

3. After vagrant is up, the agent should already be compiled. Copy agent back to local machine:
```
scp vagrant@192.168.50.4:/var/vcap/bosh/bin/bosh-agent ~/
```





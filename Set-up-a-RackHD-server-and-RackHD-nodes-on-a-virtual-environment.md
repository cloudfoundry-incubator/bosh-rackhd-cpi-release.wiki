### Prerequisites

1. Install VSphere and VCenter
2. Download the VMWare Client plug-in
3. Downlaod the images for HW simulation (nodes) and RackHD server

### Add private network

ESXi host -> Manage -> Networking -> Add Networking
* Virtual Machine Port Group
* Make new switch
* Give it a cool name ("RackHD Network")

This network should not be connected to any physical network adapter and should be completely isolated, used only by the RackHD server and the nodes.

After the switch is created, edit the settings of the switch. In the Security tab, enable "Promiscuous mode." If this mode is not enabled, the RackHD server would not be able to detect nodes.

### Check public network

Should already be there. The default name of the public network created by vSphere is "VM Network."

### Deploy a RackHD Server image

From the server OVA Template.

#### Change the machine name

Open a console on the server. Run these commands to change the machine name to `stack11-ora`:
```
sudo /opt/onrack/bin/onrack-hostname stack11-ora
sudo reboot
```

#### Enable RackHD API

* Go to `https://${IP_OF_RACKHD_SERVER}/rest/v1/api.html`
* Under `POST /__Internal__/MonorailAccess/{value}`, type `Enable` and click "Try it out!"
* Under `GET /__Internal__/MonorailAccess`, press "Try it out!" to confirm the Response Body is `"enable"`.

### Create nodes

From the node OVA template, create as many nodes as you need.

For each node:
  * Connect the private network.
  * Enable HW Virtualization. (node -> Manage -> Settings -> Edit -> CPU -> Expose HW Virtualization)
  * Double-check that it has 4 CPUs.

### Final checks

Wait for the nodes to register themselves. You can use `watch` on the API:
```
watch 'curl http://${RACKHD_API_URI}:8080/api/1.1/nodes'
```

### Troubleshooting

#### Nested VM is not running in the node

Confirm that the node:
* Has 4 CPUs and nested HW virtualization enabled (required for the nested VM)
* Is running the nested VM process `qemu` (try something like `ps | grep qemu`)

#### Nodes aren't automatically registering themselves

In addition to checking that the nested VM isn't runnning, check that your network is running in Promiscuous Mode (i.e., accepting all connections).

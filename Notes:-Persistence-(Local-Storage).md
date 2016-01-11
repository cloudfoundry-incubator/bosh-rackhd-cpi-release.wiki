# Local Disk
Each disk is a physical hard drive or partition. BOSH / RackHD CPI will not manage partition for user. User cannot change the size of a disk. 

## Changes to CPI

### `create_vm`
VM_CID will be stored in metadata of RackHD as:

```
bosh_cpi : {
	vm_cid: "XYZ"
}
```

(RackHD CPI is already storing VM CID in RackHD. We need to modify existing behavior.)

* When looking for a node, if there is already a disk on the node, the node cannot be selected.
* If there is a `disk_cid` in the create_vm call, then the node with `disk.id` must be selected. If node with `disk.id` (`disk_locality`) cannot be found, the `create_vm` call errors out. 
* If there is no persistent disk locality passed in, select node randomly and wipe data from all disk in node by RackHD before provisioning.

### `create_disk`
`VM_CID` must be specified. 
Steps:
* Assume system disk, swap and ephemeral disk are always on /dev/sda (partitioned to sda1, sda2, and sda3)
* Look for `VM_CID` in all nodes
* If `VM_CID` cannot be found, error out. 
* If a disk is already on the VM, error out. 
* Scan all disks from RackHD in the node, if no disk with enough capacity can be found, error out. 
  - OR always assume sdb is persistent
* Use the first disk that satisfy the requirement, get the location of the disk (ie. /dev/sdb) and store that in the metadata.
* Generate GUID and add into metadata in RackHD node:

```
bosh_cpi : {
	vm_cid: "25892e17-80f6-415f-9c65-7395632f0223"
	persistent_disk: {
		disk_cid: "e33898de-6302-4756-8f0c-5f6c5218e02e"
		location: "/dev/sdb"
		attached: false
	}
}
```

### `attach_disk`
Set `bosh_cpi.persistent_disk.attached = true`

Set Agent Env with the disk location (ie. /dev/sdb). 
OR always assume sdb is disk to avoid communication with Agent

### `detach_disk`
Set `bosh_cpi.persistent_disk.attached = false`

Set Agent Env to remove persistent disk info
OR always assume sdb is disk to avoid communication with Agent

### `has_disk?`
Scan all nodes to see if a disk with the Disk CID 

### `delete_disk`
* Find by disk_id
* If not found, errors out
* If disk is still attached, error out
* Remove `bosh_cpi.persistent_disk`

### `snapshot_disk`
Not implemented error OR no op

### `delete_snapshot`
Not implemented OR no op

### `get_disks`
Scan all attached disks attached to the VM

## Assumptions
1. When create_vm is called, we pick a random node that has no disk metadata. 
2. User cannot pick which node / which disk to use. 
  - If CPI selects a node without enough capacity, it will error out at create_disk. 
3. Migration is not supported. 
  - CPI will error out when user changes the size of persistent disk.
4. System disk, swap and ephemeral disk are always on /dev/sda (partitioned to sda1, sda2, and sda3) 

## Open Question:
1. Should we assume sdb is persistent_disk when creating VM? Or should we scan for disks inside the node? 
  - If we scan, then CPI will need to talk to agent to set env on which disk to use. 
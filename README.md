# ova-to-qcow2
Convert a VMWARE .ova to .qcow2 for OpenStack Glance:
 - Tool: [`virt-v2v`](https://libguestfs.org/virt-v2v.1.html)

   
## Example
You may install some packages before according to your distro.
```bash
mkdir out/
export LIBGUESTFS_DEBUG=1 LIBGUESTFS_TRACE=1
virt-v2v -i ova <image-name>.ova -o local -os out/ -of qcow2 -on <image-name>
```
 After that copy the `out/` folder to you OpenStack machine and `ssh` into the machine:
```bash
scp -r out/ <user>@<stack-machine-ip>:/home/<user>/out
ssh <user>@<stack-machine-ip>
```
Upload the image to Glance:
```
openstack image create <image-name> \
  --disk-format qcow2 \
  --container-format bare \
  --file out/<image-name>
```
After that you can start you instance via Horizon or via CLI.

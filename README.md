# ova-to-qcow2
Convert a VMWARE .ova to .qcow2 for OpenStack Glance:
 - Tool: [`virt-v2v`](https://libguestfs.org/virt-v2v.1.html)

   
## Example virt-v2v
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
Then for some image it is necessary to enable UEFI:
```
openstack image set <image-name> --property hw_machine_type=q35
openstack image set <image-name> --property hw_firmware_type=uefi
```
After that you can start you instance via Horizon or via CLI.

## Example qemu-img
```
7z x <image-name>.iso
qemu-img convert -f vmdk -O qcow2 <image-name>.vmdk <image-name>.qcow2
```
*Maybe you need to `cd` into the extracted files, I tested that on Windows-WSL with GUI 7z*

After that you may also edit the uploaded image to use UEFI, see above.


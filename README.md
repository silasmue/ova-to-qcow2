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

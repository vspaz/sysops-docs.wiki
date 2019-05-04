## Setting up Virt manager & kemu hypervisor

```bash
sudo apt-get install virt-manager  # install virtualmanager
sudo apt-get install qemu-system  # install hypervisor
sudo cp Downloads/some_os_image.iso /var/lib/libvirt/images/  # copy os image to images folder
sudo virt-manager start virt manager  # run virt manager
```
see https://help.ubuntu.com/community/KVM/VirtManager for more detail.

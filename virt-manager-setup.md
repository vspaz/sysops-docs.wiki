## Setting up Virt manager & kemu hypervisor

install virtual manager
```bash
sudo apt-get install virt-manager
```
install hypervisor
```bash
sudo apt-get install qemu-system
```
copy os image to images folder
```bash
sudo cp Downloads/some_os_image.iso /var/lib/libvirt/images/
```
run virt manager
```
sudo virt-manager start virt manager
```

see: 
- https://help.ubuntu.com/community/KVM/VirtManager 
- https://virt-manager.org/

for more detail.
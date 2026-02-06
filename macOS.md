# macOS
yes

## VM
For VM you install a Hackintosh using OSX-KVM ([repo](https://github.com/kholia/OSX-KVM?tab=readme-ov-file)). Follow the installation instructions and format the QEMU partition you made, restart, and then install again using the prompts on boot.

Another guide is on [Tecrechard](https://techrechard.com/install-macos-big-sur-on-vmware-using-iso/) using VMWare. In case the VMX codes document goes down,
```
============================
For BOTH Intel and AMD CPUs:
============================
Change the values of these existing settings:

board-id.reflectHost = "FALSE"
ethernet0.virtualDev = "vmxnet3"

Add the following lines to the bottom of the file:

board-id = "Mac-937A206F2EE63C01"
hw.model.reflectHost = "FALSE"
hw.model = "MacBookPro15,1"
serialNumber.reflectHost = "FALSE"
serialNumber = "C01234567890"

=================
Only for AMD-CPU:
=================
Add the following lines to the bottom of the file:

smc.version = "0" 
cpuid.0.eax = "0000:0000:0000:0000:0000:0000:0000:1011" 
cpuid.0.ebx = "0111:0101:0110:1110:0110:0101:0100:0111" 
cpuid.0.ecx = "0110:1100:0110:0101:0111:0100:0110:1110" 
cpuid.0.edx = "0100:1001:0110:0101:0110:1110:0110:1001" 
cpuid.1.eax = "0000:0000:0000:0001:0000:0110:0111:0001" 
cpuid.1.ebx = "0000:0010:0000:0001:0000:1000:0000:0000" 
cpuid.1.ecx = "1000:0010:1001:1000:0010:0010:0000:0011"
cpuid.1.edx = "0000:0111:1000:1011:1111:1011:1111:1111"
smbios.reflectHost = "TRUE"

```

ISO links are on the [Internet Archive](https://archive.org/details/macos_iso?source=post_page-----bc298d880e25---------------------------------------)

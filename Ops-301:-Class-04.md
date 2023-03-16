### This topic matters as it relates to what I'm studying in this module because we use virtual machines for almost everything we do for our class. VirtualBox is our bread and butter persay, and it's a best practice to know everything we can about it along with other virtual machine settings.

#### The network mode in VirtualBox that can be used to emulate unplugging the Ethernet cable from the network is the "_Not Attached_" mode. Instead of using the Not Attached network mode, you can use any other network mode without ticking the Cable Connected checkbox.

#### The network mode that would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network is the "Bridged" mode. This is what we mainly use in most of our labs.

#### The three options of promiscuous mode are:

* Deny: In this mode, the VM is not allowed to see traffic on the network that is not meant for it. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.

* Allow VMs: In this mode, the VM is allowed to see traffic on the network that is not meant for it, but only for other VMs running on the same host. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.

* Allow All: In this mode, the VM is allowed to see all traffic on the network, even if it is not meant for it. There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.

#### Port forwarding is a process of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic to a different IP address and/or port. It's a technique used to allow external devices to connect to a specific service or port on a device inside a private network. In VirtualBox, port forwarding is used to allow external devices to connect to specific ports on a VM running on a VirtualBox host. This is done by forwarding traffic from a port on the host to a port on the VM.

##### Things I want to know more about are the various network modes in VirtualBox and what they are specifically used for (along with what people _can_ use them for).

#### **References**
Bose, M. (2019, July 16). _VirtualBox Network Settings: Complete Guide_. Nakivo. [VirtualBox Network Settings](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)
>
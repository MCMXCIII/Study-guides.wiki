## Benefits of Virtualizations
-**Power Saving**
Before virtualization, each OS needed to be on a physical machine and since every physical machine needs power having many machines would use alot of electricity and become costly. By consolidating all of the machines into one machine power can be conserved and costs for power can be reduced.

Remember that VMs are just files.

-**Hardware Consolidation**
Similar to the last topic/slide. The combination of hardware from all the physical machines would draw alot of power and make the price of power jump. This can be mitigated by using a dedicated server to virtulize the servers you would need.

-**System Management and Security**
### System Management
Managing Systems becomes much easier when using virtualization. When adding new users and making sure a machine is imaged with the software they need without installing software with cd's and waiting for downloads or installs. Just have an Imaged VM with all of the configured settings and software and start an instance of the VM.

### Security
When it comes to security using Virtulization to do away with malware by simpley shutting down your VM and starting up a clean version of the VM image.


**Research**
Can also be used to replicate a problem faced in many different operating system.

## Implementing Virtualization
**Meet The HyperVisior**
Implemented with a host machine and a hyper-visor. A hyper visior is software that allows the system to use virtualization. Windows has it's own specialized version of a hypervisior designed for windows. Other types of hypervisors include Vmware,VirtualBox and Virt.

**Emulation versus Virtulization**
Virtualization takes the hardware of the host system and gives some of the resources to a virtual machine. So if you have an intel machine a hypervisor creates a machine exactly like the host and it cannot act like any other type of device. Emulation is very different from virtualization. An emulator is software or hardware that converts  the commands  to and from the host machine into an entirely different platform like using an Game Boy Advanced emulator to play Pokemon.

**Client Side Virtulization**
Client side virtulization is running a virtual machine from a local machine(we did this in class)
and we use this currently to use our VMs in class.

**Hardware Support**
Hardware Support is hardware required to support virtulization.

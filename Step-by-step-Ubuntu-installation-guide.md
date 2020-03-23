This is a step-by-step complete project installation guide on an Ubuntu 18.04 virtual machine, including almost everything. The inherent assumption here is that you basically know how to install and operate programs. Also, you have 64-bit hardware. (32 bit worked and probably still works. It's just not being tested anymore.)

# Prerequisites
## Virtual Machine Driver
I use Oracle's VirtualBox, downloadable from https://www.virtualbox.org/wiki/Downloads 

Since my primary machine is Windows based, I use the "Windows Host" version. For whichever version you choose, you will also need the "Virtual Box Extension Kit", available on the same page. This is the same download page you'll use for updates.

Install the virtual box before the extension kit. Install the extension kit after VirtualBox itself.

## Virtual Machine setup
Start the VirtualBox application. Use Machine/new to create the Ubuntu Virtual Machine.
* Name: Ubuntu (or whatever else you like)
* Machine Folder: (defaulted)
* Type: Linux
* Version: Ubuntu (64-bit)

* Memory size: 4MB (Less, if you're tight on memory)
* Create a virtual hard disk now
* VDI (VirtualBox disk image)
  * This works well enough and reduces the actual disk image size
* SELECT: Dynamically allocated
* Size: 32 GB
  * SELECT: Create

Update these Machine/settings to configure your machine:

* General/Basic
  * Name: Ubuntu, or your choice
  * Type: Linux
  * Version: Ubuntu (64-bit)

* System/Motherboard
  * Base memory: 4096 MB
  * Boot order: Hard Disk, Optical

* System/Processor
  * Processors: 4
  * Execution cap: 100%
  * Extended features: UNchecked

* System/Acceleration (Defaulted)
  * Paravirtualization Interface: Default
  * Hardware Virtualization: CHECK Enable Nested Paging

* Display/Screen
  * Video Memory: 32 MB
  * Monitor count: 1
  * (Defaults for all other Display settings)
    * Graphics Controller: VMSVGA
      * I have VboxVGA selected on all my other current virtual machines. I might have changed this trying to fix a full-screen issue, or might have caused my full-screen issue by changing this setting. Use the VMSVGA default for now.
* Storage (set during machine creation)
* Audio (use defaults)
* Network/Adapter1
  * CHECK Enable Network Adapter
  * Attached to: Bridged Adapter
  * (All else defaulted)

* Serial Ports (Defaulted, NONE)
* USB (You can leave this defaulted)
  * CHECK USB 3.0 (xHCI) Controller
* Shared Folders (Defaulted, NONE)
* User Interface (Defaulted)




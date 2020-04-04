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

## Ubuntu installation
Download the ISO installation image from: https://ubuntu.com/download/desktop

Use the latest LTS (Long Term Support) image. Currently this is version 18.04.4, but I've already downloaded the 18.04.2 image and am going to use that. This shouldn't matter much, but be aware. In any case, Ubuntu could release 18.04.5 tomorrow and it would be impossible to keep all the documentation 100% up to date.

This is a 1.9G download to "ubuntu-18.04.2-desktop-amd64.iso". Keep it in a safe place in case you need to use it again.

Load the ISO image onto your virtual DVD player.
* From the VirtualBox manager, select Settings/Storage. 
* Click on the blue CD icon on the right side of the screen, to the right of "IDE Secondary Master" selector.
  * Select "Choose a Disk File"
  * Select "ubuntu-18.04.2-desktop-amd64.iso", locating it if necessary.
* Close the Settings window. You're ready to begin installation.
* Click "Start" to start the virtual machine. It should boot from the installation disk.
* When the Welcome screen appears, select "Install Ubuntu"
* Select keyboard layout (I use the default English(US)) and click continue.
* The defaults are good enough for "Updates and other software". Click continue.
* The default installation type, Erase disk and install Ubuntu, is OK. Click Install Now.
* Write the changes to disks? Select Continue.
* Select your time zone, then Continue.
* Type in the information requested. I use the same username and password for all my virtual machines, and pick a better computer name than the default. Let's call this one Ubuntu, then click Continue.
* Be advised: installation takes a while and you're now free to do other things in the meantime.
  * As you may have already surmised by now, I adding these instructions to the Wiki while performing the actions. We have gotten to the "Installation Complete" panel quicker than I expected. Click "Restart Now".
* For me, the installation media has been automatically removed, so I just pressed enter.
  * If not, select Devices/Optical Drives/Remove disk from optical drive.
* Click your name and enter your password.
* First time initialization, click next
  * Set up livepatch? No, just click next. (Setting up livepatch requires additional steps.)
  * Help improve Ubuntu? Make a choice and click next.
  * You're ready to go! Click Done.
* Install the updates? Sure. It's a good idea to keep all your software current.
  * Apparently, this runs in the background, and slows down the machine considerably. The bottom icon (Circle-A) can be used open the updater to see what it's doing. Eventually it comes up with a Restart Now/Later selector. I usually pick Now rather than later.
* Let's install the VirtualBox additions. (Including a little error recovery scenario)
  * Click on Devices/Insert Guest additions CD Image. You may need to right-click on the VBox_GAs_ CD icon, select Open, and on the new panel select Run.
  * "Would you like to run it?" screen, select Run. FAILED: need packages gcc, make and perl.
    * Click the 9 dot search bar on the bottom left of the screen. Select XTerm, then install it and launch it.
    * In this window, type "sudo apt install gcc make perl"
  * Retry: Right click on the VBox_GAs icon, select open, and on the new screen select Run. Much better.
  * Reboot: Select the power icon on the top right, select the power icon in the resultant menu, select restart. After the reboot, when you select the square fullscreen icon in the top right you should wind up with a full screen window.
* That's enough for today, except that we're going to create a VirtualBox checkpoint. These checkpoints save the entire state of the virtual machine and can be quite useful.
  * Log in as usual. Right click on the VBox_GAs icon and click eject, virtually removing the guest additions CD.
  * Click Machine, APCI shutdown. This is like clicking on your power button.
  * From the VirtualBox Manager, click the TAKE camera icon (to create a snapshot.)
  * Name your snapshot. For this, we'll use "installation complete". Mostly I use the date as a snapshot name.
    * Verify that the Current State is the same as the snapshot by moving your cursor away from and back to the current state entry. If not, click on Current State and take yet another snapshot. (VirtualBox is not 100% glitch-free.)
  * When you want to resume, just select Current State and then the green Start arrow.

Since you now know how to operate a virtual machine, these startup/boot instructions will not be repeated. The steps needed to complete the installation will be done from an xterm window. You can always use VirtualBox snapshots to recover if you make some sort of build mistake. It's probably a good idea to play around with VirtualBox a little to get an idea of what it is and what it can do, if you don't already know.

# Project installation
Before we actually begin, I think I need to "play around" with git to see how to define an installation checkpoint. This will allow this document to be followed along with project code changes needed to make it work better. Now that that's (sort of) done, we'll continue, ignoring the automatic update procedure, documenting only what you need to do. It's up to you to decide if, and when you want to checkpoint your virtual machine image. I tend to go overboard with this, taking a lot of checkpoints that I later merge.

For purposes of exposition and to make describing it easier, we're going to install this Project exactly as I would (if I wasn't able use a read-only NFS mount point.) Everything is done from an xterm console, assuming the user name "userid".

    cd /home
    sudo mkdir data
    sudo chown userid:userid data 
    cd data

    ## Clone the project
    sudo apt install git 
    git clone [https://github.com/franke-hub/Project](https://github.com/franke-hub/Project)
    ## The project is downloaded into ./Project, but we're going to use ./home
    mv Project home
    ## The /home/data/home/.configure script doesn't do anything useful. Maybe later it will.

    ## Bringup option 1: Apply work-arounds as you go, the same as specified here
    git checkout tags/0.0.0 ## (Synchronize with this version)

    ## Bringup option 2: Bringup with fixes. (When available)
    git checkout HOTFIX/0.0.1 ## (Synchronize with fixed version)

    ## Create the base environment
    cd ## (To your home directory)
    mkdir bin
    mkdir obj; mkdir obj/.git
    ln -s /home/data .
    ln -s /home/data/home/bat .
    ln -s /home/data/home/src .
    ln -s /home/data/home/usr .

    ## There are a lot of broken links into /home/data/home/usr, which is now also ~/usr/.
    cat usr/.README ## Explains why

    ## This step sets up the home environment for MY personal preferences. Tailor to your own liking instead.
    cd bat/.home
    . .bash_aliases ## Personal preferences, but this document now assumes you're using them
    copy .bash* .exrc .gitconfig .profile .Xresources ~/.
    ## (overwrite)
    sudo touch /etc/RO
    sudo chmod a-w /etc/RO
    ## ~/.bash_history now doesn't save anything. Another personal preference.

    ## We're now ready to dive in with the new environment. Logout and login.
    ## Your xterm terminal is now a white background and black foreground

    rexterm -cs partner  ## Green background xterm (~/bat/rexterm is named for remote xterm)
    rexterm -cs linux    ## Blue background xterm

    ## Let's populate the ~/obj subdirectory
    cd ~/src/obj
    .README restore ## Unfortunately, this does not work properly (Investigating)
    ## HOTFIX/0.0.1 >>>>>>>>
    cd ~/obj/.git
    touch FETCH_HEAD
    mkdir refs; mkdir refs/head; mkdir refs/tags
    cd ~/obj
    git reset --hard HEAD
    dir
    ## You should now see directories: asm, c, cpp, .git, java, lily, make, mcs, and py and file .gitignore
    ## HOTFIX/0.0.1 <<<<<<<<

    ## Build preparation. Makeproj automatically builds dependencies from source files.
    sudo apt install autoconf automake binutils gcc g++ gdb libtool make patch
    cd ~/obj/cpp/Tools/Makeproj
    ## HOTFIX/0.0.1 >>>>>>>>
    ln -s S/Makeproj.cpp .
    ln -s S/Makeproj.h . 
    ## HOTFIX/0.0.1 <<<<<<<<
    make
    strip
    move makeproj ~/bin/. 

    ## Build the (empty) C library
    ## ~/obj/c/lib/jpeg is unused, and removed in HOTFIX/0.0.1
    cd ~/obj/c/lib
    make 

    ## Build the C++ library

    sudo apt install libboost-all-dev libbz2-dev libncurses5-dev libx11-dev zlib1g-dev
    ## HOTFIX/0.0.1 >>>>>>>>
    touch ~/src/cpp/inc/pub/SNC8.h
    ## The fix removes the include. SNC8.h is not ready for release, but Include.cpp includes it to test compile it.
    ## HOTFIX/0.0.1 <<<<<<<<
    ######## MARKER ######## openssl/bio.h missing


    qd lib ## or cd ~/obj/cpp/lib

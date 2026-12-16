---
permalink: /ARMemulation
---

# ARM emulation

For the second half of TB2, we will learn about the 32-bit ARM architecture and its ISA. To be precise, we use a backwards-compatible subset of ARMv7 and the Linux EABI (that is, we use Linux system calls).

We use a development workflow that is common for embedded devices (such as an ARM cortex SoC/microcontroller) or for mobile apps (android is 64-bit ARM for example):

  1. Develop and compile your code on a desktop/laptop computer.
  2. Run the code on an emulated device on your computer.
  3. Run the code on the target device.

We only do the first two steps, as we do not have a supply of 32-bit ARM devices; if you have one such as a 32-bit Raspberry Pi then you can run your assembled programs 'natively' (without an emulator) on that.

Setting up a development environment to work with ARM assembly is probably a harder task than getting started with programming.

As a first step, **all** students should set up a virtual machine on a lab machine and complete at least the 'Hello ARM' exercise. This is best done in person, but SSH access will also work as we are only using the terminal, not any GUI programs.

This is a different VM from the one suggested for TB1, as there are differences between Linux versions and distributions that make ARM emulation harder on some systems than others. This VM is Ubuntu Linux, under which everything works fine.

  - On a lab machine, make a new folder somewhere in your home directory.
  - Create a file called `Vagrantfile` (the capital `V` is important) in this folder with the code below.
  - Start the VM in a terminal in this folder with `vagrant up` and then log in with `vagrant ssh`.

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "cloud-image/ubuntu-24.04"
  config.vm.box_version = "20260926.0.0"
  config.vm.synced_folder ".", "/vagrant"
  config.vm.provision "shell", inline: <<-SHELL
    apt update
    apt install -y clang lld gdb-multiarch
    apt install --no-install-recommends -y qemu-user
  SHELL
end
```

By default, when you log in you get a plain `sh` shell without features like command history or tab completion. I recommend running `bash` to get a more pleasant shell.

You will have practiced using vagrant to set up VMs in software tools, and you will remember from there that **VMs on the lab machines get deleted when you are not logged in**. So, to save your files, inside the VM the first thing you do is `cd /vagrant` to switch to a folder shared between the VM and the host (the lab machine), which is backed up. On the host, this will be the same folder in which you created the `Vagrantfile`. 

You can now do the 'Hello ARM' exercise. Please get help from unit staff or a TA if you cannot get this to work.

If you want to try on your own machine, the following might work.

 - **Debian-based Linux** (Debian, Ubuntu, Mint): you should be able to install the packages we use with

   ```
   sudo apt install -y clang lld gdb-multiarch
   sudo apt install --no-install-recommends -y qemu-user
   ```

   The `no-install-recommends` prevents `qemu` from installing the full `binfmt-misc` package; if you do not understand what this does then you do not want it installed.
  - **Other Linux**: some distributions will have versions of the packages mentioned above. The exceptions here seem to be the `rpm` (Fedora / Red Hat / Rocky) distributions which (according to the internet) do not provide the `qemu` user-mode emulator for 32-bit ARM. This means that Rocky Linux used on the lab machines and the TB1 VM will not work. (Let me know if you find a PPA that works.)
  
    Running ubuntu or similar inside virtualbox/vagrant on such a Linux should work, however. If you are experienced, you might be able to get something running with docker too.
  - **Windows**: WSL2 is Ubuntu, so the same two install commands above should work. Otherwise, try the vagrant/virtualbox setup if you are on an amd64 architecture machine.
  - **64-bit ARM (aarch64)** architectures, Linux OS (includes Windows WSL2): `clang` should work fine; you can try running 32-bit ARM programs as if they were 'native', that is when you have built `helloarm.arm` in the exercises then run `./helloarm.arm` directly without `qemu`. This works if (1) your processor is backwards compatible, (2) your kernel has this feature enabled, and (3) the program is simple enough (ours should be, we don't use external libraries).
  - **Mac**: unfortunately, I have not found a way to make this work. The problem is that Mac is 64-bit ARM, but because they never had a 32-bit ARM version their processors are not backwards compatible (they used to be amd64 before switching to aarch64).

    I recommend that Mac users work on a lab machine, or use SSH to connect to one.

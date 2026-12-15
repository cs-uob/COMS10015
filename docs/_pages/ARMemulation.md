---
permalink: /ARMemulation
---

# ARM emulation

For the second half of TB2, we will learn about the 32-bit ARM architecture and its ISA. To be precise, we use a backwards-compatible subset of ARMv7.

Setting up a development environment to work with ARM assembly is probably a harder task than getting started with programming.

As a first step, **all** students should set up a virtual machine on a lab machine and complete at least the 'Hello ARM' exercise. This is best done in person, but SSH access will also work as we are only using the terminal, not any GUI programs.

  - On a lab machine, make a new folder somewhere in your home directory.
  - Create a file called `Vagrantfile` (the capital `V` is important) in this folder with the code below.
  - Start the VM in a terminal in this folder with `vagrant up` and then log in with `vagrant ssh`.

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "boxomatic/alpine-3.24"
  config.vm.synced_folder ".", "/vagrant"
  config.vm.provision "shell", inline: <<-SHELL
    apk add clang lld qemu-arm gdb-multiarch make git llvm libstdc++
    # the following are optional, edit to your preferences
    # apk add tmux nano 
  SHELL
end
```

This VM runs alpine linux, a light Linux distribution that is only around 50MB in size. If everything works, you should see a prompt containing the word `alpine`.

You will have practiced using vagrant to set up VMs in software tools, and you will remember from there that **VMs on the lab machines get deleted when you are not logged in**. So, to save your files, inside the VM the first thing you do is `cd /vagrant` to switch to a folder shared between the VM and the host (the lab machine), which is backed up. On the host, this will be the same folder in which you created the `Vagrantfile`. 

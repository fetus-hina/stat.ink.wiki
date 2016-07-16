# Setup a Virtual Machine

1. Install [Oracle VM VirtualBox](https://www.virtualbox.org/) or other virtual machine software.
2. [Download Minimal ISO](https://www.centos.org/download/) from CentOS Website.
3. Run VirtualBox and create new virtual machine.
  - Name: "CentOS 7" or something
  - Type: Linux
  - Virsion: Red Hat (64 bit)
  - Memory: 1024 MB
  - Disk: Create new VDI, 15 GB
4. Start it and "insert" downloaded ISO file.
5. Choice "Install CentOS 7"
6. Install CentOS 7 system. (use Google if needed)

# Setup

1. (Re-)boot the machine and login as `root`.
2. Run some commands to install and update basic packages: (`#` is a prompt, run as root)
  - `# yum update -y` : update installed packages
  - `# yum install -y @base @core` : install basic packages
  - `# yum install -y centos-release-scl-rh epel-release scl-utils http://rpms.famillecollet.com/enterprise/7/safe/x86_64/remi-release-7.2-1.el7.remi.noarch.rpm`
3. Setup JP3CKI (AIZAWA Hina) RPM repository:
  - `# curl -sL https://rpm.fetus.jp/jp3cki.repo -o /etc/yum.repos.d/jp3cki.repo`
  - `# yum-config-manager --enable jp3cki jp3cki-h2o-2.1`

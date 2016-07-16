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
  - `# yum install -y centos-release-scl-rh epel-release scl-utils`
  - `# yum-config-manager --enable epel`
3. Setup Remi-safe RPM repository:
  - `# yum install -y http://rpms.famillecollet.com/enterprise/7/safe/x86_64/remi-release-7.2-1.el7.remi.noarch.rpm`
  - `# yum-config-manager --enable remi-safe`
4. Setup JP3CKI (AIZAWA Hina) RPM repository:
  - `# curl -sL https://rpm.fetus.jp/jp3cki.repo -o /etc/yum.repos.d/jp3cki.repo`
  - `# yum-config-manager --enable jp3cki jp3cki-h2o-2.1`
5. Install packages:
  - `# yum install -y ImageMagick brotli git h2o jpegoptim php70-php-cli php70-php-fpm php70-php-gd php70-php-intl php70-php-json php70-php-mbstring php70-php-mcrypt php70-php-opcache php70-php-pdo php70-php-pecl-msgpack php70-php-pecl-zip php70-php-pgsql php70-php-xml php70-runtime pngcrush rh-nodejs4-npm rh-postgresql95-postgresql rh-postgresql95-postgresql-server`

## Create and switch user

1. Create user: (Skip this step if already created at install-time.)
  - `# useradd alice` (`alice` should replaced to your name)

2. Change home directory's permission: (If not, H2O web server returns `403 forbidden` later.)
  - `# chmod 701 /home/alice`

3. Change user to `alice`:
  - `# su - alice`
    - The prompt will be changed to `$`.

## Setup user's account

1. Setup user's environment to use some application:
  - `$ echo 'source /opt/remi/php70/enable' >> .bashrc`
  - `$ echo 'source /opt/rh/rh-nodejs4/enable' >> .bashrc`
  - `$ echo 'source /opt/rh/rh-postgresql95/enable' >> .bashrc`

2. Reload user's environment:
  - `$ source .bashrc`

3. Test it:
  - `$ php -v` ("PHP 7.0.8 (cli)" or something will be display.)
  - `$ node -v` ("v4.4.2" or something will be display.)
  - `$ psql --version` ("psql (PostgreSQL) 9.5.2" or something will be display.)

4. Clone the source:
  - `$ git clone https://github.com/fetus-hina/stat.ink.git`

5. Initialize the project:
  - `$ cd stat.ink`
  - `$ make init` (May take a VERY LONG TIME)

6. Get the DB password: (The password is auto-generated in previous step)
  - `$ cat config/db.php`
    - The db configuration will be displayed. Find the password and memorize it.

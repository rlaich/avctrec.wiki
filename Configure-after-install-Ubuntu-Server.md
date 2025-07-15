### Update source
   
    sudo apt-get update
    sudo apt-get upgrade

# GUI of Ubuntu server
### Install desktop

    sudo apt-get install -y ubuntu-desktop
    sudo apt install xrdp xfce4 xfce4-goodies -y //light desktop

### Install remote desktop service

    apt-get install -y xrdp

### Set default desktop environment of xrdp

    echo "startxfce4" > ~/.xsession

### Restart OS

## Ref
- https://my.oschina.net/houor/blog/4254292

# Root user login/ssh
### 1. Set root password

    $ sudo passwd

### 2. edit the /etc/gdm3/custom.conf, add AllowRoot=true
    
    # Enabling timed login
    #  TimedLoginEnable = true
    #  TimedLogin = user1
    #  TimedLoginDelay = 10
    AllowRoot=true

### 3. edit /etc/pam.d/gdm-password 

    auth    requisite         pam_nologin.so
    # auth   required          pam_succeed_if.so user!=root quiet_success

### 4. Reboot OS

### 5. Modify config to enable root ssh access> edit /etc/ssh/sshd_config

    # PermitRootLogin prohibit-password
    PermitRootLogin yes

### 6. restart ssh server

    $ sudo systemctl restart sshd

# Ref
- https://linuxconfig.org/how-to-allow-gui-root-login-on-ubuntu-20-04-focal-fossa-linux 
- https://www.opencli.com/linux/ubuntu-enable-root-login-ssh

# Manage network by Ubuntu GUI after install
### Issue : 

    wired network shows unmanaged on Ubuntu Server desktop network option

### Edit configure file 
   
    sudo vi /etc/netplan/00-installer-config.yaml

### Add renderer settings

    # This is the network config written by 'subiquity'
    network:
      #ethernets:#
        #enp0s31f6:
          #dhcp4: true
    version: 2
    renderer: NetworkManager

### Apply

    sudo netplan apply

## Ref
- https://www.tecmint.com/set-static-ip-address-in-ubuntu/
- https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-configure-networking-in-ubuntu-20-04-with-netplan/
- https://www.raytechnote.com/wired-unmanaged-after-install-ubuntu-desktop-gui-on-ubuntu-server/
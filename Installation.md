# Installation instruction Goes here

Download the suitable package for your linux distribution from [here](https://github.com/a-atalla/tuxcut/releases)

## Fedora
```bash
su
dnf remove tuxcut   # remove any older version
dnf install tuxcut-6.0beta-1.x86_64.rpm
systemctl start tuxcutd    # run the daemon 
```
## Ubuntu
```bash
sudo apt-get purge tuxcut  # remove any older version
sudo dpkg -i tuxcut_6.0beta2_amd64.deb
sudo apt-ge -f install   # to install missing dependencies
sudo systemctl start tuxcutd  # run the daemon 
```

Finally start the application from the menu
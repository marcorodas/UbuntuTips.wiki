## wget - Utility for download files from the Web
-O : rename downloaded file
```bash
wget -O wordpress-install.zip https://wordpress.org/latest.zip
```
-P : directory top of the retrieval tree. Default '.'
```bash
wget -P documents/archives/ https://wordpress.org/latest.zip
```
## [hstr](https://github.com/dvorka/hstr) - Bash command history 
```bash
sudo add-apt-repository ppa:ultradvorka/ppa
sudo apt update
sudo apt install hstr
hstr --show-configuration >> ~/.bashrc
```
![HSTR](https://raw.githubusercontent.com/dvorka/hstr/master/doc/hstr-v2.gif)
## multitail - Multiple logfiles monitor
```bash
sudo apt install multitail
```
![multitail](https://www.vanheusden.com/multitail/images/sd/multitail-gnome-terminal.png)
## pydf - Space available on filesystems
```bash
sudo apt install pydf
```
![pydf](https://pygospasprofession.files.wordpress.com/2009/10/pydf2.png)
## ncdu - NCurses Disk Usage
```bash
sudo apt install ncdu
```
![ncdu](https://www.smythsys.es/wordpress/wp-content/uploads/2018/03/du2.png)
## mc - Midnight commander file manager
```bash
sudo apt install mc
wget -P /etc/mc/skins/ https://midnight-commander.org/nopaste/skin_parser/skins/gotar.ini
rm /etc/mc/skins/default.ini 
mv /etc/mc/skins/gotar.ini /etc/mc/skins/default.ini
```
![mc](http://farm3.static.flickr.com/2447/4261342613_e2cb6445af_o.png)
## htop - An interactive process viewer for Unix
```bash
sudo apt install htop
```
![htop](https://i.stack.imgur.com/IhxjU.png)
## pstree - Shows the running processes as a tree
-c option disables default compaction
```bash
sudo pstree
```
![pstree](https://www.ochobitshacenunbyte.com/wp-content/uploads/2018/06/pstree-image-02.jpg)

## `df -Th` - Disk space usage
-T print file system type  
-h human readable
```bash
df -Th
```
![df](https://www.maketecheasier.com/assets/uploads/2013/11/df-minus-h.jpg)

## lsblk - List available block devices
```bash
lsblk
```
![lsblk](https://www.tecmint.com/wp-content/uploads/2017/03/lsblk-Shows-Linux-Filesystem-Type.png)

# Why set up a NodeBox
* If you want to access parts of the database, but your laptop does not have enough space
* If you want to create a second backup for your collection in somewhere safe
* If you want to share files with your friends without the need of file-sharing sites

# How does it work
By connecting the NodeBox to IPFS, an improved alternative to BitTorrent's peer-to-peer protocol,  
you can share or access files from anywhere, as long as your laptop is connected to the Internet.

# Preparing the NodeBox
1. Buy a used desktop, preferably one with a small form factor and a new 1TB+ HDD  
2. Download a flavor of Linux. [Linux Mint](https://linuxmint.com/download.php) is the easiest to install  
3. Burn the downloaded ISO file onto a 8+GB USB. Check [This Link](https://www.lifewire.com/how-to-burn-an-iso-file-to-a-usb-drive-2619270) for more info.
4. Turn on the desktop, when you see a boot screen, press the correct key (vague)
5. Press Enter when the Linux Mint screen pops up
6. Click the CD icon and follow the instructions to install
    * Remember the password, or else you will not be able to install Hydrus
    * All files on the hard drive will be wiped clean, this is why you should not use an old HDD
7. Reboot at the end of the installation process

# Installing Hydrus+IPFS to NodeBox
1. Turn on the NodeBox and press enter on the black screen with a white frame called GRUB
2. Connect the NodeBox to the internet if you have not in the preparation process
3. Click the Black box with `>_` on the left side of the taskbar (AKA Terminal)
4. Type out this script in the terminal (the dark window you see)
    * When you use this script, you will need to type out the password
```
sudo -s

C() { curl -L $1$(curl $1 | grep -oe $2 | head -1) | tar xvz; }; U="/usr/local/bin"
C "dist.ipfs.io/" "go\-ipfs.*x\-amd64.*.gz"; mv go-ipfs/ipfs ${U}/ipfs
cat <(crontab -l) <(echo "@reboot ${U}/ipfs daemon &") | crontab -
ipfs daemon --init &; C "github.com/hydrusnetwork/hydrus/releases/" \
"download.*Linux.*gz"; H="${U}/hydrus"; mv hydrus\ network ${H}
for NAME in client server; do echo -e "[Desktop Entry]\nVersion=0.1
Type=Application\nTerminal=false\nExec=${H}/${NAME}\nName=Hydrus ${NAME}
Icon=${H}/static/hydrus.ico\n" > $HOME/Desktop/Hydrus_${NAME}.desktop; done

exit
```
5. Install [IPFS companion on Firefox (best)](https://addons.mozilla.org/ja/firefox/addon/ipfs-gateway-redirect/) or [IPFS station on Chrome](https://chrome.google.com/webstore/detail/ipfs-station/kckhgoigikkadogfdiojcblegfhdnjei)
6. Go to services->manage services->remote->ipfs daemons and add in your information. Hydrus uses the API port, default 5001, so use credentials of '127.0.0.1:5001'. (Check if it's working using 'test credentials')
7. [pin all images by default in IPFS?]
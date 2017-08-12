# Why set up a Node Box
* If you want to access parts of the database, but your laptop does not have enough space
* If you want to create a second backup for your collection in somewhere safe
* If you want to share files with your friends without the need of file-sharing sites

# How does it work
By connecting the Node box to IPFS, an improved alternative to BitTorrent's peer-to-peer protocol,  
you can share or access files from anywhere, as long as your laptop is connected to the Internet.

# Instructions
1. Buy a used desktop, preferably one with a small form factor and a 1TB+ hard drive
2. Download Linux and install it on the desktop ([Linux Mint](https://linuxmint.com/download.php) is the easiest to install)
    * Remember the password, or else you will not be able to install Hydrus
3. Boot the desktop, connect it to the internet, and click the Black box on the taskbar
4. Type out this script in the terminal (the dark window you see)
    * When you use this script, you will need to type out the password
    * First line is code golf, 2nd~4th line are for IPFS, 5th~9th is for Hydrus
```
su; X() { curl $1$(curl $1 | grep -eo $2 | head -1) | tar xvz }; S="https://"
X "${S}dist.ipfs.io" "go\-ipfs.*x\-amd64.*.gz"; go-ipfs/install.sh; ipfs init; \
$'Description=IPFS daemon\nExecStart=/usr/bin/ipfs daemon\nRestart=on-failure
WantedBy=default.target\n' > ~/.config/systemd/user/ipfs.service; \
X "${S}github.com/hydrusnetwork/hydrus/releases" "download.*Linux.*gz"
H="/usr/local/bin/hydrus"; mv hydrus\ network ${H}; for i in client server; \
do; $'[Desktop Entry]\nVersion=0.1\nType=Application\nTerminal=false
Exec=${H}/${NAME}\nName=Hydrus ${NAME}\nIcon=${H}/hydrus.ico' \
> $HOME/Desktop/Hydrus_${NAME}.desktop; done; exit
```
5. [Insert using Hydrus+IPFS here]
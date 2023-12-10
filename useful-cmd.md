### Windows10 GOD MODE
```less
make a new folder and rename it to: 
GodMode.{ED7BA470-8E54-465E-825C-99712043E01C}

and you will enable a powerfull pannel
```

### Windows10 

### POWER SHELL
```less
//components rating
get-wmiobject -class win32_winsat
```

```less
//show DNS searches from PC
ipconfig /displaydns
```

### CMD
```less

//install and bypass windows user
Shift + F10 and type OOBE\BYPASSNRO

//info about wireless network standards and speed
netsh wlan show drivers

//scan all protected system files, and replace corrupted files
sfc /scannow

//opens current directory in windows explorer
start .

//flush DNS
ipconfig /flushdns

//print mac address
getmac

//print netstat with PID
netstat -o 

//kill the PID 3700
taskkill /PID 3700

//kill all chrome windows open
taskkill /F /IM IEDriverServer32.exe

//change administrator password
net user Administrator *

//print mac of address from current network
arp -a

//find hostname + mac for windows machines on network
nbtstat -A 192.168.0.102 

//computer manager GUI
compmgmt.msc

//system configuration GUI
msconfig

//services GUI
services.msc

//directx diagnostic tool GUI
dxdiag

//print system information
systeminfo

//shared folders activity GUI
fsmgmt.msc

//registry editor GUI
regedit

//disk management GUI , partition information
diskmgmt.msc

//disk cleanup utility GUI
cleanmgr

//character map
charmap

//open temp/ folder
%temp%

//HDD S.M.A.R.T. STATUS
wmic
diskdrive get status
```
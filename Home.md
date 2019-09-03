### Jetson Nano Setup

Install Samba 
```
sudo apt-get install samba
```
Set a password for your user in Samba

```
sudo smbpasswd -a <user_name>
```

Create a directory to be shared
```
mkdir /home/jetson/pc
```

Make a safe backup copy of the original smb.conf file to your home folder, in case you make an error
```
sudo cp /etc/samba/smb.conf ~
```

Edit the file "/etc/samba/smb.conf"
```
sudo vim /etc/samba/smb.conf
```
Once "smb.conf" has loaded, add this to the very end of the file:
```
[<folder_name>]
path = /home/<user_name>/<folder_name>
valid users = <user_name>
read only = no
```

Restart the samba:
```
sudo service smbd restart
```
### Cuda Examples

Installing
```
mkdir ~/samples
/usr/local/cuda/bin/cuda-install-samples-10.0.sh ~/samples
cd ~/NVIDIA_CUDA-10.0_Samples/
make
cd bin/aarch64/linux/release
./matrixMul
```

### PYTHON

To install pip
```
sudo apt-get update 
sudo apt-get install curl
curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
sudo python3 get-pip.py
```

Install imutils
```
pip install imutils
```




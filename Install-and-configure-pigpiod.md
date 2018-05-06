## Install from Raspbian package manager
```bash
sudo apt-get update
sudo apt-get install pigpio
pigpiod -v
```
This last command display the version of pigpio installed.  If not the latest …

### Install latest version
If not already installed, you'll need the build-essentials package
```bash
sudo apt-get install build-essentials
```
Next, run the following shell commands and grab a cup of coffee:
```bash
rm master.zip
sudo rm -rf pigpio-master
wget https://github.com/joan2937/pigpio/archive/master.zip
unzip master.zip
cd pigpio-master
make
sudo make install
```

## Running
```bash
sudo pigpiod -s 1 \       # GPIO sampling interval in microseconds
             -f \         # disable pipe interface (ie PIGS)
             -n 10.0.0.11 # connect exclusively to this client
```
### Running as systemd service


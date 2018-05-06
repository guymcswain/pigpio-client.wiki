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
This will fork pigpiod and run it in the background.  A better way is to run pigpiod as a service so you never have to attach a terminal to the RPi controlling your IO.

### Running as systemd service
```bash
wget https://raw.githubusercontent.com/joan2937/pigpio/master/util/pigpiod.service
sudo cp pigpiod.service /etc/systemd/system
```
Henceforth, pigpiod will start and run whenever the system is rebooted.  Note, you will want to edit the service file with your preferred pigpiod configuration.  See all [pigpiod parameter descriptions here](http://abyz.me.uk/rpi/pigpio/pigpiod.html).


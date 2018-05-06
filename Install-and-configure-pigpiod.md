# Install from package manager
`apt-get install pigpio`

# Install latest version

```bash
# ...
# ...

```

# Running
```bash
sudo pigpiod -s 1 \       # GPIO sampling interval in microseconds
             -f \         # disable pipe interface (ie PIGS)
             -n 10.0.0.11 # connect exclusively to this client
```
# Running as systemd service



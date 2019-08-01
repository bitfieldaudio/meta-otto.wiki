To connect to WiFi over command line:

1. Start connmanctl interactive shell:

```
connmanctl
```

1. Enable WiFi and scan for access points. Wait for a response from the program before performing additional commands. Scanning and connecting take some time.

```
connmanctl> enable wifi
Enabled wifi
connmanctl> scan wifi
Scan completed for wifi
```

1. List access points and connect to the "service" matching your Wifi SSID. Tab autocomplete works on service names.

```
connmanctl> services
  <Your SSID>    wifi_<blahblahblah>_<blahblahblah>_managed_psk
connmanctl> agent on
Agent registered
connmanctl> connect wifi_<blahblahblah>_<blahblahblah>_managed_psk
Passphrase? <your WiFi passphrase>
Connected wifi_<blahblahblah>_<blahblahblah>_managed_psk
```

## Printer power related control

Following example commands should work for powering on your printer with the associated plugin installed.

### To be replaced:
 Replace the following `<token_identifier>` with your relevant information. For example replace `<API_KEY>` with a newly created Application key from OctoPrint's settings.

* `<API_KEY>`: application key of OctoPrint
* `<IP>`: IP address of the Tasmota/TP-Link device
* `<IDX>`: Index of the Tasmota device
* `<OCTOPRINT_IP`: IP Address of your OctoPrint instance

### Examples:

* [Tasmota](https://plugins.octoprint.org/plugins/tasmota/) plugin - Turn on Power  
```
curl -s -H "Content-Type: application/json" -H "X-Api-Key: <API_KEY>" -X POST -d '{ "command":"turnOn", "ip":"<IP>", "idx":"<IDX>" }' http://<OCTOPRINT_IP>/api/plugin/tasmota
```

* [TPLink Smart-Plug](https://plugins.octoprint.org/plugins/tplinksmartplug/) plugin  
```
curl -s -H "Content-Type: application/json" -H "X-Api-Key: <API_KEY>" -X POST -d '{ "command":"turnOn", "ip":"<IP>" }' http://<OCTOPRINT_IP>/api/plugin/tplinksmartplug
```
* [PSU Control](https://plugins.octoprint.org/plugins/psucontrol/) plugin  
```
/home/pi/oprint/bin/octoprint plugins psucontrol:on
```
**NOTE:**  
If you changed the username on your Pi from the default or manually installed, change the path above as appropriate.

* [Tuya Smartplug](https://plugins.octoprint.org/plugins/tuyasmartplug/) plugin  
```
curl -s -H "Content-Type: application/json" -H "X-Api-Key: <API_KEY>" -X POST -d '{ "command":"turnOn", "label": "<Plug's Label>" }' http://<OCTOPRINT_IP>/api/plugin/tuyasmartplug
```
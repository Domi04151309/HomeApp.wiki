## List of Devices
You can add devices with their Internet address in the app.  
If you want to edit the raw JSON string, you have to create the string as follows:
```json
{
  "devices": {
    "randomdeviceid": {
      "name": "New Device",
      "address": "http://127.0.0.1/",
      "mode": "SimpleHome API",
      "icon": "Display"
    }
  }
}
```

This will generate a device with the name `New Device` and the address `http://127.0.0.1/`. Please note that the properties `mode` and `icon` are case-sensitive. The ID is used internally and can be chosen freely.

## `icon`
Supported values for `icon`:
- `Display` 
- `Electricity` 
- `Gauge` 
- `Hygrometer` 
- `Lamp` 
- `Raspberry Pi` 
- `Router` 
- `Speaker` 
- `Stack` 
- `Thermometer` 

See [Global#getIcon](https://github.com/Domi04151309/HomeApp/blob/master/app/src/main/java/io/github/domi04151309/home/helpers/Global.kt).

## `mode`
Supported values for `mode`:

- `Fritz! Auto-Login`
- `Hue API`
- `Node-RED`
- `SimpleHome API`
- `Shelly Gen 1`
- `Shelly Gen 2`
- `Tasmota`
- `Website`

See [MainActivity#handleLevelOne](https://github.com/Domi04151309/HomeApp/blob/master/app/src/main/java/io/github/domi04151309/home/activities/MainActivity.kt).
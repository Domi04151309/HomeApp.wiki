### List of Devices
You can add devices with their Internet address in the app.  
If you want to edit the raw JSON string, you have to create the string as follows:
```
{
  "devices": {
    "New Device": {
      "address": "http://127.0.0.1/",
      "icon": "Phone",
      "mode": "Normal"
    }
  }
}
```

This will generate a device with the name `New Device` and the address `http://127.0.0.1/`.

### List of Commands
On your smart home device, you have to respond to requests for `commands` with a string as follows:
```
{
  "commands": {
    "example": {
      "title": "Title of the command",
      "summary": "Summary of the command"
    }
  }
}
```

The list entry will be generated with the title `Title of the command` and the summary `Summary of the command`. If you click on it, a request for `example` will be sent.  

### Command Execution
This second request should be answered with a string like this:
```
{
  "toast": "This is the feedback!"
}
```

This will show the user a toast with the message `This is the feedback!`.
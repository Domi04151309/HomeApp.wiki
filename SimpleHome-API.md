### What is that?
The SimpleHome API is an easy to use API for devices like Arduinos or Raspberry Pis.  
Communication between the devices uses HTTP requests and JSON strings. After the commanding device has send a HTTP request to the smart home device, the smart home device sends back a JSON string containing the information the app needs.  

### Device Discovery
If implemented by the developer, it is possible to discover a compatible device using the Simple Service Discovery Protocol (SSDP), which is part of UPnP.  
If the responses contain `SimpleHome`, it is considered to be a compatible device.  

### List of Commands
On your smart home device, you have to respond to requests for `commands` with a string as follows:
```json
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
```json
{
  "toast": "This is the feedback!"
}
```

This will show the user a toast with the message `This is the feedback!`.

You can also add the optional parameter `refresh`, to refresh the command list after execution as seen with the example below.
```json
{
  "toast": "This is the feedback!",
  "refresh": true
}
```

### Planned features
| Feature | Description |
| --- | --- |
|`mode` : String | Different modes for commands like `submenu`, `toggle`, `slider`, `website` and so on |
|`data` : Object | Will provide data relevant for the mode |
|`icon` : String | Different icons for commands like `phone`, `lamp`, `computer`, `tv` and so on |
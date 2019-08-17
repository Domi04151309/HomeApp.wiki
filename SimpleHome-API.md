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
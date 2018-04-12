## Description

Bidirectional RPC communication framework based on lightweight Google Protobuf messages. Objective-C and Python implementations are available. Currently supported underlying transports are:
* Bluetooth L2CAP channel
* TCP socket

Additional transports can be easily added.

## Functionality

Library provides the easy communication way for client-server applications. Developers can define their own RPC APIs and use them in their applications. As well library provides file uploading/downloading facilities allowing to transmit large amount of data across distributed application nodes (ex. Firmware updates).

## Examples

Consider we have a basic client-server application. The server side is implemented on Raspberry Pi board, which is connected to RGB LED. Server is listening for incoming messages from clients and sets the LED color to value received from the client. Is's also notifies other connected clients when LED color is changed.

**1. RPC API definition**

Let's define the RPC API to set RGB LED color. Protobuf message declaration language is used for that.

```protobuf
// SetColor method

message LEDSetColor {
    double red = 1;
    double green = 2;
    double blue = 3;
    bool ret = 15;
}

// ColorChanged signal

message LEDColorChanged {
    double red = 1;
    double green = 2;
    double blue = 3;
}
```

Save this file as `api.proto` and compile it using the following command: `protoc --python_out=. --objc_out=. api.proto`. Move generated files to python server and iOS client projects.

**2. Client implementation**

Set LED to any color when button is pressed. Code below illustrates that.

```objective-c
PB3LEDSetColor *setColor = PB3LEDSetColor.message;
setColor.red = 0.7;
setColor.green = 0.3;
setColor.blue = 0.5;
[self.client call:setColor completion:^(PB3LEDSetColor *result, NSError *error) {
    if (error) {
        NSLog(@"Error - %@", error.localizedDescription);
    } else {
        NSLog(@"LED color set");
    }
}];
```

**3. Server implementation**

Implement the client message handler in server class:

```python
async def LEDSetColor(self, client, red, green, blue):

    # Set LED color to received value

    self.led.red.set_level(red)
    self.led.green.set_level(green)
    self.led.blue.set_level(blue)

    # Inform other connected clients that color is changed. They can update the application UI.

    await client.others.LEDColorChanged(red=red, green=green, blue=blue)

    return True
```

Demo app screenshot:

![](Files/rgb_led_demo.png)

**4. File upload**

File uploading feature can be used to perform the server firmware OTA update. The example below illustrates that.

```objective-c
#pragma mark - Actions

- (IBAction)startUpload {
    [super viewDidLoad];

    NSURL *url = [NSBundle.mainBundle URLForResource:@"new_firmware" withExtension:@"zip"];
    data = [NSMutableData dataWithContentsOfURL:url];
    
    self.upload = [self.client uploadData:data toPath:@"uploads/new_firmware.zip"];
    [self.upload.delegates addObject:self];
}

- (IBAction)cancelUpload {
    [self.upload cancel];
}

#pragma mark - Upload

- (void)loadDidEnd:(ProtoLoad *)upload {
    if (upload.errors.count == 0) {
        NSLog(@"Upload completed");

        // Unzip firmware command

        // Launch firmware command
    } else {
        NSLog(@"Error - %@", upload.errors.firstObject.localizedDescription);
    }
}

- (void)loadDidUpdateProgress:(ProtoLoad *)upload {
    NSLog(@"Percent completed - %f", upload.progress.fractionCompleted);
}
```

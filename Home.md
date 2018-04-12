## Description

Bidirectional RPC communication framework based on lightweight Google Protobuf messages. Objective-C and Python implementations are available. Currently supported underlying transports are:
* Bluetooth L2CAP channel
* TCP socket

Additional transports can be easily added.

## Functionality

Library provides the easy communication way for client-server applications. Developers can define their own RPC APIs and use them in their applications. As well library provides file uploading/downloading facilities allowing to transmit large amount of data across distributed application nodes (ex. Firmware updates).
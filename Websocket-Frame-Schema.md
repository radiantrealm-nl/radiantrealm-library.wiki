
### FIN
Indicates whether this is the final frame of a message.

## PLI
The payload length indicator defines the size of the payload length.
| Payload length | Bits | Max payload size (bytes) |
|----------------|------|--------------------------|
| 1 byte         | 0b00 | 256 bytes                |
| 2 bytes        | 0b01 | 64 kilobytes             |
| 3 bytes        | 0b10 | 16 megabytes             |
| 4 bytes        | 0b11 | 4 gigabytes              |

Doing so prevents the usage of countless zero fields (`0x00`).

### Wsop Code
Websocket Operator Code, based on RFC-6455 protocol.
| Hex | Frame type   | Contains payload body |
|-----|--------------|-----------------------|
| 0x0 | Continuation | No                    |
| 0x1 | Text (UTF8)  | Yes                   |
| 0x2 | Binary       | Yes                   |
| 0x3 | MimeType     | Yes                   |
| 0x8 | Close        | Yes (Status Code)     |
| 0x9 | Ping         | No                    |
| 0xA | Pong         | No                    |

### Mime Type
If the Wsop Code is `0x3`, another byte is used to define the MimeType.
| Hex Code | Mime Type                  |
|----------|----------------------------|
| 0x01     | text/plain                 |
| 0x02     | text/html                  |
| 0x03     | text/css                   |
| 0x04     | text/js                    |
| 0x05     | application/json           |
| 0x06     | application/xml            |
| 0x07     | application/pdf            |
| 0x08     | application/zip            |
| 0x09     | application/octet-stream   |
| 0x0A     | image/jpeg                 |
| 0x0B     | image/png                  |
| 0x0C     | image/gif                  |
| 0x0D     | image/svg+xml              |
| 0x0E     | audio/mpeg                 |
| 0x0F     | audio/ogg                  |
| 0x10     | audio/wav                  |
| 0x11     | video/mp4                  |
| 0x12     | video/webm                 |

## 

### First header byte
The first byte contains three main sections.
- `FIN` = Final message in this frame.
- `PLI` = Indicates the size of the payload length.
- `OP Code` = Default 

| Bit | Purpose      | Mandatory                 |
|-----|--------------|---------------------------|
| 0   | FIN          | Yes                       |
| 1   | PLI          | Only with payload frames. |
| 2   | PLI          | Only with payload frames. |
| 3   |              |                           |
| 4   | OP Code      | MSB                       |
| 5   | OP Code      |                           |
| 6   | OP Code      |                           |
| 7   | OP Code      | LSB                       |

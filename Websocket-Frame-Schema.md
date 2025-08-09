This custom frame format extends the standard WebSocket framing rules to allow more expressive message typing and efficient payload length encoding.

## Frame header structure

## First byte
The first header byte is mandatory across all requests.
| Bit position | Description                                        | Notes                |
|--------------|----------------------------------------------------|----------------------|
| Bit 0        | `FIN` Wheter this is the final frame of a message. | Final frame if true. |
| Bits 1-2     | `PLI` Payload length indicator.                    |                      |
| Bits 4-7     | `WSOP` Websocket Operator Code                     |                      |

## Payload Length Indicator (PLI)
Defines the size of the length field that follows the header. This avoids the overly large 64-bit length field from the RFC-6455 standard unless needed.
| Bits     | Length Field Size | Maximum Payload Size |
| -------- | ----------------- | -------------------- |
| `00`     | 1 byte            | 256 bytes            |
| `01`     | 2 bytes           | 64 KB                |
| `10`     | 3 bytes           | 16 MB                |
| `11`     | 4 bytes           | 4 GB                 |

## Websocket Operator Codes (WSOP)
Operator code built on the standard RFC-6455 protocol, with extended codes for MIME type-specific frames.
| Hex   | Meaning                     | Has Payload?      |
| ----- | --------------------------- | ----------------- |
| `0x0` | Continuation                | No                |
| `0x1` | Text (UTF-8)                | Yes               |
| `0x2` | Binary (Octet Stream)       | Yes               |
| `0x3` | MIME Type Frame             | Yes               |
| `0x8` | Close                       | Yes (status code) |
| `0x9` | Ping                        | No                |
| `0xA` | Pong                        | No                |

## MIME Type
When the WSOP Code is `0x3`,  the next byte defines the MIME Type of the payload.
Here is your `MimeType` enumerator converted into a GitHub-Markdown table:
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

A maximum of 256 different MIME Types can be defined.

## Payload length
As defined before in the PLI, a field of 1 tot 4 bytes defines the actual payload length, in bytes.

### Example
Let's say we have the following Websocket frame, ready to send.
- It's the final frame of this message.
- The WSOP Code is `0x3`, meaning we have a MIME type-field.
- Additionally, we have a PLI field, let's say it's 2 bytes long.
- The MIME type-field defines it's Mime Type would be `application/json`.
- The payload length field defines the payload is e.g. 3 kilobytes long.

| Byte | Meaning          | Binary     | Hex  |
|------|------------------|------------|------|
| 0    | FIN+PLI+WSOP     | 0b00110101 | 0x35 |
| 1    | MIME             | 0b00000101 | 0x05 |
| 2    | Payload length 1 | 0b11110100 | 0xF4 |
| 3    | Payload length 2 | 0b00000001 | 0x01 |
| >4   | Payload body     | ...        | ...  |

## General workflow
Step-by-step server implementation.
1. Read the FIN bit.
2. Read the WSOP Code.
3. If WSOP has payload, read the PLI.
4. If WSOP equals `0x3`, read the next byte as the MIME type.
5. Read the payload length according to the PLI.
6. Read the actual payload with the suggested length.

A few additional rules:
- The whole frame must be at least 1 frame long.
- The close frame does not contain a PLI, only two additional bytes for the close status code.
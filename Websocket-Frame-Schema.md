The usage of Websocket does not completely correspond with the RFC6455 schema.

| Bit | Purpose      | Mandatory                 |
|-----|--------------|---------------------------|
| 0   | FIN          | Yes                       |
| 1   | Payload size | Only with payload frames. |
| 2   | Payload size | Only with payload frames. |
| 3   |              |                           |
| 4   | OP Code      | MSB                       |
| 5   | OP Code      |                           |
| 6   | OP Code      |                           |
| 7   | OP Code      | LSB                       |

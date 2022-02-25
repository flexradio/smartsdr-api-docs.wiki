### CREATE

    C[D]<seq_number>|stream create [dax=<dax_channel|0>] [daxiq=<dax_iq_channel|0>] [port=<port_number>] [ip=<ip_address>]

Example:

    C19|ping

See [Response Format](SmartSDR-TCPIP-API#Response-Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning         |
|--------------|---------|--------------------------------|
| 00000000     |         | OK                             |
| 50000025     |         | Client Stream ID not found     |
| 5000002C     |         | Incorrect number of parameters |
| 50000059     |         | Invalid Stream ID              |
| 50000064     |         | No IP or PORT                  |

Responses

Response Example:

    R19|0|

### REMOVE

    C[D]<seq_number>|stream remove <stream_id>

    <stream_id> = client stream id of the IQ/Slice stream

Example:

    C19|ping

See [Response Format](SmartSDR-TCPIP-API#Response-Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning         |
|--------------|---------|--------------------------------|
| 00000000     |         | OK                             |
| 50000025     |         | Client Stream ID not found     |
| 5000002C     |         | Incorrect number of parameters |
| 50000059     |         | Invalid Stream ID              |

Responses

Response Example:

    R19|0|
### KEEPALIVE

    C[D]<seq_number>|keepalive enable|disable

Example:

    C19|keepalive enable

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning         |
|--------------|---------|--------------------------------|
| 00000000     |         | OK                             |
| 50000013     |         | Bad Command                    |
| 5000002C     |         | Incorrect number of parameters |

Responses

Response Example:

    R19|0|

With the TCP Channel Keep-alive mechanism enabled, the radio expects to
receive a ping command from the client once per second. If 15 seconds
elapse without a [ping command](TCPIP_ping "wikilink"), the client will
be disconnected and the socket will be closed.
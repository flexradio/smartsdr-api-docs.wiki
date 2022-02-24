### FILT

Set the filter parameters for a slice

    C[D]<seq_number>|filt <slice> <low> <high>
    where <slice> is the slice index on which to change the filter
          <low> is the low cut in Hz
          <high> is the high cut in Hz

Example:

    C19|filt A 100 2800

See [Response Format](SmartSDR-TCPIP-API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning         |
|--------------|---------|--------------------------------|
| 00000000     |         | OK                             |
| 5000000D     |         | Incorrect slice reciever       |
| 5000002C     |         | Incorrect number of parameters |

Responses

Response Example:

    R19|0|
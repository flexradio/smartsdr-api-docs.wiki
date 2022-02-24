### antenna_list

Retrieve a list of available antenna connections on the radio

    C[D]<seq_number>|ant list

Example:

    C16|ant list

See [Response Format](SmartSDR-TCPIP-API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning               |
|--------------|---------|--------------------------------------|
| 00000000     | <list>  | List of antennas separated by commas |

Responses

`   `<list>` = list of antennas separated by commas`
`   `
`   `

Response Example:

    R16|0|ANT1,ANT2,RX_A,RX_B,XVTR
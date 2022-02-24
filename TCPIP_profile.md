### Load

Load a profile, making it "current".

    C[D]<seq_number>|profile <type> load <profile name>

    <type>         = profile type: global, transmit, or mic
    <profile name> = the name of the profile to be loaded, enclosed in double quotes

Example:

    C22|profile mic load "Default ProSet HC6"

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning         |
|--------------|---------|--------------------------------|
| 00000000     |         | OK                             |
| 50000016     |         | Malformed Command              |
| 5000002C     |         | Incorrect number of parameters |

Responses

Response Example:

    R19|0|

### Save

Save a profile.

    C[D]<seq_number>|profile <type> save <profile name>

    <type>         = profile type: global, transmit, or mic
    <profile name> = the name of the profile to be saved, enclosed in double quotes

Example:

    C23|profile mic save "Custom ProSet HC6"

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning         |
|--------------|---------|--------------------------------|
| 00000000     |         | OK                             |
| 50000016     |         | Malformed Command              |
| 5000002C     |         | Incorrect number of parameters |

Responses

Response Example:

    R19|0|

### Delete

Delete a profile.

    C[D]<seq_number>|profile <type> delete <profile name>

    <type>         = profile type: global, transmit, or mic
    <profile name> = the name of the profile to be deleted, enclosed in double quotes

Example:

    C24|profile mic delete "Custom ProSet HC6"

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning         |
|--------------|---------|--------------------------------|
| 00000000     |         | OK                             |
| 50000016     |         | Malformed Command              |
| 5000002C     |         | Incorrect number of parameters |

Responses

Response Example:

    R19|0|
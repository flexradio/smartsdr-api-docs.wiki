### ADD

Adds a slice receiver to a client's audio stream

    C[D]<seq_number>|audio client <id> slice <index> add

    <id>           = The Client ID which to add the slice stream
    <index>        = The slice index whose stream to add

Example:

    C42|audio client 1234ABCD slice 0 add

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning                               |
|--------------|---------|------------------------------------------------------|
| 00000000     |         | OK Slice <index> added to <Client ID>                |
| 5000000D     |         | Invalid slice receiver (<index>)                     |
| 50000024     |         | No Audio Client found for submitted Client ID (<id>) |
| 5000002C     |         | Incorrect number of parameters                       |

Responses

Response Example:

    R42|0||OK OK Slice 0 added to 1234ABCD

### REMOVE

Remove (delete) a slice receiver stream from a client

    C[D]<seq_number>|audio client <id> slice <index> remove

    <id>    =  The Client ID from which to remove the slice stream
    <index> =  The index of the slice to be removed

Example:

    C43|audio client 1234ABCD slice 0 remove

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning                               |
|--------------|---------|------------------------------------------------------|
| 00000000     |         | OK Successfully removed slice <index> from <id>      |
| 5000000D     |         | Invalid slice receiver (<index>)                     |
| 50000024     |         | No Audio Client found for submitted Client ID (<id>) |
| 50000025     |         | slice <index> not found for (<id>)                   |
| 5000002C     |         | Incorrect number of parameters                       |

Responses

Response Example:

    R43|0||OK Successfully removed slice 0 from 1234ABCD

### GAIN

Set the slice gain for a client

    C[D]<seq_number>|audio client <id> slice <index> gain <val>

    <id>          =  the Client ID to modify
    <index>       =  the slice receiver stream to modify the gain.  The receivers are numbered starting with zero (0)
    <val>         =  the new gain value to use - number in the range [0.0, 1.0]

Example:

    C44|audio client 1234ABCD slice 0 gain 0.7

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning                                       |
|--------------|---------|--------------------------------------------------------------|
| 00000000     |         | OK slice <index> gain set to <val> for <id>                  |
| 5000000D     |         | Invalid slice receiver number                                |
| 50000024     |         | No Audio Client found for submitted Client ID (<id>)         |
| 50000025     |         | slice <index> not found in Audio Client (<id>)               |
| 50000026     |         | Gain value not within the required \[0.0,1.0\] range (<val>) |
| 5000002C     |         | Incorrect number of parameters                               |

Responses

Response Example:

    R44|0||OK slice 0 gain set to 0.7 for 1234ABCD

### MUTE

Mute or un-mute the slice for a client

    C[D]<seq_number>|audio client <id> slice <index> mute <val>

    <id>          =  the Client ID to modify
    <index>       =  the slice receiver stream to modify the gain.  The receivers are numbered starting with zero (0)
    <val>         =  1 to mute, 0 to un-mute

Example:

    C44|audio client 0 slice 0 mute 1

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning                               |
|--------------|---------|------------------------------------------------------|
| 00000000     |         | OK slice <index> muted or un-muted for <id>          |
| 5000000D     |         | Invalid slice receiver number                        |
| 50000024     |         | No Audio Client found for submitted Client ID (<id>) |
| 50000025     |         | slice <index> not found in Audio Client (<id>)       |
| 5000002C     |         | Incorrect number of parameters                       |

Responses

Response Example:

    R44|0||OK slice 0 muted for 0

### PAN

Set the slice audio balance (how much audio goes to each ear)

    C[D]<seq_number>|audio client <id> slice <index> pan <val>

    <id>    =  The Client ID to modify
    <index> =  The slice receiver stream to modify.   Slice receivers are numbered starting at 0.
    <val>   =  The value to set balance in the range [0.0, 1.0] where 0.0 is full left and 1.0 is full right.

Example:

    C45|audio client 1234ABCD slice 0 pan 0.4

See [Response Format](SmartSDR_TCPIP_API#Response_Format "wikilink")
for details on the format of the response messages from the radio

| Hex Response | Message | Debug Output / Meaning                                 |
|--------------|---------|--------------------------------------------------------|
| 00000000     |         | OK slice <index> pan set to <val> for <id>             |
| 5000000D     |         | Invalid slice receiver (<index>)                       |
| 50000024     |         | No Audio Client found for submitted Client ID (<id>)   |
| 50000025     |         | slice <index> not found for <id>                       |
| 50000027     |         | Pan value not within required \[0.0, 1.0\] range <val> |
| 5000002C     |         | Incorrect number of parameters                         |

Responses

Response Example:

    R45|0||OK slice 0 pan set to 0.4 for 1234ABCD
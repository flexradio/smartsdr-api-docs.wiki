## SmartSDR TCP/IP API

The SmartSDR TCP/IP API performs the following functions:

1.  Issuing [commands](#Command-Format "wikilink") to the radio
2.  Querying the radio for status
3.  Receiving streaming [status information](#Status-Format "wikilink")
    from the radio
4.  Locating radios via the discovery protocol

The command API is accessed using a TCP/IP socket connection to port
4992 of the radio. To locate radios on the local network, use the
[discovery protocol](Discovery-Protocol "wikilink")

## SmartSDR TCP/IP Command Protocol

### Command Prologue

Upon connecting to the client port, SmartSDR will provide the version
number of the interface and the client handle identifier. Both of these
are provided each time the client connects to the radio.

#### VERSION

Protocol version is sent from the radio to the client to notify the
client of the protocol version to be used.

    V<d.e.a.b>

    V          = indicates version information
    <d.e.a.b>  = major version number in decimal '.' minor version number in decimal '.' a '.' b

Example:

    V1.0.0.0

The 'a' and 'b' numbers are developers discretion and are subject to
change without notice. Generally, no decisions should be made on these
numbers.

#### HANDLE

The handle provided by the radio is a 32-bit hexadecimal number that
uniquely identifies this client connection. It will subsequently be sent
to the the client, along with handles of other clients, to denote which
clients executed actions that triggered [status
responses](#Status-Format "wikilink"). Handle Information (from radio to
client):

    H<handle>

    H         = indicates that the handle follows
    <handle>  = 32-bit hexadecimal handle

Example:

    H6F4EC23D

### Command Format

Once the connection is established, the client may begin sending
commands to the radio. Commands follow a general ASCII format. Command
format (from client to radio):

    C[D]<seq_number>|command<terminator>

    C             = indicates a command
    D             = optional D after the C requests verbose debug output for this command execution which is returned in the response
    <seq_number>  = numeric, up to 32-bits
    <terminator>  = 0x0D, 0x0A, or 0x0D 0x0A

### Response Format

All commands receive responses from the radio. One and only one response
will be sent for each command received by the radio. The response is
tied to the command by the sequence number supplied by the client. This
sequence number will be echoed back to the client in the response. The
client should check the hex response to determine if the command issued
was successful. A zero (0) value indicates success. Any other value
represents a failure of the command to execute. The response value is
unique and provides insight into the failure mode. It is recommended
that any decisions that are made in the client based on a response
should use the hexadecimal response to make the decisions. Response
Format (from radio to client):

    R<seq_number>|<hex_response>|Message[|Debug output]

    <seq_number>   = numeric, up to 32-bits -- echoed from the command sent from the client
    <hex response> = ASCII hexadecimal number (32-bit) return value (see table below for possibilities)
    <message>      = response value for parsing
    <debug output> = optional debug free-format text to assist in application development.

It is generally not recommended that the debug output be parsed by
computer to extract information since the debug output could change at
any time.

A list of responses can be found on the
[known_responses](Known-API-Responses "wikilink") page.

### Status Format

Objects in the radio will send out status when they are changed. To find
out about objects, the client must have either subscribed to status for
the object ot controlled the object first (in which case an automatic
subscription is entered on the client's behalf). Status messages are
asynchronous and can be sent to the client at any time. Status Format
(from radio to client):

    S<handle>|<message>

    <handle>    = the handle of the client that triggered the update (or 0 for a command line/system change)
    <message>   = status value for parsing

The period character is used as a decimal separator independent of
locale. A detailed list of status responses can be found in [SmartSDR
Status Responses](SmartSDR-Status-Responses "wikilink")

### Message Format

Messages from the radio can be emitted to the client to let the client
know about various status changes, alarms, etc. inside the radio.
Messages are generally free format and also have a 32-bit message number
so that they may be trapped by the client and displayed differently if
appropriate. Message Format (from radio to client):

    M<message_num>|<message_text>

    <message_num>    = 32-bit hexadecimal number where bits 24-25 contain the severity of the message (0=Informational, 1=Warning, 2=Error, 3=Fatal Error)
    <message_text>   = text to show operator if this message should be displayed

If command A is executed before command B, all status reported by
command A will be sent before the first status reported by command B.

A detailed list of messages can be found in [SmartSDR
Messages](SmartSDR-Messages "wikilink")

## SmartSDR TCP/IP Commands

-   [amplifier](TCPIP-amplifier "wikilink") → register and control
    amplifier clients
-   [antenna-list](TCPIP-antenna-list "wikilink") → retrieve a list of
    available antennas
-   [atu](TCPIP-atu "wikilink") → antenna tuner commands
-   [audio client](TCPIP-audio-client "wikilink") → Add/Remove/Set
    Gain/Pan of Slices for each client
-   [client](TCPIP-client "wikilink") → identify, register or make
    changes to client settings
-   [cw](TCPIP-cw "wikilink") → make changes to the CW keyer or CW mode
    parameters
-   [cwx](TCPIP-cwx "wikilink") → send CW with ASCII characters and
    update/play the CW macros
-   [dax](TCPIP-dax "wikilink") → control DAX subsystem, subscribe to
    audio or I/Q samples
-   [display pan](TCPIP-display-pan "wikilink") → creation and control
    of panadapter displays
-   [display panf](TCPIP-display-panf "wikilink") → creation and
    control of panafall displays
-   [dvk](TCPIP-dvk "wikilink") → record, preview, play back and manage
    Digital Voice Keyer (DVK) recordings
-   [eq](TCPIP-eq "wikilink") → adjust RX or TX equalizer
-   [file](TCPIP-file "wikilink") → file upload interface for updating
    the radio, importing settings and loading waveforms
-   [filt](TCPIP-filt "wikilink") → adjust slice receiver filter
    settings
-   [info](TCPIP-info "wikilink") → get radio information such as model
    and serial number
-   [interlock](TCPIP-interlock "wikilink") → adjust transmitter
    interlock settings, TX1/2/3 outputs, timeouts, etc.
-   [keepalive](TCPIP-keepalive "wikilink") → enable or disable the
    TCP/IP channel keepalive system
-   [memory](TCPIP-memory "wikilink") → update and display memories
-   [message](TCPIP-message "wikilink") → display an important message
    on client systems
-   [meter](TCPIP-meter "wikilink") → control or list meters in radio
-   [mic](TCPIP-mic "wikilink") → adjust mic settings or change mic
    source
-   [mixer](TCPIP-mixer "wikilink") → adjust audio mixer settings
-   [name](TCPIP-name "wikilink") → identify the name of the current
    client program
-   [ping](TCPIP-ping "wikilink") → inform the keep-alive mechanism
    that the client remains active
-   [profile](TCPIP-profile "wikilink") → save, load or get info on
    transmit or global profiles
-   [preamp](TCPIP-preamp "wikilink") → adjust preamplifier settings on
    an SCU
-   [radio](TCPIP-radio "wikilink") → adjust radio name or callsign or
    change GPS parameters
-   [read_mclpower](TCPIP-read-mclpower "wikilink") → read power in dBm
    from attached Mini-Circuits USB Power Meter
-   [remote_audio](TCPIP-remote-audio "wikilink") → control audio to a
    remote client
-   [slice](TCPIP-slice "wikilink") → creation or manipulation of slice
    receivers
-   [spot](TCPIP-spot "wikilink") → create, modify, remove spots that
    show up on the Panadapter
-   [stream](TCPIP-stream "wikilink") → create or remove radio data
    streams (for use in DAX, for exmaple)
-   [sub](TCPIP-sub "wikilink") → creation of status subscriptions to
    objects
-   [scu](TCPIP-scu "wikilink") → manipulation of Spectrum Capture
    Units (SCUs) including preamplifiers, etc.
-   [tnf](TCPIP-tnf "wikilink") → create/save/adjust tracking notch
    filter (TNF) settings
-   [trace](TCPIP-trace "wikilink") → return results of a command trace
-   [transmit](TCPIP-transmit "wikilink") → adjust transmitter settings
    including mic levels, monitor levels, vox settings, power and tune
    settings
-   [unsub](TCPIP-unsub "wikilink") → removal of status subscriptions
    to objects
-   [version](TCPIP-version "wikilink") → report versions of radio
    firmware that are currently running
-   [waveform](TCPIP-waveform "wikilink") → register and control
    waveforms
-   [xmit](TCPIP-xmit "wikilink") → place or remove the radio from
    transmit
-   [xvtr](TCPIP-xvtr "wikilink") → create, remove or adjust
    transverter settings
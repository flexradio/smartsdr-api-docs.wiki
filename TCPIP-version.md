Retrieve versions of different software components in the radio and
report them.

    C[D]<seq_number>|version

Example:

    C1|version

See [Response Format](SmartSDR-TCPIP-API#Response_Format "wikilink")
for details on the format of the response messages from the radio

Responses are a series of name-value pairs separated by a number sign
character ("#") such as:
<name>=<value>\#<name>=<value>\#<name>=<value>...

Response Example:

    R1|0|SmartSDR-MB=0.6.0.2#PSoC-MBTRX=1.3.1.6#PSoC-MBPA100=1.0.0.0#FPGA-MB=0.6.0.0

In this example, the components listed are:

| Software Component | Software Component Description \|+Software Components in MICROBURST (FLEX-6000) platform |
|--------------------|:-----------------------------------------------------------------------------------------|
| SmartSDR-MB        | SmartSDR software running on the MICROBURST main CPU                                     |
| PSoC-MBTRX         | Software running on the system supervisor PSoC part                                      |
| PSoC-PA100         | Software running on the 100W power amplifier board                                       |
| FPGA-MB            | FPGA bitstream version                                                                   |
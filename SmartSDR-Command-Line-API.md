The SmartSDR command line API exists for local debugging of the hardware
and/or the SmartSDR Engine software. Commands that are similar between
the Command Line API and TCP/IP API use the same Engine functions to
complete the commands.

### General Functions

-   [b](command-b "wikilink") → display banner
-   [cls](command-cls "wikilink") → clear screen
-   exit → terminate SmartSDR application
-   [help](command-help "wikilink") → request a list of commands
-   [?](command-help "wikilink") → *see help*

### SmartSDR Commands

-   [chain](command-chain "wikilink") → control or display signal chain
    details
-   [client](command-client "wikilink") → control clients
-   [display](command-display "wikilink") → add/remove or control
    displays
-   [filt](command-filt "wikilink") → adjust DSP filters in signal
    chains
-   [fdx](command-fdx "wikilink") → control foundation receivers
-   [fpga](command-fpga "wikilink") → read or write FPGA registers
-   [meter](command-meter "wikilink") → control metering functions
-   [mmx](command-mmx "wikilink") → display status of mini-mixer
    receivers
-   [scu](command-scu "wikilink") → control signal capture units
-   [sleep](command-sleep "wikilink") → sleep for one second
-   [slice](command-slice "wikilink") → control slice receivers
-   [stream_stat](command_stream_stat "wikilink") → view status of
    in-bound streams (from FPGA)
-   [sub](command-sub "wikilink") → add subscription to data updates
-   [sum](command-sum "wikilink") → enable or disable summing
-   [trace](command-trace "wikilink") → ?
-   [unsub](command-unsub "wikilink") → remove subscription to data
    updates
-   [version](command-version "wikilink") → report software version
    number

### Hardware Commands

SmartSDR runs on multiple hardware platforms and the commands for these
platforms varies. Here is a list of the commands that are used on the
MICROBURST hardware platform:

-   [ad9122](command-ad9122 "wikilink") → control or display DAC
    settings
-   [ad9467](command-ad9467 "wikilink") → control or display ADC
    settings
-   [ad9512](command-ad9512 "wikilink") → control or display master
    clock settings
-   [adau1761](command-adau1761 "wikilink") → control or display CODEC
    settings
-   [adl5201](command-adl5201 "wikilink") → control or display
    preamp/exciter settings
-   [alc](command-alc "wikilink") → read ALC ADC
-   [date](command-date "wikilink") → display the current date
-   [eeprom](command-eeprom "wikilink") → read or write the EEPROM
-   [fpga_raw_check](command_fpga_raw_check "wikilink") → run an
    Ethernet check on data from FPGA to daVinci
-   [gpio](command-gpio "wikilink") → read or write GPIO lines on the
    daVinci
-   [i2c](command-i2c "wikilink") → execute raw I2C transfers
-   [init](command-init "wikilink") → write factory values to EEPROM
-   [io](command-io "wikilink") → read or write directly from or to
    daVinci memory
-   [log](command-log "wikilink") → adjust logging function
-   [m24c64](command-m24c64 "wikilink") → read or write the TRX EEPROM
-   [psoc](command-psoc "wikilink") → control or display PSoC settings
-   [pa_relay](command_pa_relay "wikilink") → control relays on the PA
    board
-   [spi](command-spi "wikilink") → execute raw SPI transfers
-   [time](command-time "wikilink") → display the current time
-   [trx_relay](command_trx_relay "wikilink") → control relays on the
    TRX board

[colors](colors "wikilink")
The SmartSDR command line API exists for local debugging of the hardware
and/or the SmartSDR Engine software. Commands that are similar between
the Command Line API and TCP/IP API use the same Engine functions to
complete the commands.

### General Functions

-   [b](Command-b "wikilink") → display banner
-   [cls](Command-cls "wikilink") → clear screen
-   exit → terminate SmartSDR application
-   [help](Command-help "wikilink") → request a list of commands
-   [?](Command-help "wikilink") → *see help*

### SmartSDR Commands

-   [chain](Command-chain "wikilink") → control or display signal chain
    details
-   [client](Command-client "wikilink") → control clients
-   [display](Command-display "wikilink") → add/remove or control
    displays
-   [filt](Command-filt "wikilink") → adjust DSP filters in signal
    chains
-   [fdx](Command-fdx "wikilink") → control foundation receivers
-   [fpga](Command-fpga "wikilink") → read or write FPGA registers
-   [meter](Command-meter "wikilink") → control metering functions
-   [mmx](Command-mmx "wikilink") → display status of mini-mixer
    receivers
-   [scu](Command-scu "wikilink") → control signal capture units
-   [sleep](Command-sleep "wikilink") → sleep for one second
-   [slice](Command-slice "wikilink") → control slice receivers
-   [stream_stat](Command_stream_stat "wikilink") → view status of
    in-bound streams (from FPGA)
-   [sub](Command-sub "wikilink") → add subscription to data updates
-   [sum](Command-sum "wikilink") → enable or disable summing
-   [trace](Command-trace "wikilink") → ?
-   [unsub](Command-unsub "wikilink") → remove subscription to data
    updates
-   [version](Command-version "wikilink") → report software version
    number

### Hardware Commands

SmartSDR runs on multiple hardware platforms and the commands for these
platforms varies. Here is a list of the commands that are used on the
MICROBURST hardware platform:

-   [ad9122](Command-ad9122 "wikilink") → control or display DAC
    settings
-   [ad9467](Command-ad9467 "wikilink") → control or display ADC
    settings
-   [ad9512](Command-ad9512 "wikilink") → control or display master
    clock settings
-   [adau1761](Command-adau1761 "wikilink") → control or display CODEC
    settings
-   [adl5201](Command-adl5201 "wikilink") → control or display
    preamp/exciter settings
-   [alc](Command-alc "wikilink") → read ALC ADC
-   [date](Command-date "wikilink") → display the current date
-   [eeprom](Command-eeprom "wikilink") → read or write the EEPROM
-   [fpga_raw_check](Command_fpga_raw_check "wikilink") → run an
    Ethernet check on data from FPGA to daVinci
-   [gpio](Command-gpio "wikilink") → read or write GPIO lines on the
    daVinci
-   [i2c](Command-i2c "wikilink") → execute raw I2C transfers
-   [init](Command-init "wikilink") → write factory values to EEPROM
-   [io](Command-io "wikilink") → read or write directly from or to
    daVinci memory
-   [log](Command-log "wikilink") → adjust logging function
-   [m24c64](Command-m24c64 "wikilink") → read or write the TRX EEPROM
-   [psoc](Command-psoc "wikilink") → control or display PSoC settings
-   [pa_relay](Command_pa_relay "wikilink") → control relays on the PA
    board
-   [spi](Command-spi "wikilink") → execute raw SPI transfers
-   [time](Command-time "wikilink") → display the current time
-   [trx_relay](Command_trx_relay "wikilink") → control relays on the
    TRX board

[colors](colors "wikilink")
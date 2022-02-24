The SmartSDR command line API exists for local debugging of the hardware
and/or the SmartSDR Engine software. Commands that are similar between
the Command Line API and TCP/IP API use the same Engine functions to
complete the commands.

### General Functions

-   [b](command_b "wikilink") → display banner
-   [cls](command_cls "wikilink") → clear screen
-   exit → terminate SmartSDR application
-   [help](command_help "wikilink") → request a list of commands
-   [?](command_help "wikilink") → *see help*

### SmartSDR Commands

-   [chain](command_chain "wikilink") → control or display signal chain
    details
-   [client](command_client "wikilink") → control clients
-   [display](command_display "wikilink") → add/remove or control
    displays
-   [filt](command_filt "wikilink") → adjust DSP filters in signal
    chains
-   [fdx](command_fdx "wikilink") → control foundation receivers
-   [fpga](command_fpga "wikilink") → read or write FPGA registers
-   [meter](command_meter "wikilink") → control metering functions
-   [mmx](command_mmx "wikilink") → display status of mini-mixer
    receivers
-   [scu](command_scu "wikilink") → control signal capture units
-   [sleep](command_sleep "wikilink") → sleep for one second
-   [slice](command_slice "wikilink") → control slice receivers
-   [stream_stat](command_stream_stat "wikilink") → view status of
    in-bound streams (from FPGA)
-   [sub](command_sub "wikilink") → add subscription to data updates
-   [sum](command_sum "wikilink") → enable or disable summing
-   [trace](command_trace "wikilink") → ?
-   [unsub](command_unsub "wikilink") → remove subscription to data
    updates
-   [version](command_version "wikilink") → report software version
    number

### Hardware Commands

SmartSDR runs on multiple hardware platforms and the commands for these
platforms varies. Here is a list of the commands that are used on the
MICROBURST hardware platform:

-   [ad9122](command_ad9122 "wikilink") → control or display DAC
    settings
-   [ad9467](command_ad9467 "wikilink") → control or display ADC
    settings
-   [ad9512](command_ad9512 "wikilink") → control or display master
    clock settings
-   [adau1761](command_adau1761 "wikilink") → control or display CODEC
    settings
-   [adl5201](command_adl5201 "wikilink") → control or display
    preamp/exciter settings
-   [alc](command_alc "wikilink") → read ALC ADC
-   [date](command_date "wikilink") → display the current date
-   [eeprom](command_eeprom "wikilink") → read or write the EEPROM
-   [fpga_raw_check](command_fpga_raw_check "wikilink") → run an
    Ethernet check on data from FPGA to daVinci
-   [gpio](command_gpio "wikilink") → read or write GPIO lines on the
    daVinci
-   [i2c](command_i2c "wikilink") → execute raw I2C transfers
-   [init](command_init "wikilink") → write factory values to EEPROM
-   [io](command_io "wikilink") → read or write directly from or to
    daVinci memory
-   [log](command_log "wikilink") → adjust logging function
-   [m24c64](command_m24c64 "wikilink") → read or write the TRX EEPROM
-   [psoc](command_psoc "wikilink") → control or display PSoC settings
-   [pa_relay](command_pa_relay "wikilink") → control relays on the PA
    board
-   [spi](command_spi "wikilink") → execute raw SPI transfers
-   [time](command_time "wikilink") → display the current time
-   [trx_relay](command_trx_relay "wikilink") → control relays on the
    TRX board

[colors](colors "wikilink")
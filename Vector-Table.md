## General

* Vector table is setup in:
  * `asf4/{board}/gcc/gcc/startup_{board}.c`
* Functions (CMSIS compliant?) are defined and default to `Dummy_Handler`
* Can override in code by simply defining new implementation.
  * For example, add a `NMI_Handler` function in code and it will get called for NMI (non-maskable interrupt)

## I2C Sercom
* A single interrupt, to the NVIC, is generated per sercom.
  * `SERCOM0_Handler`
  * `SERCOM1_Handler`
  * `SERCOM2_Handler`
  * etc
* A sercom configured for I2C target will generate an interrupt on:
  * `DRDY` - data ready
  * `AMATCH` - address match
  * `PREC` - stop
  * `ERROR` - error
* Use bits in `Sercom.INTFLAG` to check interrupt source
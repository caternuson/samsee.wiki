* Some registers are protected from writes unless I2C interface is disabled first.
  * Can only be written if `CTRLA.ENABLE = 0` to disable
  * `CTRLA` except `CTRLA.ENABLE` and `CTRLA.SWRST`
  * `CTRLB` except `CTRLB.ACKACT` and `CTRLB.CMD`
  * `BAUD`
  * `ADDR`
* Select mode using `CTRLA.MODE`
  * `0x04` = I2C target (i2cs)
  * `0x05` = I2C controller (i2cm)
* Configure address match using `CTRLB.AMODE`
  * seems optional, default `MASK` mode is OK
* Set address and address mask `ADDR.ADDR` and `ADDR.ADDRMASK`
* Enable interrupts using `INTENSET`
* Some registers are protected from writes unless I2C interface is disabled first.
  * `CTRLA.ENABLE = 0` to disable
  * protected registers: `CTRLA`, `CTRLB`, `BAUD`, `ADDR`
* Select mode using `CTRLA.MODE`
  * `0x04` = I2C target (i2cs)
  * `0x05` = I2C controller (i2cm)
* Configure address match using `CTRLB.AMODE`
  * seems optional, default `MASK` mode is OK
* Set address and address mask `ADDR.ADDR` and `ADDR.ADDRMASK`
* Enable interrupts using `INTENSET`
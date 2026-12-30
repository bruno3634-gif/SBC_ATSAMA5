# ADR-0001 · USB power and data roles

Accepted on 2026-12-28 from the owner's design direction. The initial concepts included several port configurations.

Keep USB-C for input power and USB device data. Use the USB2514B hub for two USB-A host ports. OTG and additional ports require a new decision. Maintain 3.3 V logic and keep 5 V away from processor PIOs.

Review the USB-C input path and both host power paths separately. Trace the implementation in [POWER](../../SBC/POWER.kicad_sch), [MPU](../../SBC/MPU.kicad_sch), [GPIO_USB](../../SBC/gpio_usb.kicad_sch) and [Interfaces](../../SBC/interfaces.kicad_sch) at `e3b2f2f`.

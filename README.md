# DIY Neck Fan

My old neck fan stopped working, so I'm building my own. It has two 50mm fans, a custom PCB, and one button that cycles through off, speed 1, speed 2, and speed 3. It runs on a 2000mAh LiPo that charges over USB-C.

This is my first electronics project.

## How it works

A Seeed XIAO ESP32-C3 reads the button and sends a PWM signal to an AO3400A MOSFET, which switches the fans on and off really fast to control their speed. The LiPo goes through a slide switch to the XIAO (which also charges it) and to an Adafruit MiniBoost, which bumps the 3.7V up to 5V for the fans. A 1N5819 diode across the fans protects the MOSFET.

## Schematic

![Schematic](neck-fan.svg)

## Firmware

The code is in `neckfan.ino`. Button on D1, fan PWM on D10. Speeds are 0, 120, 180, and 255 out of 255. When the fans start from off they run at full power for a moment so they don't stall.

Upload with Arduino IDE using the XIAO_ESP32C3 board.

## Building it

1. Order the PCB from JLCPCB.
2. Solder the MOSFET, resistors (100Ω and 100k), and diode first, then the JST socket, switch, button, MiniBoost, and XIAO.
3. Solder the fan wires: red to +5V, black to FAN_NEG.
4. Check the battery plug polarity before plugging it in.
5. Upload the code.
6. Print the band and press-fit everything in.

## BOM

| Part | Qty | Price | Vendor |
|---|---|---|---|
| Seeed XIAO ESP32-C3 (3-pack) | 1 | $16.99 | Amazon |
| Sunon MF50100V2-1000U-A99 5V 50mm fan | 2 | $6.63 | [Digi-Key](https://www.digikey.com/en/products/detail/sunon-fans/MF50100V2-1000U-A99/9863643) |
| ETWOWUP 3.7V 2000mAh LiPo (4-pack) | 1 | $23.99 | [Amazon](https://www.amazon.com/ETWOWUP-Rechargeable-Integrated-Protection-Development/dp/B0H9H61783) |
| Adafruit MiniBoost 5V 1A | 1 | $3.95 | [Digi-Key](https://www.digikey.com/en/products/result?keywords=1528-4654-ND) |
| AO3400A MOSFET | 10 | $0.32 | [Digi-Key](https://www.digikey.com/en/products/detail/alpha-omega-semiconductor-inc/AO3400A/1855772) |
| 1N5819 diode | 10 | $0.20 | [Digi-Key](https://www.digikey.com/en/products/detail/taiwan-semiconductor-corporation/1N5819/7357079) |
| JST S2B-PH-K-S socket | 5 | $0.12 | [Digi-Key](https://www.digikey.com/en/products/result?keywords=455-1719-ND) |
| Resistor kit | 1 | $9.99 | [Amazon](https://www.amazon.com/dp/B072BL2VX1) |
| Tactile buttons | 1 | $8.59 | [Amazon](https://www.amazon.com/dp/B01MRP025V) |
| Slide switches | 1 | $5.39 | [Amazon](https://www.amazon.com/dp/B07RTJDW27) |
| 26 AWG wire kit | 1 | $14.02 | Amazon |
| LED kit (for testing) | 1 | $2.95 | [Digi-Key](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4202/10130501) |
| Custom PCB (5 boards) | 1 | $22.00 | JLCPCB |
| 3D printed band | 1 | $0 | printed at home |

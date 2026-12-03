# Third-party parts (v0.01, 2026-12-02)

These parts keep their own licences. CC BY-NC-ND 4.0 (LICENSE.md) does not apply to them.

| File | What | Licence |
|---|---|---|
| UnoTester/font5x7.h | Classic 5x7 font from Adafruit GFX (glcdfont.c), Copyright (c) 2013 Adafruit Industries | BSD licence (notice kept in the file) |
| UnoTester/qrenc.cpp, qrenc.h | QR code tables and method after Project Nayuki's QR Code generator | MIT licence |
| UnoTester/images.h, `OPTIBOOT_HEX` | Optiboot bootloader image for the ATmega328P, from the Arduino AVR core. Stored as data and written onto each Uno (the same bootloader a Uno ships with); not linked into the ESP32 program | GPL v2; source at https://github.com/Optiboot/optiboot |
| Compiled images of UnoAgent, UnoFinal (images.h, agent_smd.h) and R4Agent (r4image.h) | Built with the Arduino AVR and Renesas cores; the cores' parts in these images | Arduino core licences (LGPL 2.1) |

The ESP32 sketch is built with the Espressif Arduino-ESP32 core (Apache 2.0 / LGPL parts); the core itself is not included here.

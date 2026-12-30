# ECDL v3 control firmware

Arduino firmware for the external-cavity diode laser (ECDL) v3 controller. The three sketches are independent; select the one that matches the installed hardware, not simply the highest version number.

## Firmware index

| Sketch | Role and status |
| --- | --- |
| [v1](v3-software-v1/v3-software-v1.ino) | Existing display and ADC monitoring controller with the legacy TEC serial interface. Retained for installations using that hardware. |
| [v2](v3-software-v2/v3-software-v2.ino) | Retrofit controller with integrated PTC10K-CH temperature interlock. Implemented; the recorded retrofit was in progress and full bench verification was outstanding. |
| [Standalone PTC interlock](PTC-voltage-interlock/PTC-voltage-interlock.ino) | Independent interlock for the separate PTC10K-CH hardware, with its own pinout. Not interchangeable with the integrated v2 controller. |

## Documentation

- [v2 design and retrofit guide](v3-software-v2/v3-software-v2-retrofit-guide.md): hardware-specific design, wiring and commissioning reference.
- [v2 retrofit logbook](v3-software-v2/v3-software-v2-retrofit-logbook.md): recorded bench progress, including outstanding verification.

## Build checks

The [compile workflow](.github/workflows/compile-sketches.yml) checks each sketch independently on pushes and pull requests using the Arduino AVR Uno target (`arduino:avr:uno`) with Adafruit ADS1X15 and LiquidCrystal I2C libraries. The v2 retrofit guide records Nano builds for that hardware. The standalone interlock uses bundled AVR APIs.

Compilation is not hardware validation. Consult the matching hardware documentation and recorded commissioning status before use; a successful CI build does not establish safe operation or replace bench verification.

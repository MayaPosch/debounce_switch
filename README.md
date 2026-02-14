# Debounce Board

This is a KiCad 9 project for a simple hardware switch debounce solution. It uses a six-channel Schmitt trigger to provide hysteresis, along with JST XH connectors for connecting the switches and the ciruitry that uses the debounced signals.

<img src="switch_debounce_render.jpg" alt="Board render">

## Board dimensions

Total board dimensions are: 43 x 46.5 mm.

## BOM

1. 1x CD40106 Hex Schmitt Trigger (SOIC)
2. 7x 1 uF 0805 MLCC
3. 6x 22k 0805 resistor
4. 6x 51k 0805 resistor
5. 6x 0805 diode
6. 7x JST XH 2 male, vertical
7. 1x JST XH 6 male, verticlal

See full BOM in the `bom/ibom.html` listing, along with component positions.



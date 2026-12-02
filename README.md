<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="JS Blender: Turn a blender on and off, with sound and animation"></p>

A small practice page made by Carlos Mora in May 2021 to learn how JavaScript handles functions, sounds and images. Clicking the blender's button turns it on or off.

> **Status:** finished in 2021. Kept as an archive; not maintained.

<p align="center">
  <img src="img/licuadoraApagada.png" height="220" alt="Blender switched off">
  <img src="img/licuadoraEncendida.gif" height="220" alt="Blender running">
</p>

## What it does

- Shows a blender drawing with a clickable button area.
- On click, switches between an "off" image and an animated "on" GIF by toggling a CSS class.
- Plays a button click sound and loops the motor sound while the blender is on.
- Stops the motor sound and rewinds it when the blender is turned off.

## Stack

HTML, CSS and plain JavaScript. No dependencies.

## Run it

Untested since 2021. The audio paths start with `/`, so serve the folder from its root instead of opening the file directly:

```bash
python -m http.server 8000
# then open http://localhost:8000/licuadora.html
```

## Structure

```
licuadora.html   the page
css/             layout and the on/off background images
js/motor.js      on/off state and sound control
img/             off image and running GIF
sonidos/         button and motor sounds
```

## Credits

Carlos Mora.

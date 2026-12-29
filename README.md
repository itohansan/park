# Park

A 3D portfolio you can walk through. Move a character around a small park and click the signs to open my projects.

**Live demo:** https://park-drab.vercel.app/

![A low-poly park with hedges, trees, a fountain, project signs and a small character on the path](docs/screenshot.png)

## Features

- 3D scene loaded from a glTF model, with shadows and a camera that follows the character
- Walk with the arrow keys or W, A, S and D
- Project signs that grow when you point at them and open a details panel when you click
- Background music and sound effects, with a mute button

## Built with

- JavaScript, HTML and CSS, with no build step
- [Three.js](https://threejs.org/) for the scene
- [GSAP](https://gsap.com/) for animation
- [Howler.js](https://howlerjs.com/) for sound

## Run it locally

The browser needs a local web server to load the model.

```bash
git clone https://github.com/itohansan/park.git
cd park
npx serve
```

Open the address it prints. The libraries load from a CDN, so you need an internet connection.

## Known issues

- There are no touch controls for phones yet.

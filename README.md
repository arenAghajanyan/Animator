# Animator

**Live app: https://arenaghajanyan.github.io/Animator/**

Animator turns small programs into animated drawings. You write a `draw`
function in a Gleam-like language, and the app runs it and animates the lines it
returns. It's my CS 61A project, with extensions of my own on top.

This repository holds the built site that GitHub Pages serves (`index.html`,
`app.mjs` and `animator.css`).

## Write any word with spinning circles

Type a word of up to 12 letters, digits or spaces in the box under the drawing
menu and press **Write it**. A chain of rotating circles, each spinning on the
tip of the one before, traces the whole word in one continuous stroke.

How it works:

1. Each letter comes from a small single-stroke font built into the app.
2. All the strokes are joined into one closed path, as if the pen never lifts.
3. The path is sampled at 1000 moments, and a discrete Fourier transform turns
   those samples into circles: big, slow ones for the overall shape and small,
   fast ones for corners and details.
4. The app keeps the biggest circles (about 40 per letter) and writes ordinary
   code for a new drawing, so you can read it, edit it and replay it.

There is also a **python** example in the drawing menu that writes "Python"
the same way.

## Other features

- **Pan and zoom:** drag to move, scroll or pinch to zoom, double-click or ⌖ to
  recentre.
- **Playback:** pause and play, change the speed (including backward), and
  replay. Replay also sweeps the shape slider from 0 to 100 at the speed
  slider's speed, so drawings that use it as time play out on their own.
- **A shape slider for every drawing:** for drawings that ignore it, the slider
  reveals their lines one by one.
- **Colours:** one colour, a gradient across the drawing, a gradient along it,
  or a rainbow.
- **Drawings are saved in your browser.** Any drawing except the built-in
  examples can be deleted with the 🗑 button next to the menu.

## Built with

[Gleam](https://gleam.run) compiled to JavaScript, the
[Lustre](https://hexdocs.pm/lustre/) web framework, and
[CodeMirror](https://codemirror.net) for the code editor.

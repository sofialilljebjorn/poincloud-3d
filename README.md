# Audio-Reactive Blob

A TouchDesigner project featuring a 3D point cloud blob that moves and deforms
in response to music/audio input. It works with both video and still images as
the source for the point cloud.

## About

This project uses [TouchDesigner](https://derivative.ca/) to create a generative
visual — a 3D point cloud "blob" that reacts to sound, driven by audio analysis
(e.g. CHOPs reacting to frequency/amplitude) to animate the blob's movement and
shape in real time. The point cloud can be generated from either a video feed
or a static image, making the effect flexible depending on the source material.

## Files

```
.
├── ramo_de_flor.toe   # Main TouchDesigner project file
└── README.md
```

## Requirements

- [TouchDesigner](https://derivative.ca/download) (Non-Commercial or licensed version)
- An audio input source (microphone, audio file, or line-in) for the reactive effect
- A video or image source to generate the point cloud from

## How to run

1. Install TouchDesigner if you don't have it yet.
2. Open `ramo_de_flor.toe`.
3. Set your video or image source for the point cloud generation.
4. Make sure your audio input device is set correctly inside the project.
5. Press play and enjoy the blob reacting to the music.

## Notes

- `.toe` is TouchDesigner's native project file format.

# CS 330 Computational Graphics and Visualization

## Final Project: Topiary Garden 3D Scene

For my final project I built a 3D topiary garden in C++ and OpenGL. It's based on a 2D image of a garden. The scene has a spiral topiary made from five stacked tori with a cone on top, two ball topiaries (a sphere on a cylinder trunk), a box hedge along the back, and a gravel ground plane. It uses five textures, four point lights with Phong shading, and a camera you can fly around with the keyboard and mouse.

**Files in this repository**
- `CS330_FinalProject.zip` is the full 3D scene project: source code, shaders, textures, and the macOS executable
- `CS330 Design Decisions.docx` explains my design choices, how navigation works, and the custom functions I wrote

**Controls:** WASD to move, Q up, E down, mouse to look around, scroll to change speed, P for perspective, O for orthographic, Esc to quit.

I built this on a Mac, so the ZIP has a macOS executable instead of a Windows .exe. Build steps are in the README.txt inside the ZIP.

## Reflection

### How do I approach designing software?

This project taught me to start by breaking something big into small, simple pieces. Before I wrote any code I looked at the garden image and asked what basic shapes each object really was. A spiral topiary turned into a cylinder, five tori, and a cone. A ball topiary is just a sphere on a stick. That habit of breaking things down is the main design skill I'm taking with me.

My process was pretty consistent: plan the shapes from the image, build one object at a time, check it from a few camera angles, then move on. I also designed for reuse. When I needed two ball topiaries, I wrote one function that takes a position and size instead of copying the code. I'll use that same approach on future work, whether it's code or planning an IT project. Figure out the parts first, then build things so they can be reused.

### How do I approach developing programs?

A new strategy for me was keeping the main render function short. Each object gets its own function, so RenderScene reads like a list of what's in the garden. I also put my tuning values, like tiling, light colors, and material settings, in clearly labeled spots so I could adjust them quickly.

Iteration was a big part of this. Every milestone built on the one before it. First I got the shapes placed, then I added the camera, then textures, then lighting. Each step showed problems I couldn't see before. Textures looked stretched until I set the tiling on every shape. One light setting turned pixels black until I tracked it down to a pow(0, 0) in the shader. Getting it to build on my Mac taught me a lot about compiler flags and library architectures too. By the end I was testing after every small change instead of writing a lot and hoping it worked.

### How can computer science help me in reaching my goals?

For school, this class gave me a real understanding of how graphics actually get drawn: coordinates, transformations, textures, lighting, and cameras. It also made the math from my linear algebra course click, since matrices are behind every move, rotate, and scale in the scene.

For my career, I'm aiming for IT project management or systems administration. I won't be writing OpenGL every day, but the skills carry over. Breaking a big problem into parts, building in steps, and troubleshooting when something breaks are things I do every day in aircraft maintenance and will keep doing in IT. Visualization is useful too. Being able to model a system or show data visually makes it a lot easier to explain things to a team or a client.

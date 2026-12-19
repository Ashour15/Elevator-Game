# Elevator Game

## Getting Started

This is a 2d game I've built for my college project. The game idea is inspired by a very old classic game called Dilbert Desktop Games.

### Linux

Install the dependencies:

```
sudo apt-get install libglu1-mesa-dev freeglut3-dev mesa-common-dev
```

Compile and run:

```
g++ main.cpp -o firstOpenGlApp -lglut -lGLU -lGL
./firstOpenGlApp
```

### macOS

OpenGL and GLUT come with macOS, so nothing extra needs to be installed. You only need the Xcode Command Line Tools (`xcode-select --install`).

Compile and run:

```
clang++ main.cpp -o firstOpenGlApp -framework GLUT -framework OpenGL
./firstOpenGlApp
```

## Built With

* [OpenGl](https://www.opengl.org/) -  cross-platform application programming interface for rendering 2D and 3D vector  graphics

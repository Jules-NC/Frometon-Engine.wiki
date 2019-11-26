### 1. Dependencies:
**For the moment, the system is only tested on Ubuntu 18.04**

You'll need to download and install the following to build Frometon-Engine:
* [Xorg-dev](https://packages.ubuntu.com/search?keywords=xorg-dev)
  - `sudo apt-get install xorg-dev`
* [OpenGL](https://www.opengl.org/) [VERIFY WICH ONE]
  - Deb: `sudo apt-get install libgl1-mesa-dev` or/and `apt-get install libgles2-mesa-dev`
* [GLFW](https://www.glfw.org/)
  - Version 3 only
  - Deb: `sudo apt-get install libglfw3-dev`
* [GLEW](http://glew.sourceforge.net/) [MAYBE]
  - Deb: `sudo apt-get install libglew-dev`
* [GLM](https://glm.g-truc.net/0.9.9/index.html) [MAYBE++]
  - Deb: `sudo apt-get install libglm-dev`
* [assimp](http://www.assimp.org/)
  - Deb: `sudo apt-get install libassimp-dev`

### 2. Cloning Frometon-Engine in Git:

```
git clone --recursive https://github.com/Jules-NC/Frometon-Engine.git
cd Frometon-Engine
```
### 3. Download the additional libs and files (Textures, etc.)

`./install_base.sh `

### 4 Building Frometon-Engine (SLOW)
**Using gcc:**

```
mkdir build && cd build
cmake ../
make
```

### 5 Running the programm
**In `build/src`, run the programm** `./Frometon-Engine`


## Build Frometon in Release Mode (Optimized):
**Using gcc:**

```
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
```

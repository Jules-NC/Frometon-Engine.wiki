### Dependencies:
**For the moment, the system is only tested on Ubuntu 18.04**

You'll need to download and install the following to build Citra:

* [OpenGL](https://www.opengl.org/) [VERIFY WICH ONE]
  - Deb: `apt-get install libgl1-mesa-dev` or/and `apt-get install libgles2-mesa-dev`
* [GLFW](https://www.glfw.org/)
  - Version 3 only
  - Deb: `apt-get install libglfw3-dev`
* [GLEW](http://glew.sourceforge.net/) [MAYBE]
  - Deb: `apt-get install libglew-dev`
* [GLM](https://glm.g-truc.net/0.9.9/index.html) [MAYBE++]
  - Deb: `apt-get install libglm-dev`
* [assimp](http://www.assimp.org/)
  - Deb: `apt-get install libassimp-dev`

### Cloning Frometon-Engine in Git:

```
git clone https://github.com/Jules-NC/Frometon-Engine.git
cd Frometon-Engine
```

### Building Frometon-Engine:

**Using gcc:**

```
mkdir build && cd build
cmake ../
make
```

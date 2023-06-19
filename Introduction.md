# Try2Engine: 2D/3D Game Engine!

Cross-platform open-source 2D/3D game engine. </br>
Licensed under GPLv3 (and will continue to be), hence using it as a template or basis for other projects is permitted. </br>
All libraries utilized in this project must be royalty free.
 

## <a name="currentState">Current state</a>
![image](https://github.com/DMitev11/Try2Engine/assets/53034548/b9bd5f8b-231e-494c-90de-1e7157e93b12)

Create a window, create a renderer, load an image and display it. For now the project demonstrates that it can be used as a skeleton for an expanding project, and provides necessary tools to add game-related modules/logic and build a game on top of it. This project has an out-of-the-box logger ([adapter of 'spdlog', with provided singleton for ease of use](https://github.com/DMitev11/Try2Engine/blob/main/engine/logger/logger.h)), [GUI library](#externalDependencies) to create your own windows and widgets ([layers](https://github.com/DMitev11/Try2Engine/blob/main/engine/gui/core/gui_layer.h) and [event-driven layer stack](https://github.com/DMitev11/Try2Engine/blob/main/engine/utils/layer_stack.h)), input and more. </br>

Write your own application, using 'engine' module as you base and create a 2D game, or follow the 2D renderer implementation to implement a wrapper, facade or an adapter of a 3D rendering library, such as DirectX, Vulkan, or OpenGL/WebGL, maybe implement a 3D physics system, such as BulletPhysics, PhysX etc., write game-related logic and you can have a game.

This project is currently in its earliest stage of construction. 

module | description 
------ | -----------
Window | [Initialize](https://github.com/DMitev11/Try2Engine/blob/721056cc9a8829e80c231eba92ce9ac9e3a7478b/engine/window/sdl_window.h#L58) window process library ([SDL3](#externalDependencies)), create a [window object](https://github.com/DMitev11/Try2Engine/blob/main/engine/window/window.hpp). Create multiple windows and terminate(destroy) a window of your choice, or shutdown windowing library
Renderer | [Initialize](https://github.com/DMitev11/Try2Engine/blob/721056cc9a8829e80c231eba92ce9ac9e3a7478b/engine/window/sdl_window.h#L58) 2D rendering  library ([SDL3](#externalDependencies)), create a renderer and a [renderer object](https://github.com/DMitev11/Try2Engine/blob/main/engine/render/render.hpp). Buffer 2D images for rendering, render a frame or clear renderer to prepare for a new frame.
Logger | [Statically emit 'Engine' and 'Client'(application) messages](https://github.com/DMitev11/Try2Engine/blob/721056cc9a8829e80c231eba92ce9ac9e3a7478b/engine/logger/logger.h#L328) with different levels (critical->error->warning and so on), or create a new logger with N quantity of sinks, pattern for each sink and more.
GUI | Wrapper of [ImGui](#externalDependencies). Create an application and add a [layer stack](https://github.com/DMitev11/Try2Engine/blob/main/engine/utils/layer_stack.h) and attach [GUI layers](https://github.com/DMitev11/Try2Engine/blob/main/engine/gui/core/gui_layer.h) to it - each layer can have 0...n amount of [windows/widgets](https://github.com/DMitev11/Try2Engine/blob/main/engine/gui/widgets/example_widget.cpp), sequentially updated
Input | (Create an input system)[https://github.com/DMitev11/Try2Engine/blob/main/engine/input/input.hpp], initialize it ([and/or the external library its based on](#externalDependencies)) and poll it. Input polling results in an emitted event per each capture input, from all implemented [types of input](https://github.com/DMitev11/Try2Engine/blob/main/engine/input/sdl_input.cpp). Add or remove a controller, when a gamepad device(or similar) is connected to the running system.
Loader | [Load images](https://github.com/DMitev11/Try2Engine/blob/main/engine/loader/sdl_loader.h) to renderable textures.

CMake Flag| variations | description
--------- | ---------- | -----------
WITH_SDL  | TRUE/FALSE | Build SDL3 based implementations in the project. There are a lot of facade and adapter implementations in the different source modules currently, due to which the majority of the project would require this flag to be 'TRUE' to build and run. You could still build a separate executable with this set to 'FALSE', ex. using only the 'Logger'. </br> Recommended 'TRUE'
WITH_IMGUI | TRUE/FALSE | Required to build the currently implemented GUI in the project. </br> Recommended 'TRUE'
WITH_SDL_IMAGE | TRUE/FALSE | Build the project with image loading with [SDL_image](https://github.com/libsdl-org/SDL_image). Strictly related to SDL2/3, and hard to build and run under Linux. </br> Recommended 'FALSE'
WITH_STB | TRUE/FALSE | Another image loading external library, currently implemented in the loader. Versatile, lighter and easier to build and run. </br> Recommended 'TRUE'
WITH_BOX2D | TRUE/FALSE | Includes BOX2D build dependencies and includes. Used in 'Try1' for now, later to be abstracted in a 'game/physics' module. </br> Recommended 'TRUE'


### <a name="externalDependencies"></a> External dependencies

module | library  | description
-------| -------- | ------ 
Window | [SDL3](https://github.com/libsdl-org/SDL) | Initialize and create a window. Hook input, renderer, audio and others
2D Renderer | [SDL3*](https://github.com/libsdl-org/SDL)| 2D images, textures, sprites, and in the future - tilemaps
3D Render | ?? (TBD) | Render 3D meshes, models, skeletons and or more
Audio | ?? (TBD) | Play and mix audio queues on demand
2D Asset loading | [STB_image](https://github.com/nothings/stb) [SDL_Image](https://github.com/libsdl-org/SDL_image) | Image loading 
Input | [SDL3](https://github.com/libsdl-org/SDL) | Polling data sent from input devices; Connect/Disconnect, create and destroy controllers
Logger | [spdlog](https://github.com/gabime/spdlog) | Logging messages, errors and more  
GUI | [ImGui](https://github.com/ocornut/imgui) | GUI for in-engine windows and widgets (object properties, settings modifications and others)
Tests | [gtest](https://github.com/google/googletest) | Testing of modules and logic
Build Tool | [CMake](https://cmake.org/) | Building project on different platforms (tested on Linux Mint and Windows)

**Disclaimer:** All libraries marked with '*' are currently under consideration and another library could be implemented for the same purpose, in the near future. Discarding the implementation of the marked libraries is hardly improbable, but not unprohibited


### **Build and run**
- `Windows (tested on Windows 11):` </br>
    Requires a pre-installed CMake(3.15 and above) and a C++ compiler (ex. MSVC, GCC) with C++17 support. </br>
    1. Choose a configuration - *Debug* or *Release*
    2. Run its corresponding batch file - **GenerateAndBuild<Debug/Release>X64.bat** , located in the root folder of the project
    3. a: Execute **Run.bat** </br>
       b: Navigate to <u>./build/<Debug/Release></u>, and run **try1.exe**

- `Linux (tested on Linux Mint):` </br>
    Requires a pre-installed CMake, C++ compiler (ex. GCC), X11 (for SDL) and GLFW (for Box2D) toolkit. For ease of use, these are the commands used to retrieve those kits during the development of the project:
    - ``` sudo apt-get install cmake ```
    - ``` sudo apt-get install build-essential ```
    - ``` sudo apt-get install libx11-dev ```
    - ``` sudo apt-get install xorg-dev libglul-mesa-dev ``` 
    1. Choose a configuration - *Debug* or *Release*
    2. Run its corresponding shell script - **GenerateAndBuild<Debug/Release>X64.sh**, located in the root folder of the project
    3. a: Execute **Run.sh** </br>
       b: Navigate to <u>./build/tr1</u>, and run **try1**

### **Philosophy and how to contribute?**
Project with modular architecture. </br>
Every module in the project should be implemented with the intend that its libraries could change in the future. </br>
This project adheres to the principle that every module should be initially implemented as an **adapter**, **facade**, **template** or a similar structural and creational patterns. This approach enables the internals of each module to evolve independently, while the code that utilizes each module remains unchanged. </br>
_*Creational*_ patterns are up to personal preference. </br>
All libraries should be either **vendored** (and added as submodules) or fetched in a `CMake` configuration file
 
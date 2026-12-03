# Zoo Management Simulator

A C++17 and SFML game where you build a zoo, place paths and habitats, and manage its animals and visitors.

![Starting zoo map with habitat, animal, path and inventory controls](docs/zoo-starting-map.jpg)

## Build and run

Install a C++17 compiler and CMake 3.16 or newer. CMake uses an installed SFML 2.6.2 or fetches it during configuration. Building SFML from source on Linux also requires its system development libraries, which are listed in the [CI setup](.github/actions/install-linux-deps/action.yml).

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
cd build
./oop
```

With a multi-config generator, run the executable from its configuration directory, such as `build/Release/`. Run the game from the executable directory so it can find its images and font. Use the mouse to select items from the game menus and place them in the zoo.

The game implementation lives in [src/](src/) and [include/](include/). The original assignment checklist is in [docs/coursework.md](docs/coursework.md).

See the [v0.3 release](https://github.com/MihaiPMC/zoo-management-sim/releases/tag/v0.3) for the original release notes and packaged builds.

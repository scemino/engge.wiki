## On Windows

You'll need first to install `vcpkg` and then install the dependencies.
Don't be afraid, it's normal it will take a long long time.

```shell
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.sh
./vcpkg integrate install
vcpkg install sfml:x64-windows freetype:x64-windows glew:x64-windows sdl2:x64-windows glm:x64-windows
```

Clones the repo:
```shell
git clone --recurse-submodules https://github.com/scemino/engge.git
```

Then go in the repo and start to configure `cmake`:
```shell
cmake -E make_directory build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE="C:/vcpkg/scripts/buildsystems/vcpkg.cmake" -DVCPKG_BIN_DIR="c:/vcpkg/installed/x64-windows/bin"
```

And build:
```shell
cmake --build . --config Release
```

## On Linux

Install the dependencies:
```shell
sudo apt-get update
sudo apt-get install -y \
build-essential       \
gcc-10                \
g++-10                \
libsfml-dev           \
libxmu-dev            \
libxi-dev             \
libgl-dev             \
libglew-dev           \
libsdl2-dev           \
libglm-dev
```

Clones the repo:
```shell
git clone --recurse-submodules https://github.com/scemino/engge.git
```

Then go in the repo and start to configure `cmake`:
```shell
cmake -E make_directory build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
```

And build:
```shell
cmake --build . --config Release
```

## On macOS

Install the dependencies:
```shell
brew install glew sdl2 glm sfml
```

Clones the repo:
```shell
git clone --recurse-submodules https://github.com/scemino/engge.git
```

Then go in the repo and start to configure `cmake`:
```shell
cmake -E make_directory build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
```

And build:
```shell
cmake --build . --config Release
```
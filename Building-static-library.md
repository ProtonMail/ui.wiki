# unix

```bash
mkdir build && cd build
cmake .. -DBUILD_SHARED_LIBS=OFF
make
cp out/libui.a $GOPATH/src/github.com/andlabs/ui/libui_$(GOOS)_$(GOARCH).a
```

# windows

```bash
mkdir build && cd build

# One of these
cmake .. -G "MinGW Makefiles" -DBUILD_SHARED_LIBS=OFF
cmake .. -G "MinGW Makefiles" -DBUILD_SHARED_LIBS=OFF -DCMAKE_C_COMPILER=i686-w64-mingw32-gcc -DCMAKE_CXX_COMPILER=i686-w64-mingw32-g++
cmake .. -G "MinGW Makefiles" -DBUILD_SHARED_LIBS=OFF -DCMAKE_C_COMPILER=x86_64-w64-mingw32-gcc -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++

mingw32-make

cp out/libui.a $GOPATH/src/github.com/andlabs/ui/libui_$(GOOS)_$(GOARCH).a
```

# cross-compiling

For windows, mingw-w64 v5 is needed.
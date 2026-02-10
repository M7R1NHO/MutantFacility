# Mutant Facility (TLP)

Este projeto usa **raylib**.

## Compilar com CMake (recomendado)

### Windows

Você precisa que o **compilador** e a **raylib** sejam do **mesmo "mundo"**:

* **MSVC (Visual Studio)** ⇢ use uma raylib compilada para MSVC (ex.: vcpkg).
* **MinGW** ⇢ use uma raylib compilada para MinGW (ex.: MSYS2).

Este projeto suporta 2 formas de achar a raylib:

1) **Instalada no sistema** (MSYS2/vcpkg/Linux/macOS): o CMake tenta `find_package(raylib)` e `pkg-config`.
2) **Pré-compilada em uma pasta local**: passe `-DRAYLIB_PATH="C:/caminho/da/raylib"` (deve conter `include/` e `lib/`).

Exemplo (raylib em pasta local):

```powershell
cmake -S . -B build -DRAYLIB_PATH="C:/raylib-5.0_win64_mingw-w64"
cmake --build build
```

### Linux/macOS

Instale raylib (ou via vcpkg) e rode:

```bash
cmake -S . -B build
cmake --build build -j
```

## Compilar com Makefile (alternativo)

Se sua raylib não está em um caminho padrão, você pode apontar os paths:

```bash
make RAYLIB_INCLUDE="/c/.../raylib/include" RAYLIB_LIB="/c/.../raylib/lib"
```

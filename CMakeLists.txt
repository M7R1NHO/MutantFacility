cmake_minimum_required(VERSION 3.20)
project(MutantFacility)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

############################################
# Raylib
#
# Este projeto suporta 2 jeitos de achar a raylib:
#
#  1) (Recomendado) raylib instalada no sistema (MSYS2/vcpkg/Linux/macOS)
#     - CMake vai usar find_package(raylib) ou pkg-config.
#
#  2) raylib pré-compilada em uma pasta local (ex.: downloads no Windows)
#     - Passe -DRAYLIB_PATH="C:/caminho/para/raylib" ao configurar.
############################################

# Caminho opcional para raylib pré-compilada
set(RAYLIB_PATH "" CACHE PATH "Caminho para uma instalação/pacote pré-compilado da raylib (deve conter include/ e lib/)")

# Diretórios de include do projeto
set(PROJECT_INCLUDE_DIR "${CMAKE_SOURCE_DIR}/include")

# Arquivos fonte
set(SOURCES
    src/main.cpp
    src/Game.cpp
    src/GameState.cpp
    src/Entities/Planta.cpp
    src/Entities/Drosera.cpp
    src/Entities/Dionaea.cpp
    src/Entities/Nicotiana.cpp
    src/Entities/FRND19.cpp
    src/Entities/Papoula.cpp
    src/Entities/Experimento.cpp
    src/Entities/Paciente.cpp
    src/Systems/SuperiorSystem.cpp
    src/Systems/MapSystem.cpp
    src/Systems/DNASystem.cpp
    src/Systems/ContainmentSystem.cpp
    src/Systems/InventorySystem.cpp
    src/Systems/RecipeSystem.cpp
    src/Systems/TimeSystem.cpp
    src/UI/PlantMenu.cpp
    src/UI/HackingMinigame.cpp
    src/UI/Button.cpp
    src/UI/HUD.cpp
    src/UI/Menu.cpp
    src/UI/UIManager.cpp
    src/Utils/SaveSystem.cpp
    src/Utils/FileManager.cpp
    src/Utils/Statistics.cpp
)

# Criar executável
add_executable(${PROJECT_NAME} ${SOURCES})

# Includes do projeto
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_INCLUDE_DIR})

# Tentar encontrar a raylib
set(_RAYLIB_LINK_OK FALSE)

if (RAYLIB_PATH)
    # Raylib pré-compilada (pasta local)
    target_include_directories(${PROJECT_NAME} PRIVATE "${RAYLIB_PATH}/include")
    target_link_directories(${PROJECT_NAME} PRIVATE "${RAYLIB_PATH}/lib")
    set(_RAYLIB_LINK_OK TRUE)
else()
    # 1) CMake package (MSYS2/vcpkg/etc)
    find_package(raylib CONFIG QUIET)
    if (raylib_FOUND)
        set(_RAYLIB_LINK_OK TRUE)
    else()
        # 2) pkg-config (Linux/macOS)
        find_package(PkgConfig QUIET)
        if (PkgConfig_FOUND)
            pkg_check_modules(RAYLIB QUIET raylib)
            if (RAYLIB_FOUND)
                target_include_directories(${PROJECT_NAME} PRIVATE ${RAYLIB_INCLUDE_DIRS})
                target_link_directories(${PROJECT_NAME} PRIVATE ${RAYLIB_LIBRARY_DIRS})
                set(_RAYLIB_LINK_OK TRUE)
            endif()
        endif()
    endif()
endif()

if (NOT _RAYLIB_LINK_OK)
    message(FATAL_ERROR "raylib nao foi encontrada.\n\n"
        "Solucoes:\n"
        "  - (Windows + MSYS2) instale: pacman -S mingw-w64-x86_64-raylib\n"
        "  - (Windows) ou configure com: -DRAYLIB_PATH=\"C:/.../raylib\" (pasta com include/ e lib/)\n"
        "  - (Linux) instale raylib e pkg-config (ou use vcpkg).\n")
endif()

# Linkar Raylib (por plataforma)
if (WIN32)
    target_link_libraries(${PROJECT_NAME} raylib winmm gdi32 opengl32)
elseif(APPLE)
    target_link_libraries(${PROJECT_NAME} raylib "-framework IOKit" "-framework Cocoa" "-framework OpenGL")
else()
    target_link_libraries(${PROJECT_NAME} raylib m pthread dl rt X11)
endif()

# Copiar recursos para o diretório de build
if(EXISTS "${CMAKE_SOURCE_DIR}/assets")
  file(COPY "${CMAKE_SOURCE_DIR}/assets" DESTINATION "${CMAKE_BINARY_DIR}")
else()
  message(STATUS "Aviso: pasta assets/ não encontrada; continuando sem copiar recursos.")
endif()

# Instalação
install(TARGETS ${PROJECT_NAME} DESTINATION bin)
cmake_minimum_required(VERSION 3.20)
project(re3android LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Planned dependencies (not wired up yet):
#   dynarmic (A64 JIT), ANGLE (libEGL/libGLESv2), OpenAL Soft, mpg123, SDL2 or GLFW, WebView2
add_executable(loader src/main.cpp)

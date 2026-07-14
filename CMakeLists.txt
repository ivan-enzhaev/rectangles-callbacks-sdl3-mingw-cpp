set(CMAKE_BUILD_TYPE "Debug")
cmake_minimum_required(VERSION 3.21)
project(rectangles-callbacks-sdl3-mingw-cpp)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(SDL3_DIR "C:/libs/SDL3-devel-3.4.12-mingw/lib/cmake/SDL3")
find_package(SDL3 REQUIRED)

add_executable(app)

target_sources(app
PRIVATE
    src/main.cpp
)

target_link_libraries(app PRIVATE SDL3::SDL3)

if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_link_options(app PRIVATE -mconsole)
else()
    target_link_options(app PRIVATE -mwindows)
endif()

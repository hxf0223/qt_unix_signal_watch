cmake_minimum_required(VERSION 3.11.0)

set(VERSION_OUT_DIR "${CMAKE_BINARY_DIR}/gitVersion")
include(3rd/Version.cmake/CMake/Version.cmake)

project(CHS_SDK VERSION ${_VERSION_SEMANTIC}
    LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(Threads REQUIRED)
find_package(Qt5 REQUIRED COMPONENTS Core)

add_subdirectory(qt_unix_signal_watch)

set(APP_NAME "qt_unix_signal_watch_app")
add_executable(${APP_NAME} main.cc)

target_link_libraries(${APP_NAME} PRIVATE
    qt_unix_signal_watch
    Qt5::Core
    Threads::Threads
)

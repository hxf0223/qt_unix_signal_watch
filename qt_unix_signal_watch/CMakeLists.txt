cmake_minimum_required(VERSION 3.10)

set(target_name "qt_unix_signal_watch")

add_library(${target_name} STATIC
    sigwatch.cc
    sigwatch.h
)

set_target_properties(${target_name} PROPERTIES
    AUTOMOC ON
    CMAKE_INCLUDE_CURRENT_DIR ON
)

target_link_libraries(${target_name} PRIVATE
    Qt5::Core
)

target_include_directories(${target_name}
    PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)

export(TARGETS ${target_name} FILE "${CMAKE_CURRENT_BINARY_DIR}/${target_name}Targets.cmake")

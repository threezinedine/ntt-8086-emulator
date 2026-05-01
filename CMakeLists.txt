cmake_minimum_required(VERSION 3.20)

project(NTT8086Emulator)

file(
    GLOB_RECURSE SOURCES
    "src/*.cpp"
)

file(
    GLOB_RECURSE HEADERS
    "inc/*.h"
)

add_executable(
    ${PROJECT_NAME} 
    ${SOURCES} 
    ${HEADERS}
)

target_include_directories(
    ${PROJECT_NAME}
    PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/inc
)
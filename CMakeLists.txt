cmake_minimum_required(VERSION 4.2)

project(BUG_DEMO)

find_package(SDL3 CONFIG REQUIRED)

set(EXE_NAME run)

add_executable(
${EXE_NAME}
    src/main.cpp
)

target_link_libraries(
${EXE_NAME}
    PRIVATE
        SDL3::SDL3
)

# set the output directory for built objects.
# This makes sure that the dynamic library goes into the build directory automatically.
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")

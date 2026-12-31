cmake_minimum_required(VERSION 3.8)
if (TARGET_CPU STREQUAL "x86" AND CMAKE_HOST_SYSTEM_NAME STREQUAL "Linux")
    string(APPEND CMAKE_CXX_FLAGS_INIT " -m32")
endif()
project(utilities LANGUAGES CXX)

# Set compiler options.
if (MSVC)
    add_compile_options(/W4)
else ()
    add_compile_options(-Wall -Wextra -pedantic)
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if (NOT ((TARGET_CPU STREQUAL "amd64" AND CMAKE_SIZEOF_VOID_P EQUAL 8)
      OR (TARGET_CPU STREQUAL "x86" AND CMAKE_SIZEOF_VOID_P EQUAL 4)))
    message(FATAL_ERROR "Unsupported CPU or compiler architecture: ${TARGET_CPU}")
endif()

include_directories(Source)

# Include sub-projects.
add_subdirectory(Source)

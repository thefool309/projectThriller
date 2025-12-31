cmake_minimum_required(VERSION 3.16)
project(projectThriller VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Recursively gather all .cpp files in src/
file(GLOB_RECURSE CORE_SOURCES src/*.cpp)

# Create the library
add_library(projectThrillerCore STATIC ${CORE_SOURCES})

# Add include directories
target_include_directories(projectThrillerCore PUBLIC ${PROJECT_SOURCE_DIR}/include)

# Set C++ standard
target_compile_features(projectThrillerCore PUBLIC cxx_std_20)

# Create executable
add_executable(projectThriller src/main.cpp)

# Link library to executable
target_link_libraries(projectThriller PRIVATE projectThrillerCore)

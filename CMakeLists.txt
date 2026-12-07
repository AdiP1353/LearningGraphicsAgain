cmake_minimum_required(VERSION 3.30)

project(LearningGraphicsAgain LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# GLFW (vendored), skip its docs/tests/examples
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
add_subdirectory(glfw)

# System OpenGL for the basic gl* calls
find_package(OpenGL REQUIRED)

add_executable(LearningGraphicsAgain
    src/main.cpp
)

target_link_libraries(LearningGraphicsAgain PRIVATE
  glfw
  OpenGL::GL
)

# C++ standard compiler flags
target_compile_features(LearningGraphicsAgain PRIVATE cxx_std_23)

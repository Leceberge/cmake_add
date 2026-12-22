cmake_minimum_required(VERSION 3.16)
project(AddDemo LANGUAGES CXX)

add_library(mathlib STATIC src/add.cpp)
target_include_directories(mathlib PUBLIC include)
target_compile_features(mathlib PRIVATE cxx_std_17)

add_executable(calc src/main.cpp)
target_link_libraries(calc PRIVATE mathlib)

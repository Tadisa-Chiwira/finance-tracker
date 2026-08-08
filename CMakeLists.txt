cmake_minimum_required(VERSION 4.1.0) #current version I have
project(finance-tracker LANGUAGES CXX) #project name + language
add_executable(finance-tracker main.cpp) #executable target and no WIN32 because I'm making a command line app not a GUI
set(CMAKE_CXX_STANDARD 17) #setting standard to C++ 17
set(CMAKE_CXX_STANDARD_REQUIRED ON) #required globally
set(CMAKE_CXX_EXTENSIONS OFF) #preventing use of dialects like gnu++17
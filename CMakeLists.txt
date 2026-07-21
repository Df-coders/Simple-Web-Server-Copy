cmake_minimum_required(VERSION 3.20)

project(Simple-Web-Server-Workspace LANGUAGES CXX)

set(SIMPLE_WEB_SERVER_IS_MAIN_PROJECT ON CACHE BOOL "Build examples from workspace root" FORCE)

add_subdirectory(Simple-Web-Server-master)
add_subdirectory(examples)
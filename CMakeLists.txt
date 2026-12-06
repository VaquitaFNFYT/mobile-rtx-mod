cmake_minimum_required(VERSION 3.21)
project(mobile-rtx-mod)

find_package(Geode REQUIRED)

setup_geode_mod(${PROJECT_NAME} SRCS src/main.cpp)

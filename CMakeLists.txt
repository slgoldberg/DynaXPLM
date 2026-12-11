cmake_minimum_required(VERSION 3.12)
project(DynaXPLM VERSION 0.1.0 LANGUAGES CXX)

add_library(DynaXPLM INTERFACE)
add_library(DynaXPLM::DynaXPLM ALIAS DynaXPLM)

target_include_directories(DynaXPLM INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include/DynaXPLM>
)

target_compile_features(DynaXPLM INTERFACE cxx_std_11)

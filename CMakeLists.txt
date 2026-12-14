# Copyright (c) 2025 Eray Ozturk <erayozturk1@gmail.com>
# url github.com/diffstorm
cmake_minimum_required(VERSION 3.14)
project(json_parser LANGUAGES C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Library configuration
add_library(json_parser STATIC
    json_parser.h
    json_parser.c
)

set_target_properties(json_parser PROPERTIES
    C_VISIBILITY_PRESET hidden
    INTERPROCEDURAL_OPTIMIZATION FALSE
)

target_include_directories(json_parser PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)

# C demo
add_executable(demo
    demo.c
)

# C++17 demo
add_executable(demo_cpp
    demo.cpp
)

# Link demo to library
target_link_libraries(demo PRIVATE json_parser)
target_link_libraries(demo_cpp PRIVATE json_parser)

# Google Test configuration
find_package(GTest QUIET)
if(NOT GTest_FOUND)
    include(FetchContent)
    FetchContent_Declare(
        googletest
        URL https://github.com/google/googletest/archive/refs/tags/v1.15.2.zip
    )
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)
endif()
find_package(Threads REQUIRED)

# Test executable
add_executable(json_parser_tests
    json_parser_test.cpp
)

target_link_libraries(json_parser_tests
    PRIVATE
    json_parser
    GTest::gtest
    GTest::gtest_main
    Threads::Threads
)

# Validation Test executable
add_executable(validation_test
    validation_test.cpp
)

target_compile_definitions(validation_test
    PRIVATE
    LARGE_JSON_PATH="${CMAKE_CURRENT_SOURCE_DIR}/large_json_file.json"
)

target_link_libraries(validation_test
    PRIVATE
    json_parser
    GTest::gtest
    GTest::gtest_main
    Threads::Threads
)

enable_testing()
add_test(NAME json_parser_tests COMMAND json_parser_tests)
add_test(NAME validation_test COMMAND validation_test)

# Installation configuration
install(TARGETS json_parser
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    INCLUDES DESTINATION include
)

install(FILES json_parser.h
    DESTINATION include
)

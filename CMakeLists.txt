cmake_minimum_required(VERSION 3.20)
project(fsw_core VERSION 0.1.0 LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(ENABLE_SANITIZERS "Enable ASan and UBSan" ON)

add_library(fsw_warnings INTERFACE)
target_compile_options(fsw_warnings INTERFACE
    -Wall
    -Wextra
    -Wpedantic
    -Werror
    -Wshadow
    -Wconversion
    -Wsign-conversion
    -Wdouble-promotion
    -Wformat=2
    -Wundef
)

if(ENABLE_SANITIZERS)
    target_compile_options(fsw_warnings INTERFACE -fsanitize=address,undefined -fno-omit-frame-pointer)
    target_link_options(fsw_warnings INTERFACE -fsanitize=address,undefined)
endif()

add_executable(fsw_sim src/main.c)
target_include_directories(fsw_sim PRIVATE include)
target_link_libraries(fsw_sim PRIVATE fsw_warnings)
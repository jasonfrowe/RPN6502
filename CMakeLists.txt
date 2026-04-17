cmake_minimum_required(VERSION 3.18)

add_subdirectory(tools)

set(LLVM_MOS_PLATFORM rp6502)
find_package(llvm-mos-sdk REQUIRED)

project(RPN6502_PROJECT C CXX ASM)

add_executable(RPN6502)

rp6502_asset(RPN6502 help src/help.txt)

rp6502_executable(RPN6502 
    DATA file 
    RESET file
)

target_sources(RPN6502 PRIVATE
    src/main.c
)

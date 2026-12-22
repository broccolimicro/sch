# This module is included by the Bok root build.
set(kernel_source "${CMAKE_CURRENT_SOURCE_DIR}/cl/placer.cpp")
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${kernel_source}")
file(READ "${kernel_source}" kernel)
file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/sch")
file(GENERATE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/sch/Kernel.h"
    CONTENT "#pragma once\n\nnamespace sch {\n\nconst string placer_cpp_string = R\"bok_opencl(${kernel})bok_opencl\";\n\n}\n")

set(sources
    sch/CellPlacer.cpp
    sch/CellRouter.cpp
    sch/Constraint.cpp
    sch/Draw.cpp
    sch/Isomorph.cpp
    sch/Placer.cpp
    sch/Segment.cpp
    sch/Subckt.cpp
    sch/Tapeout.cpp
    sch/bitset.cpp
)
add_library(bok_sch STATIC ${sources})
target_include_directories(bok_sch PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_include_directories(bok_sch BEFORE PRIVATE "${CMAKE_CURRENT_BINARY_DIR}")
target_link_libraries(bok_sch PUBLIC bok_interpret_phy bok_phy bok_common)
target_link_libraries(bok_sch PUBLIC OpenCL::OpenCL)

if(BUILD_TESTING)
    set(test_sources
        tests/CellPlacer.cpp
        tests/Isomorph.cpp
        tests/Placer.cpp
    )
    if(test_sources)
        add_executable(bok_sch_test ${test_sources})
        target_include_directories(bok_sch_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_sch_test PRIVATE bok_sch bok_interpret_phy bok_phy bok_common GTest::gtest_main)
        add_test(NAME sch COMMAND bok_sch_test)
    endif()
endif()

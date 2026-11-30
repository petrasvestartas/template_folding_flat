# template_folding_flat: Folded plate structures from flat creases, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/folding_flat: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_folding_flat CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_folding_flat: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/folding/...`, the same path as inside wood.
add_library(template_folding_flat STATIC
    src/templates/folding/conical_fold.cpp
    src/templates/folding/counter_fold.cpp
    src/templates/folding/diagonal_fold.cpp
    src/templates/folding/diamond_mesh.cpp
    src/templates/folding/fold_composition.cpp
    src/templates/folding/fold_mesh.cpp
    src/templates/folding/fold_strips.cpp
    src/templates/folding/folded_frame.cpp
    src/templates/folding/prismatic_fold.cpp
    src/templates/folding/reflex_fold.cpp
    src/templates/folding/single_fold.cpp
    src/templates/folding/triangle_fold.cpp
    src/templates/folding/truncated_pyramid.cpp
)
target_include_directories(template_folding_flat PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_folding_flat PUBLIC $<COMPILE_ONLY:wood_core>)
if(NOT MSVC)
    target_compile_options(template_folding_flat PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_folding_flat REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_FOLDING_FLAT_EXAMPLES
    templates_folding_10_three_hinged_arch
    templates_folding_12_square_fold
    templates_folding_14_pyramid
    templates_folding_15_truncated_pyramid
    templates_folding_16_cross_fold
    templates_folding_19_fold_composition
    templates_folding_1_reflex_fold
    templates_folding_20_triangle_square
    templates_folding_2_diamond_mesh
    templates_folding_34_a_frame
    templates_folding_36_folded_truncated_pyramid
    templates_folding_3_prismatic_fold
    templates_folding_4_folded_barrel
    templates_folding_5_counter_fold
    templates_folding_6_elevated_fold
    templates_folding_7_conical_fold
    templates_folding_8_two_hinged_frame
)
foreach(example IN LISTS TEMPLATE_FOLDING_FLAT_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_folding_flat)
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# Tests
# ═══════════════════════════════════════════════════════════════════════════
# Each throws with what it measured when a check fails; ctest runs them, from this repository's root.
foreach(test IN ITEMS folding_assembly)
    ADD_EXE(${test} tests/${test}.cpp)
    target_link_libraries(${test} PRIVATE template_folding_flat)
    add_test(NAME ${test} COMMAND $<TARGET_FILE:${test}> WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
    set_tests_properties(${test} PROPERTIES LABELS template)
endforeach()

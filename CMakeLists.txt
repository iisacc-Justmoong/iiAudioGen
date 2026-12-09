cmake_minimum_required(VERSION 3.24)
project(iiAudioGen VERSION 0.3.1 LANGUAGES CXX)
set(iiAudioGen_SPDX_LICENSE "Apache-2.0")
include(./cmake/ModuleImports.cmake)






if(PROJECT_IS_TOP_LEVEL AND CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    if(DEFINED ENV{HOME} AND NOT "$ENV{HOME}" STREQUAL "")
        set(CMAKE_INSTALL_PREFIX "$ENV{HOME}/.local/SDK/iiAudioGen" CACHE PATH "Install prefix" FORCE)
    elseif(DEFINED ENV{USERPROFILE} AND NOT "$ENV{USERPROFILE}" STREQUAL "")
        set(CMAKE_INSTALL_PREFIX "$ENV{USERPROFILE}/.local/SDK/iiAudioGen" CACHE PATH "Install prefix" FORCE)
    else()
        message(FATAL_ERROR "Set CMAKE_INSTALL_PREFIX explicitly")
    endif()
endif()

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
include(GenerateExportHeader)
include(CTest)
option(BUILD_SHARED_LIBS "Build iiAudioGen as a shared library" ON)
find_package(Threads REQUIRED)

file(READ runtime/diffusers_worker.py _worker_source)
configure_file(src/Process/WorkerSource.h.in include/iiAudioGen/WorkerSource.h @ONLY)
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS runtime/diffusers_worker.py)
file(GENERATE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/include/iiAudioGen/iiAudioGen.h"
    CONTENT "#pragma once\n#include \"${CMAKE_CURRENT_SOURCE_DIR}/src/iiAudioGen.h\"\n")
file(GENERATE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/include/iiAudioGen/Diffusers.h"
    CONTENT "#pragma once\n#include \"${CMAKE_CURRENT_SOURCE_DIR}/src/Backends/Diffusers.h\"\n")
add_library(iiAudioGen src/iiAudioGen.cpp src/Backends/Diffusers.cpp src/Process/ChildProcess.cpp)
target_link_libraries(iiAudioGen PRIVATE Threads::Threads)
target_include_directories(iiAudioGen PRIVATE
    "${CMAKE_CURRENT_BINARY_DIR}/include/iiAudioGen" "${CMAKE_CURRENT_SOURCE_DIR}/src/Process")
add_library(iiAudioGen::iiAudioGen ALIAS iiAudioGen)
generate_export_header(iiAudioGen
    BASE_NAME IIAUDIOGEN
    EXPORT_FILE_NAME "${CMAKE_CURRENT_BINARY_DIR}/include/iiAudioGen/Export.h")
target_compile_features(iiAudioGen PUBLIC cxx_std_23)
target_include_directories(iiAudioGen PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
if(NOT BUILD_SHARED_LIBS)
    target_compile_definitions(iiAudioGen PUBLIC IIAUDIOGEN_STATIC_DEFINE)
endif()
set_target_properties(iiAudioGen PROPERTIES
    CXX_EXTENSIONS OFF
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN YES
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR})

set(_package_dir "${CMAKE_INSTALL_LIBDIR}/cmake/iiAudioGen")
install(TARGETS iiAudioGen EXPORT iiAudioGenTargets
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})
install(FILES src/iiAudioGen.h src/Backends/Diffusers.h
    "${CMAKE_CURRENT_BINARY_DIR}/include/iiAudioGen/Export.h"
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/iiAudioGen)
install(EXPORT iiAudioGenTargets NAMESPACE iiAudioGen:: DESTINATION "${_package_dir}")
configure_package_config_file(cmake/iiAudioGenConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/iiAudioGenConfig.cmake"
    INSTALL_DESTINATION "${_package_dir}")
write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/iiAudioGenConfigVersion.cmake"
    VERSION ${PROJECT_VERSION} COMPATIBILITY SameMinorVersion)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/iiAudioGenConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/iiAudioGenConfigVersion.cmake"
    DESTINATION "${_package_dir}")
install(FILES README.md DESTINATION ${CMAKE_INSTALL_DATADIR}/iiAudioGen)
install(FILES LICENSE NOTICE DESTINATION ${CMAKE_INSTALL_DATADIR}/iiAudioGen)
install(DIRECTORY docs/ DESTINATION ${CMAKE_INSTALL_DATADIR}/iiAudioGen/docs)
install(FILES runtime/requirements.txt DESTINATION ${CMAKE_INSTALL_DATADIR}/iiAudioGen/runtime)

if(BUILD_TESTING)
    add_test(NAME iiAudioGen.source_layout COMMAND ${CMAKE_COMMAND}
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/source_layout.cmake")
    add_test(NAME iiAudioGen.license COMMAND ${CMAKE_COMMAND}
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}"
        "-DBINARY_DIR=${CMAKE_CURRENT_BINARY_DIR}"
        -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/license.cmake")
    add_test(NAME iiAudioGen.sdk_boundary COMMAND ${CMAKE_COMMAND}
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/sdk_boundary.cmake")
    find_package(Python3 3.10 COMPONENTS Interpreter REQUIRED)
    set(_fixture_root "${CMAKE_CURRENT_SOURCE_DIR}/resources/test-fixtures")
    add_test(NAME iiAudioGen.resource_layout COMMAND ${CMAKE_COMMAND}
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/resource_layout.cmake")
    add_test(NAME iiAudioGen.worker COMMAND "${Python3_EXECUTABLE}" -B
        "${CMAKE_CURRENT_SOURCE_DIR}/tests/test_worker.py"
        "${CMAKE_CURRENT_SOURCE_DIR}/runtime/diffusers_worker.py" "${_fixture_root}")
    set_tests_properties(iiAudioGen.worker PROPERTIES TIMEOUT 30)
    if(UNIX)
        get_filename_component(_test_python_dir "${Python3_EXECUTABLE}" DIRECTORY)
        add_executable(iiAudioGenDiffusersTests tests/diffusers.cpp)
        target_link_libraries(iiAudioGenDiffusersTests PRIVATE iiAudioGen::iiAudioGen)
        add_test(NAME iiAudioGen.diffusers COMMAND iiAudioGenDiffusersTests
            "${_fixture_root}/python fixture" "${_fixture_root}")
        set_tests_properties(iiAudioGen.diffusers PROPERTIES TIMEOUT 30
            ENVIRONMENT_MODIFICATION "PATH=path_list_prepend:${_test_python_dir}")
    endif()
    add_executable(iiAudioGenTests tests/generation.cpp)
    target_link_libraries(iiAudioGenTests PRIVATE iiAudioGen::iiAudioGen)
    target_compile_definitions(iiAudioGenTests PRIVATE
        "IIAUDIOGEN_TEST_FIXTURES=\"${CMAKE_CURRENT_SOURCE_DIR}/resources/model-contract\"")
    set_target_properties(iiAudioGenTests PROPERTIES CXX_EXTENSIONS OFF)
    foreach(_case request unavailable delegation error model)
        add_test(NAME iiAudioGen.${_case} COMMAND iiAudioGenTests ${_case})
        set_tests_properties(iiAudioGen.${_case} PROPERTIES TIMEOUT 10)
    endforeach()
endif()

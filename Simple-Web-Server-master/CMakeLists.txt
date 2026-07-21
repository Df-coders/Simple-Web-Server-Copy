cmake_minimum_required(VERSION 3.20)

# Force vcpkg toolchain if it's not already defined
if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
  set(CMAKE_TOOLCHAIN_FILE "D:/vcpkg/scripts/buildsystems/vcpkg.cmake" CACHE STRING "Vcpkg toolchain file")
endif()

project(Simple-Web-Server LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

option(USE_STANDALONE_ASIO "Use standalone Asio instead of Boost.Asio" OFF)
option(BUILD_TESTING "Build library tests" OFF)
option(BUILD_FUZZING "Build library fuzzers" OFF)
option(USE_OPENSSL "Build OpenSSL-backed examples" ON)

# 区分主工程和子项目
if(NOT DEFINED SIMPLE_WEB_SERVER_IS_MAIN_PROJECT)
    if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
        set(SIMPLE_WEB_SERVER_IS_MAIN_PROJECT ON)
    else()
        set(SIMPLE_WEB_SERVER_IS_MAIN_PROJECT OFF)
    endif()
endif()

# ----------------------------------------
# Library target
# ----------------------------------------
add_library(simple-web-server INTERFACE)

# 只暴露 public headers
target_include_directories(
    simple-web-server INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include/simple-web-server>
)

find_package(Threads REQUIRED)
target_link_libraries(simple-web-server INTERFACE Threads::Threads)

# 项目代码按 /W4（严格警告）编译，但 Boost/Asio 等第三方头文件中的警告完全被抑制。
if(MSVC)
    target_compile_options(simple-web-server INTERFACE
        /external:anglebrackets
        /external:W0
        /analyze:external-
    )
endif()

# ----------------------------------------
# Asio / Boost
# ----------------------------------------
if(USE_STANDALONE_ASIO)
    target_compile_definitions(simple-web-server INTERFACE ASIO_STANDALONE)
    find_package(asio CONFIG QUIET)
    if(TARGET asio::asio)
        target_link_libraries(simple-web-server INTERFACE asio::asio)
    else()
        find_path(ASIO_INCLUDE_DIR asio.hpp REQUIRED)
        target_include_directories(simple-web-server INTERFACE ${ASIO_INCLUDE_DIR})
    endif()
else()
    find_package(Boost 1.70 REQUIRED COMPONENTS system filesystem)
    target_link_libraries(simple-web-server INTERFACE Boost::boost Boost::system Boost::filesystem)
endif()

# ----------------------------------------
# Windows / Apple / OpenSSL
# ----------------------------------------
if(WIN32)
    target_compile_definitions(simple-web-server INTERFACE _WIN32_WINNT=0x0601)
    target_link_libraries(simple-web-server INTERFACE ws2_32 wsock32)
endif()

if(APPLE)
    if(EXISTS /usr/local/opt/openssl)
        set(OPENSSL_ROOT_DIR /usr/local/opt/openssl)
    elseif(EXISTS /opt/homebrew/opt/openssl)
        set(OPENSSL_ROOT_DIR /opt/homebrew/opt/openssl)
    endif()
endif()

if(USE_OPENSSL)
    find_package(OpenSSL QUIET)
endif()

if(OPENSSL_FOUND)
    target_compile_definitions(simple-web-server INTERFACE HAVE_OPENSSL)
    target_link_libraries(simple-web-server INTERFACE OpenSSL::SSL OpenSSL::Crypto)
endif()

# ----------------------------------------
# Tests / Fuzzing
# ----------------------------------------
if(BUILD_TESTING OR BUILD_FUZZING)
    if(BUILD_TESTING)
        enable_testing()
    endif()
    add_subdirectory(tests)
endif()

# ----------------------------------------
# Install (optional)
# ----------------------------------------
install(FILES
    asio_compatibility.hpp
    server_http.hpp
    client_http.hpp
    server_https.hpp
    client_https.hpp
    crypto.hpp
    utility.hpp
    status_code.hpp
    mutex.hpp
    DESTINATION include/simple-web-server
)
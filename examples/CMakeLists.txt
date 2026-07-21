# examples/CMakeLists.txt
# 这个目录依赖上层 Simple-Web-Server-master 定义的 simple-web-server 目标。
# 因为 targets 在同一个 project 内是全局可见的，所以无需 find_package
# ——直接 target_link_libraries 即可引用兄弟目录的 target。

set(EXAMPLE_CXX_FLAGS
    $<$<CXX_COMPILER_ID:MSVC>:/W1 /utf-8 /Zi /Od /WX->
    $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall -Wextra>
)

set(EXAMPLE_DEFINES
    $<$<CXX_COMPILER_ID:MSVC>:_UNICODE UNICODE>
)

function(add_simple_example name)
    add_executable(${name} ${ARGN})
    target_link_libraries(${name} PRIVATE simple-web-server)
    target_compile_options(${name} PRIVATE ${EXAMPLE_CXX_FLAGS})
    target_compile_definitions(${name} PRIVATE ${EXAMPLE_DEFINES})
    set_target_properties(${name} PROPERTIES
        CXX_STANDARD 17
        CXX_STANDARD_REQUIRED ON
        VS_DEBUGGER_WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/../Simple-Web-Server-master"
        DEBUG_POSTFIX d
    )
endfunction()

add_simple_example(http_examples http_examples.cpp)

# 用 TARGET 来判断 OpenSSL 是否可用，而不是 OPENSSL_FOUND 变量。
# CMake 中 target 全局可见，但 add_subdirectory 里的变量有作用域隔离。
if(TARGET OpenSSL::SSL)
    add_simple_example(https_examples https_examples.cpp)
endif()

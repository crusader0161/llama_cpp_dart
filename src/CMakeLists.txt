cmake_minimum_required(VERSION 3.22.1)

project(llama_cpp_dart_wrapper)

# 1. Add llama.cpp. Android stays CPU-only by default because many
# devices do not expose a loadable libOpenCL.so to third-party apps.
add_subdirectory(llama.cpp)

# Build Android shared libraries with 16 KB-compatible load segments.
if (ANDROID)
    foreach(target llama ggml-base ggml ggml-cpu mtmd)
        if (TARGET ${target})
            target_link_options(${target} PRIVATE "LINKER:-z,max-page-size=16384")
        endif()
    endforeach()
endif()

# 2. Define your wrapper library (mtmd)
if (ANDROID)
    find_library(log-lib log)

    add_library(mtmd SHARED
        llama.cpp/tools/mtmd/mtmd.cpp
        llama.cpp/tools/mtmd/mtmd-audio.cpp
        llama.cpp/tools/mtmd/mtmd-image.cpp
        llama.cpp/tools/mtmd/clip.cpp
        llama.cpp/tools/mtmd/mtmd-helper.cpp
        llama.cpp/tools/mtmd/models/cogvlm.cpp
        llama.cpp/tools/mtmd/models/conformer.cpp
        llama.cpp/tools/mtmd/models/dotsocr.cpp
        llama.cpp/tools/mtmd/models/gemma4v.cpp
        llama.cpp/tools/mtmd/models/glm4v.cpp
        llama.cpp/tools/mtmd/models/hunyuanocr.cpp
        llama.cpp/tools/mtmd/models/internvl.cpp
        llama.cpp/tools/mtmd/models/kimivl.cpp
        llama.cpp/tools/mtmd/models/kimik25.cpp
        llama.cpp/tools/mtmd/models/llama4.cpp
        llama.cpp/tools/mtmd/models/llava.cpp
        llama.cpp/tools/mtmd/models/minicpmv.cpp
        llama.cpp/tools/mtmd/models/mobilenetv5.cpp
        llama.cpp/tools/mtmd/models/nemotron-v2-vl.cpp
        llama.cpp/tools/mtmd/models/paddleocr.cpp
        llama.cpp/tools/mtmd/models/pixtral.cpp
        llama.cpp/tools/mtmd/models/qwen2vl.cpp
        llama.cpp/tools/mtmd/models/qwen3vl.cpp
        llama.cpp/tools/mtmd/models/siglip.cpp
        llama.cpp/tools/mtmd/models/step3vl.cpp
        llama.cpp/tools/mtmd/models/whisper-enc.cpp
        llama.cpp/tools/mtmd/models/deepseekocr.cpp
        llama.cpp/tools/mtmd/models/youtuvl.cpp
    )

    # Include directories
    target_include_directories(mtmd PUBLIC
        "${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/include"
        "${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/ggml/include"
        "${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/common"
        "${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/tools/mtmd"
        "${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp/vendor"
        "${CMAKE_CURRENT_SOURCE_DIR}"
    )

    # Link libraries
    target_link_libraries(mtmd 
        PUBLIC 
            llama 
            ggml
            ${log-lib}
    )

    find_package(Threads REQUIRED)
    target_link_libraries(mtmd PRIVATE Threads::Threads)
endif()

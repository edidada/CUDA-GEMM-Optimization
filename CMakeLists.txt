cmake_minimum_required(VERSION 3.28)

project(CUDA-GEMM-Optimization VERSION 0.0.1 LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Target architecture. On a machine with a GPU the default stays "native";
# CI has no GPU, so the workflow passes -DCMAKE_CUDA_ARCHITECTURES=75.
if(NOT DEFINED CMAKE_CUDA_ARCHITECTURES)
    set(CMAKE_CUDA_ARCHITECTURES native)
endif()

add_subdirectory(src)

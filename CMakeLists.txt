cmake_minimum_required(VERSION 3.20)
project(PopokiEngine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(Vulkan REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)

add_executable(PopokiEngine main.cpp)

target_link_libraries(PopokiEngine PRIVATE
    Vulkan::Vulkan
    glfw
    glm::glm
)

if(MSVC)
    target_compile_options(PopokiEngine PRIVATE /W4)
else()
    target_compile_options(PopokiEngine PRIVATE -Wall -Wextra -Wpedantic)
endif()

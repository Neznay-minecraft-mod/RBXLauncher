cmake_minimum_required(VERSION 3.20)
project(RbxLauncher CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded")
include(FetchContent)
FetchContent_Declare(imgui GIT_REPOSITORY https://github.com/ocornut/imgui.git GIT_TAG v1.91.5 GIT_SHALLOW TRUE)
FetchContent_Declare(json URL https://github.com/nlohmann/json/releases/download/v3.11.3/json.tar.xz)
FetchContent_MakeAvailable(imgui json)
add_library(imgui STATIC
  ${imgui_SOURCE_DIR}/imgui.cpp ${imgui_SOURCE_DIR}/imgui_draw.cpp ${imgui_SOURCE_DIR}/imgui_tables.cpp
  ${imgui_SOURCE_DIR}/imgui_widgets.cpp ${imgui_SOURCE_DIR}/backends/imgui_impl_win32.cpp
  ${imgui_SOURCE_DIR}/backends/imgui_impl_dx11.cpp)
target_include_directories(imgui PUBLIC ${imgui_SOURCE_DIR} ${imgui_SOURCE_DIR}/backends)
add_executable(RbxLauncher WIN32 main.cpp)
if(MSVC)
  target_compile_options(RbxLauncher PRIVATE /utf-8 /W3)
  target_compile_options(imgui PRIVATE /utf-8)
endif()
target_link_libraries(RbxLauncher PRIVATE imgui nlohmann_json::nlohmann_json
  d3d11 d3dcompiler dwmapi winhttp gdiplus shlwapi ole32 shell32 uuid user32 gdi32 comdlg32)

cmake_minimum_required(VERSION 3.21)

project(quickdrop VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Let vcpkg supply the dependencies when VCPKG_ROOT is set and the caller did
# not pass -DCMAKE_TOOLCHAIN_FILE themselves.
if(NOT DEFINED CMAKE_TOOLCHAIN_FILE AND DEFINED ENV{VCPKG_ROOT})
  set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
      CACHE FILEPATH "vcpkg toolchain file")
endif()

find_package(Crow CONFIG REQUIRED)                 # crow (header-only HTTP + WebSockets)
find_package(unofficial-libmysql CONFIG REQUIRED)  # MySQL C client
find_package(Threads REQUIRED)

add_executable(quickdrop
  server/main.cpp
  server/config.cpp
  server/db.cpp
  server/static_files.cpp
  server/routes.cpp
)

target_include_directories(quickdrop PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/server")

target_link_libraries(quickdrop PRIVATE
  Crow::Crow
  unofficial::libmysql::libmysql
  Threads::Threads
)

# Crow needs a large object file limit on MSVC (it is header-only and big).
if(MSVC)
  target_compile_options(quickdrop PRIVATE /bigobj /W4)
else()
  target_compile_options(quickdrop PRIVATE -Wall -Wextra)
endif()

# The executable must be started from the project root so it can open
# config/app.env and public/ — see .vscode/tasks.json, which sets the working
# directory for you.

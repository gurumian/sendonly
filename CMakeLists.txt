cmake_minimum_required(VERSION 3.6)
project(sendonly LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)

find_package(PkgConfig REQUIRED)
find_package(Threads REQUIRED)

# GStreamer, WebRTC, JSON-GLib, libsoup
pkg_check_modules(GST REQUIRED
  gstreamer-1.0
  gstreamer-sdp-1.0
  gstreamer-webrtc-1.0
  json-glib-1.0
  libsoup-3.0
)

add_executable(sendonly src/sendonly.cc)
target_include_directories(sendonly PRIVATE ${GST_INCLUDE_DIRS})
target_link_directories(sendonly PRIVATE ${GST_LIBRARY_DIRS})
target_link_libraries(sendonly PRIVATE
  ${GST_LIBRARIES}
  Threads::Threads
  ${CMAKE_DL_LIBS}
)

target_compile_definitions(sendonly PRIVATE __STDC_CONSTANT_MACROS=1)

install(TARGETS sendonly DESTINATION bin)

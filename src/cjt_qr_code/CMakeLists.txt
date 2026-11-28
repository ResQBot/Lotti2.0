cmake_minimum_required(VERSION 3.8)
project(cjt_qr_code)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic -std=c++17)
endif()

# ROS 2 Abhängigkeiten
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(image_transport REQUIRED)

# Externe Bibliotheken finden
find_package(OpenCV REQUIRED)
find_package(PkgConfig REQUIRED)
pkg_check_modules(ZBAR REQUIRED zbar)

# Executable hinzufügen
add_executable(qr_detector_node src/qr_detector.cpp)

# Include-Verzeichnisse verknüpfen
target_include_directories(qr_detector_node PRIVATE
  ${OpenCV_INCLUDE_DIRS}
  ${ZBAR_INCLUDE_DIRS}
)

# Bibliotheken linken
target_link_libraries(qr_detector_node
  ${OpenCV_LIBRARIES}
  ${ZBAR_LIBRARIES}
)
ament_target_dependencies(qr_detector_node
  rclcpp
  sensor_msgs
  cv_bridge
  image_transport
)

# Installation (damit "ros2 run" den Node findet)
install(TARGETS
  qr_detector_node
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()

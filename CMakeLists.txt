cmake_minimum_required(VERSION 3.8)
project(robotiq_85_gripper)

find_package(ament_cmake REQUIRED)

# Description-only package: install the xacros, meshes and rviz config.
install(
  DIRECTORY urdf meshes config
  DESTINATION share/${PROJECT_NAME}
)

ament_package()

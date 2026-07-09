cmake_minimum_required(VERSION 3.5)
cmake_policy(SET CMP0069 NEW)
project(livox_sdk2)

set(CMAKE_CXX_STANDARD 14)

# ament_cmakeを最初に見つける
find_package(ament_cmake REQUIRED)

# ROS (rclcpp / rcl_logging_spdlog) already loads the system libspdlog.so at
# runtime. The SDK used to compile its logging against the bundled
# 3rdparty/spdlog (v1.3.1) header-only copy instead; since spdlog's
# header-only symbols have default visibility, the dynamic linker was
# resolving them against the already-loaded system libspdlog.so (v1.12)
# rather than the ABI they were compiled against. The struct-layout
# mismatch between v1.3.1 and v1.12 corrupted log formatting and crashed
# with std::bad_alloc the first time the SDK logged anything (e.g.
# ParamsCheck::CheckLidarMulticastIp on startup). Building against the
# same system spdlog that ends up loaded avoids the ABI mismatch.
find_package(spdlog REQUIRED)

if (UNIX)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pthread")
endif()

# SDKの本体をビルド
add_subdirectory(sdk_core)

# --- 修正ポイント：インクルードパスのスコープ設定 ---
# livox_lidar_sdk_static に対して、ビルド時とインストール時のパスを別々に設定
target_include_directories(livox_lidar_sdk_static PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include/${PROJECT_NAME}>
)
# ----------------------------------------------

# インストール設定
install(TARGETS livox_lidar_sdk_static
  EXPORT export_livox_sdk2
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
  PUBLIC_HEADER DESTINATION include/${PROJECT_NAME}
  # ament_cmakeの警告(PUBLIC_HEADER)対策
  INCLUDES DESTINATION include/${PROJECT_NAME}
)

# ヘッダーファイルのコピー
install(DIRECTORY include/ DESTINATION include/${PROJECT_NAME})

# エクスポート設定
ament_export_targets(export_livox_sdk2 HAS_LIBRARY_TARGET)
ament_export_include_directories(include/${PROJECT_NAME})
ament_export_libraries(livox_lidar_sdk_static)
ament_export_dependencies(spdlog)

ament_package()
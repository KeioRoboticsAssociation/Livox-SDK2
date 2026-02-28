cmake_minimum_required(VERSION 3.5)
cmake_policy(SET CMP0069 NEW)
project(livox_sdk2)

set(CMAKE_CXX_STANDARD 14)

# ament_cmakeを最初に見つける
find_package(ament_cmake REQUIRED)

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

ament_package()
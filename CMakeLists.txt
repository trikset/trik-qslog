cmake_minimum_required(VERSION 3.16)
project(QsLog VERSION 2.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)

# Dual Qt 5/6 discovery — user can force a version via -DQT_VERSION_MAJOR=6
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core)

# Build options
option(QS_LOG_LINE_NUMBERS "Automatically writes the file and line for each log message" OFF)
option(QS_LOG_DISABLE "Logging code is replaced with a no-op" OFF)
option(QS_LOG_SEPARATE_THREAD "Messages are queued and written from a separate thread" OFF)
option(QS_LOG_IS_SHARED_LIBRARY "Build shared library" ON)
option(QS_LOG_BUILD_TESTS "Build unit tests" OFF)

# Output directories
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/lib)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/lib)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)

# macOS deployment target
if(APPLE)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -stdlib=libc++")
    set(CMAKE_OSX_DEPLOYMENT_TARGET "10.14")
endif()

# Library type (must be set before add_library)
if(QS_LOG_IS_SHARED_LIBRARY)
    set(QS_LOG_LIBRARY_TYPE SHARED)
else()
    set(QS_LOG_LIBRARY_TYPE STATIC)
endif()

# Library sources
set(HEADER_FILES
    QsLog.h
    QsLogDest.h
    QsLogDestConsole.h
    QsLogDestFile.h
    QsLogDestFunctor.h
    QsLogDisableForThisFile.h
    QsLogLevel.h
)

set(SOURCE_FILES
    QsLog.cpp
    QsLogDest.cpp
    QsLogDestConsole.cpp
    QsLogDestFile.cpp
    QsLogDestFunctor.cpp
)

add_library(QsLog ${QS_LOG_LIBRARY_TYPE} ${HEADER_FILES} ${SOURCE_FILES})
target_link_libraries(QsLog PUBLIC Qt${QT_VERSION_MAJOR}::Core)

# Defines (must be after add_library)
if(QS_LOG_LINE_NUMBERS)
    target_compile_definitions(QsLog PRIVATE QS_LOG_LINE_NUMBERS)
endif()
if(QS_LOG_DISABLE)
    target_compile_definitions(QsLog PRIVATE QS_LOG_DISABLE)
endif()
if(QS_LOG_SEPARATE_THREAD)
    target_compile_definitions(QsLog PRIVATE QS_LOG_SEPARATE_THREAD)
endif()
if(QS_LOG_IS_SHARED_LIBRARY)
    target_compile_definitions(QsLog PRIVATE QSLOG_IS_SHARED_LIBRARY)
endif()

# Install
install(TARGETS QsLog
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    RUNTIME DESTINATION bin
)
install(FILES ${HEADER_FILES} DESTINATION include/QsLog)

# Unit tests
if(QS_LOG_BUILD_TESTS)
    enable_testing()
    add_subdirectory(unittest)
endif()
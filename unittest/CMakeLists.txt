set(PROJECTNAME QsLogUnitTest)
project(${PROJECTNAME})

find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Test)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Test)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_INCLUDE_CURRENT_DIR ON)

include_directories(${PROJECT_SOURCE_DIR} ${QsLog_SOURCE_DIR})

# Source files
set(SOURCE_FILES
    TestLog.cpp
    QtTestUtil/SimpleChecker.cpp
    QtTestUtil/TestRegistry.cpp
)

add_executable(${PROJECTNAME} ${SOURCE_FILES})

target_link_libraries(${PROJECTNAME} QsLog Qt${QT_VERSION_MAJOR}::Core Qt${QT_VERSION_MAJOR}::Test)
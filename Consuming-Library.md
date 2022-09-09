We offer two options for using jsonparser with CMake.  
## 1. Built in CMake Install
```
git clone https://github.com/neogulcity/jsonparser
cd jsonparser
cmake -B build -S .
cmake --install ./build
```
  
## 2. Via vcpkg  
Add vcpkg.json and vcpkg-configuration.json to your project.  
  
**vcpkg.json**
```json
{
    "name": "sampleproject",
    "version": "1.0.0",
    "dependencies": [
        "jsonparser"
    ]
}
```
**vcpkg-configuration.json**
```json
{
    "registries": [
        {
            "kind": "git",
            "repository": "https://github.com/neogulcity/vcpkg-registry",
            "baseline": "658878f7954991b9e2b73e88d81e734279fc9986",
            "packages": [
                "jsonparser"
            ]
        }
    ]
}
```
  
## Makefile with CMake
Once you setup properly, find_package() command will be available with jsonparser.  
Here is a sample CMakeLists.txt  
```cmake
cmake_minimum_required(VERSION 3.11)

project(
    SampleProject
    VERSION 1.0.0
    DESCRIPTION "Sample Project for using jsonparser."
    LANGUAGES CXX
)

find_package(jsonparser CONFIG REQUIRED)

add_executable(
    ${PROJECT_NAME}
    ${CMAKE_CURRENT_SOURCE_DIR}/src/main.cpp
)

target_link_libraries(
    ${PROJECT_NAME}
    PRIVATE
    jsonparser::jsonparser
)
```
We offer two options for using library with CMake.  
## 1. Built in Cmake Install
```
git clone https://github.com/neogulcity/jsonparser
cd jsonparser
cmake -B build -S .
cmake --install ./build
```
  
## 2. Via vcpkg  
Add vcpkg.json and vcpkg-configuration.json to your project.  
As vcpkg package dependency you can manage jsonparser with vcpkg.  
  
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
            "baseline": "0dd4003ee45ef1fd25cf7da7aab50b76a8eab2bc",
            "packages": [
                "jsonparser"
            ]
        }
    ]
}
```
  
## Makefile with CMake

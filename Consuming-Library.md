We offer two options for using library with CMake.  
## 1. Built in Cmake Install
```
git clone https://github.com/neogulcity/jsonparser
cd jsonparser
cmake -B build -S .
cmake --install ./build
```
  
## 2. Via vcpkg  
Add vcpkg-configuration.json to your project.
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
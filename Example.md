## Writing example.json
```cpp
#include <fstream>
#include <jsonparser/jsonparser.h>

int main() {
    json config;
    config["version"] = "1.0.0";

    std::string plugins[2] = {"fmt", "spdlog"};
    config["dependencies"] = plugins;

    config["list"]["package1"] = 1;
    config["list"]["package2"] = 2;

    std::ofstream out("example.json");
    out << static_cast<std::string>(config);
    out.close();

    return 0;
}
```
**example.json**
```json
{
    "version": "1.0.0",
    "dependencies": [
        "fmt",
        "spdlog"
    ],
    "list": {
        "package1": 1,
        "package2": 2
    }
}
```
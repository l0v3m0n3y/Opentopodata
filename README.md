# Opentopodata
api for opentopodata.org provides access to elevation data site
# main
```cpp
#include "Opentopodata.h"
#include <iostream>

int main() {
   Opentopodata api;

    auto datasets = api.datasets_list().then([](json::value result) {
        std::cout << result<< std::endl;
    });
    datasets.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```


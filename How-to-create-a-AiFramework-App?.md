**_This section is still under development and the following documentation is showcasing future changes in the structure of AiFramework. They don't exist in the current versions._**

## How do I create an app?
You should first create a base app class that inherits from "ai framework::framework::AppHost" in order to produce a AiFramework application. The drawing(and updating) routine(s) must then be implemented as necessary. You can see a sample of how your class might look by using the code below as an example:

```cpp
// include/my_cool_app.hpp

// C-style guards
#ifndef MY_COOL_APP_HPP
#define MY_COOL_APP_HPP

#include <ai_framework.hpp>

using ai_framework::framework;

// C-style class
struct MyCoolApp : AppHost {
     // optional, will be called when the app first starts up
     void on_start() override {};

     // optional, but useful if you are updating timing stuff
     void on_update() override {};

     // mandatory to implement.
     void on_draw() override {
          // you should draw your components here
     };
}

#endif
```
## How to execute my app?
After developing the app class, you surely want a cool way to display your wonderful app of the future. For this, you must construct an instance of either the "DesktopAppRunner" class (for Windows/Linux) or the "MobileAppRunner" class (for Android) and then call the "set app(const AppHost& app)" setter method. Doing so will allow to run the application by invoking the 'run()' method that the particular runner has implemented.

In a desktop environment, this is how you would do it:

```cpp
// src/app.cpp

#include <ai_framework.hpp>
#include <my_cool_app.hpp>

using ai_framework::framework;

MyCoolApp cool_app;
DesktopAppRunner runner;

int main() {
     runner.set_app(cool_app);
     return runner.run();
}
```

In a mobile environment, especially in Android, I'm implementing a JNI interface between a wrapper class in our Java app and the C++ side. You would mostly do the same, except you won't run the app. Instead, the runner will expose certain additional methods that you may use from your JNI interface.

_Yes, I know. This is not a proper way to execute the application. It will be eventually switched to a different approach._

An example would be this:

```cpp
// app/src/cpp/app_main.cpp

#include <ai_framework.hpp>
#include <my_cool_app.hpp>

// this header would have two methods implemented under the app namespace: init and draw.
// they would be called from JNI. more clarification will be given soon.
#include <app_impl.h>

using ai_framework::framework;

MyCoolApp cool_app;
MobileAppRunner runner;

void app::init() {
     runner.set_app(cool_app);
}

void app::draw() {
     runner.draw();
}
```
# **_This section is still under development and the following documentation is showcasing future changes in the structure of AiFramework. They don't exist in the current versions._**

## How do I create an app?
In order to create a AiFramework app, you firstly need to make a base app class which inherits from `ai_framework::framework::AppHost`, then implement the drawing(and updating) routine(s) accordingly. The following code will show you an example of how your class may look like:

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
After creating the app class, you surely want a cool way to show your future awesome app. For this, you need to make a `DesktopAppRunner` instance if you're using a Desktop platform(Windows/Linux) or `MobileAppRunner` if you're using a Mobile platform(Android), and then you need to call the `set_app(const AppHost& app)` setter method. This will eventually run your application by calling the `run()` method implemented by the specific runner.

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

In a mobile environment, especially in Android, I'm implementing a JNI interface between a wrapper class in our Java app and the C++ side. You would mostly do the same, except you won't run the app. Instead, you will have some new methods exposed by the runner, which can be called from your Java app through the JNI interface.

_Yes, I know. This is not a proper way to run the app. It will be eventually switched to another method._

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
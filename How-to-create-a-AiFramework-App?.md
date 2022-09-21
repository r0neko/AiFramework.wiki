**_This section is still under development and the following documentation is showcasing future changes in the structure of AiFramework. They don't exist in the current versions._**

## How do I create an app?
You should first create a base app class that inherits from `ai_framework::framework::AppBase` in order to produce a AiFramework application. The drawing (and updating) routine(s) must then be implemented as necessary. You can see a sample of how your class might look by using the code below as an example:

```cpp
// include/my_cool_app.hpp

// C-style guards
#ifndef MY_COOL_APP_HPP
#define MY_COOL_APP_HPP

#include <ai_framework.hpp>

// C-style class
struct MyCoolApp : ai_framework::framework::AppBase {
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
After developing the app class, you surely want a cool way to display your wonderful app of the future. For this, you must construct an instance of either the `DesktopAppHost` class (for Windows/Linux) or the `MobileAppHost` class (for Android) and then call the `IAppHost::set_app(std::shared_ptr<AppBase> app)` or `IAppHost::set_app(AppBase* app)` setter method. Doing so will allow to run the application by invoking the `run()` method that the particular host has implemented.

In a desktop environment, this is how you would do it:

```cpp
// src/app.cpp

// notice that we didn't include ai_framework.hpp.
// it is already included by our app's header
#include <my_cool_app.hpp>

using ai_framework::framework;

// this is also accepted. or you can set the app by using the 'set_app' method
DesktopAppHost host(new MyCoolApp);

int main() {
     return host.run();
}
```

In a mobile environment, especially in Android, we are implementing a JNI interface between a wrapper class in our Java app and the C++ side. You would mostly do the same, except you won't `run()` the app from the host. Instead, the host will expose certain additional methods that you may use from your JNI interface.

_Yes, I know. This is not a proper way to execute the application. It will be eventually switched to a different approach._

An example would be this:

```cpp
// app/src/cpp/app_main.cpp

#include <my_cool_app.hpp>

// this header would have one method implemented under the 'app' namespace, more exactly 'draw'
// we would call this from our JNI wrapper whenever we need to render our app.
#include <app_impl.h>

using ai_framework::framework;

MobileAppHost host(new MyCoolApp);

void app::draw() {
     // the run method exposed by the MobileAppHost will handle the initialization and the rendering of the app.
     // this method must be called in every frame.
     host.run();
}
```
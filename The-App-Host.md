# What is an app host?

Simply put, the App Host is a special class that manages your app depending on the platform.

On a desktop platform, it would create a window automatically and render your app there.
On a mobile platform, it would not create a window, but it would directly use the renderer in order to draw your application.

# How do I access the App Host?

If you want to access it from your app, you can use the `std::shared_ptr<ai_framework::framework::IAppHost> app_host` property which is stored publicly in the `ai_framework::framework::AppBase` instance.

**NOTE:** Each platform type has a specific implementation of the app host, so you need to cast to the appropriate type of implementation to use your function.

For example, if you are using a desktop platform and you want to set the window title, you would do the following:

```cpp
auto desktop_host = std::dynamic_pointer_cast<DesktopAppHost>(this->app_host);
if(desktop_host) desktop_host->window->set_title("Hello world!");
```
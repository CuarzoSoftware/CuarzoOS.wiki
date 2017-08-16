We created a list of useful classes for Qt, to let applications take advange of all cool features of CuarzoOS, such as MacOS style blur backgrounds, external topbar, dock, etc.
All you have to do is include the framework's path to your Qt project:<br>

**In the .pro file:**

`INCLUDE += $PWD/path/to/CFramework`
<br><br>

**IMPORTANT!**

If you want to develop a graphical application, you can still use almost all Qt default classes.<br>
There are only two from our framework you **MUST** use:
* [CApplication](CApplication) (_instead of QApplication_)
* [CWindow](CWindow) (_instead of QMainWindow_)

Otherwise the application will not work properly.<br>

The reason is because [CApplication](CApplication) takes care of the IPC with the system applications such as the window manager, and [CWindow](CWindow) is used to let [Crystals](Crystals) identify a wayland surface.

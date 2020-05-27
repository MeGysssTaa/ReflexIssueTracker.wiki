> ## [What is Reflex Boot?](https://github.com/MeGysssTaa/ReflexIssueTracker/wiki/Reflex-Boot)


## 2.2.0
* Reflex Boot will now update **itself automatically**, too! Make sure your JAR is **always** named `reflex-boot.jar`, though, otherwise it won't work!

## 2.1.1
* Fix a console error related to scheduled updates checker on 1.15+ servers.


## 2.1.0
* Reflex Boot will now **automatically** download, install, and load **ProtocolLib** for you in case it's missing prior to Reflex installation. More automation!
* Added **scheduled Reflex updates checker**. Reflex Boot will now look for Reflex updates and install them for you even while the server is running *(in the previous versions, a double-restart was required for an update to be detected and applied)*.

## 2.0.0
* Completely reworked the Reflex Boot workflow. Instead of manually configuring everything and restarting the server 4—5 times, Reflex Boot now requires only two restarts: **(1)** after installing Reflex Boot and **(2)** after successful Reflex installation or *update (optional)*. Reflex Boot will now automatically extract the necessary configuration files and will insert your credentials inside them for you. **Moonlight Libs** are now enabled automatically as well, at runtime right after installation.
* Removed some unnecessary libraries to make Reflex Boot JAR about **500% smaller in size**.

## 1.0.0
* Initial release. **Experimental.**
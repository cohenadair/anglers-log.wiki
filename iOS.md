## Contents
* [Setup](#setup)
* [Xcode](#xcode)
  * [Renaming a source code folder](#rename-source-folder)

## <a name="setup"></a>Setup
* Fork and clone the Anglers' Log repository
* Make sure [Cocoapods](https://guides.cocoapods.org/using/getting-started.html) is installed on your machine
* Run `pod install` on the `anglers-log/ios/` directory
* Open `AnglersLog.xcworkspace`
* Build project

## <a name="xcode"></a>Xcode
#### <a name="rename-source-folder"></a>Renaming a source code folder
1. Close Xcode
2. Rename the desired source code folder(s)
3. Right click `*.xcodeproj` file and click `Show Package Contents`
4. Open `project.pbxproj` in Xcode
5. Find and replace the old folder(s) name with the new folder(s) name

   ![example.png](http://i.imgur.com/ILIOqhg.png)
6. Save
7. Open Xcode
8. If necessary, manually fix new folder(s) paths
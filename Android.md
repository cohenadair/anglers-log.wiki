# Contents
* [Setup](#setup)
* [Adding to the navigation drawer](#adding-navigation)
  * [Icon files](#adding-navigation-icons)
## <a name="adding-navigation-drawer"></a>menu_navigation_drawer.xml
## <a name="adding-navigation-layout-spec"></a>LayoutSpecManager.java
## <a name="adding-navigation-new-files"></a>New files

# <a name="setup"></a>Setup
* Start Android Studio
* Open an existing project
* Select the `anglers-log/android/` directory
* Let Gradle sync
* Build

# <a name="adding-navigation"></a>Adding navigation
### <a name="adding-navigation-icons"></a>Icon files
* Download icons from [Google Icons](https://design.google.com/icons/) and copy to the corresponding `res/` directory.
* If there are no suitable icon on Google, use [Icons8](http://icons8.com/web-app/for/ios7/book) and the `action_bar_maker.sh` in `tools/` to create the correct icon sizes.

### <a name="adding-navigation-drawer"></a>menu_navigation_drawer.xml
* Add the new item to the correct group.

### <a name="adding-navigation-layout-spec"></a>LayoutSpecManager.java
* Add `LAYOUT_` constant.
* Add `case` for the new constant to `layoutSpec(Context, int)`.
* Add the `get` method for the new layout. Follow patterns from similar layouts.

### <a name="adding-navigation-new-files"></a>New files
* Create a master fragment for the new layout (at minimum).
* Create a detail fragment for the new layout (optional).
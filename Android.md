# Contents
* [Setup](#setup)
* [Subclassing UserDefineObject](#subclassing-user-define)
  * [Subclass file](#subclassing-user-define-new-file)
  * [Backup](#subclassing-user-define-backup)
  * [Tests](#subclassing-user-define-tests)
  * [Database](#subclassing-user-define-database)
  * [A note about to-many relationships](#subclassing-user-define-relationships)
* [Adding to the navigation drawer](#adding-navigation)
  * [Icon files](#adding-navigation-icons)
  * [menu_navigation_drawer.xml](#adding-navigation-drawer)
  * [LayoutSpecManager.java](#adding-navigation-layout-spec)
  * [New files](#adding-navigation-new-files)

# <a name="setup">Setup
* Start Android Studio
* Open an existing project
* Select the `anglers-log/android/` directory
* Let Gradle sync
* Build

# <a name="subclassing-user-define">Subclassing UserDefineObject
### <a name="subclassing-user-define-new-file">Subclass file
* New private instance variables and mutators
* For complex subclasses, override and/or update the 
  * `getContentValues()` method to include the new properties
  * `toJson()` method to include the new properties
  * `toKeywordsString()` method to include the new properties
* Make sure JSON importing and exporting work by adding new assertions to `JsonTest.java`
* Add new properties to the cloning constructor
  > Note that if a property is a subclass of `UserDefineObject`, the `ClassName(ClassName obj, keepId)` must be called with `keepId = true` in the object's cloning constructor

* If some data is of type `UserDefineObject` and linked to a separate database table, create manipulation methods for that data rather than create a new instance variable
  * See [`PhotoUserDefineObject`](https://github.com/cohenadair/anglers-log/blob/master/android/app/src/main/java/com/cohenadair/anglerslog/model/user_defines/PhotoUserDefineObject.java) 
* The cloning constructor and `getContentValues()` should manipulate the same number of properties
* Be sure to include **all** constructor variations from [`UserDefineObject.java`](https://github.com/cohenadair/anglers-log/blob/master/android/app/src/main/java/com/cohenadair/anglerslog/model/user_defines/UserDefineObject.java)

### <a name="subclassing-user-define-backup">Backup
* Add the `UserDefineObject(JSONObject jsonObject)` constructor for importing
* Add required code to `JsonImporter.java` to create the new objects from a `JSONObject`
* Add required code to `JsonExporter.java`

### <a name="subclassing-user-define-tests">Tests
* Create new tests if needed
* Update backup tests for new properties added
	
### <a name="subclassing-user-define-database">Database
* Create or update a `Cursor` subclass for the new `UserDefineObject` subclasses
* `LogbookSchema` requires a new table scheme
* `LogbookHelper` requires new or updated table creation
* Add manipulation methods to `Logbook` (see [`Catch` methods](https://github.com/cohenadair/anglers-log/blob/master/android/app/src/main/java/com/cohenadair/anglerslog/model/Logbook.java#L273) as an example)
* If there is a one-to-many relationship (see [below](#subclassing-user-define-relationships)), add a `removeDatabaseProperties()` (see [`Catch.removeDatabaseProperties()`](https://github.com/cohenadair/anglers-log/blob/master/android/app/src/main/java/com/cohenadair/anglerslog/model/user_defines/Catch.java#L578)), and call this method in the `Logbook.remove*()` method
* If the new object has an associated photo(s), 
  * Add it to `QueryHelper.queryPhotos()`.
  * Add it to `PhotoUtils.convertAllPngToJpg()`. This probably isn't necessary, but should be done for completeness. 

### <a name="subclassing-user-define-relationships">A note about to-many relationships
SQLite doesn't directly support storing an array in a single column.  For `UserDefineObject` subclasses that require a collection of some sort (i.e. `Catch` requires a collection of images and a collection of `FishingMethod` objects), a new table should be created and accessed by the `UserDefineObject`

**Example**

The `Catch` class does not have an instance variable for its fishing methods.  Instead, its `getFishingMethods()` and `setFishingMethods()` methods interact directly with the SQLite database.  It reads from a table with `catchId-fishingMethodId` pairs to get all the fishing methods associated with a given catch.

This is the preferred method over concatenating `FishingMethod` id's in a `String`.

# <a name="adding-navigation">Adding navigation
### <a name="adding-navigation-icons">Icon files
* Download icons from [Google Icons](https://design.google.com/icons/) and copy to the corresponding `res/` directory
* If there are no suitable icon on Google, use [Icons8](http://icons8.com/web-app/for/ios7/book) and the `action_bar_maker.sh` in `tools/` to create the correct icon sizes

### <a name="adding-navigation-drawer">menu_navigation_drawer.xml
* Add the new item to the correct group

### <a name="adding-navigation-layout-spec">LayoutSpecManager.java
* Add `LAYOUT_` constant
* Add `case` for the new constant to `layoutSpec(Context, int)`
* Add the `get` method for the new layout. Follow patterns from similar layouts

### <a name="adding-navigation-new-files">New files
* Create a master fragment for the new layout (at minimum)
* Create a detail fragment for the new layout (optional)
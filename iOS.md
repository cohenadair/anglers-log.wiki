# Contents
* [Setup](#setup)
* [Uploading to iTunes Connect](#itunes-connect)
  * [Archive and validate](#archive)
  * [Upload](#upload)
* [TestFlight distribution](#test-flight)
* [Xcode](#xcode)
  * [Renaming a source code folder](#rename-source-folder)
* [Adding user defines](#adding-user-defines)
  * [Core Data stuff](#adding-user-defines-core-data)
  * [CMAConstants.h, .m](#adding-user-defines-constants)
  * [Add new files](#adding-user-defines-files)
  * [CMAUserDefine.m](#adding-user-defines-user-define)
  * [CMAEntry.h](#adding-user-defines-entry-h)
  * [CMAEntry.m](#adding-user-defines-entry-m)
  * [Side menu (navigation drawer)](#adding-user-defines-side-menu)
    * [Add new icon images](#adding-user-defines-side-menu-new-icons)
    * [Storyboard](#adding-user-defines-side-menu-storyboard)
    * [CMASideMenuViewController.m](#adding-user-defines-side-menu-view-controller)
  * [CMAUserDefinesViewController.m](#adding-user-defines-view-controller)
  * [.storyboard](#adding-user-defines-storyboard)
  * [CMAAddEntryViewController.m](#adding-user-defines-add-entry-vc)
  * [Statistical properties](#adding-user-defines-stats)
    * [CMAJournal.m](#adding-user-defines-stats-journal)
  * [CMAJSONReader and CMAJSONWriter](#adding-user-defines-json)
* [Core Data](#core-data)
  * [Adding an entity](#core-data-adding-entity)
    * [.xcdatamodel](#core-data-adding-entity-model)
    * [CMAConstants.h, .m](#core-data-adding-entity-constants)
    * [CMAStorageManager.h, .m](#core-data-adding-entity-storage)
    * [Notes](#core-data-adding-entity-notes)

# <a name="setup"></a>Setup
* Fork and clone the Anglers' Log repository
* Make sure [Cocoapods](https://guides.cocoapods.org/using/getting-started.html) is installed on your machine
* Run `pod install` on the `anglers-log/ios/` directory
* Open `AnglersLog.xcworkspace`
* Build project

# <a name="itunes-connect"></a>Uploading to iTunes Connect
Once the built app is uploaded to iTunes Connect it can be distributed through TestFlight for beta testing, or through the App Store for full release.

### <a name="archive">Archive and validate
1. In Xcode, update the build string
2. Review archive scheme
  * _Product_ > _Scheme_ > _Edit Scheme..._
  * _Archive_
  * _Release_
  * _Close_
3. Create archive
  * Choose _iOS Device_ in the Scheme toolbar (an archive cannot be created from a simulator build)
  * _Product_ > _Archive_
4. Validate
  * In the Archives Organizer, select the new archive
  * Click _Validate_
  * Fix validations issues (if applicable) and validate again

### <a name="upload">Upload
1. In the Archives Organizer, select the archive you want to upload
2. _Submit_
3. If no issues are found, continue to submit

# <a name="test-flight"></a>TestFlight distribution
1. In iTunes Connect, click _Prereleases_
2. Click the version number of the build you want to test
3. Click _TestFlight_ and fill out the form
4. Go back to _Prereleases_ and add testers
5. Submit for review
  * Click _Submit for Beta App Review_
  * When approved, invite external testers

# <a name="xcode"></a>Xcode
### <a name="rename-source-folder"></a>Renaming a source code folder
1. Close Xcode
2. Rename the desired source code folder(s)
3. Right click `*.xcodeproj` file and click _Show Package Contents_
4. Open `project.pbxproj` in Xcode
5. Find and replace the old folder(s) name with the new folder's name

   ![example.png](http://i.imgur.com/ILIOqhg.png)
6. Save
7. Open Xcode
8. If necessary, manually fix new folder(s) paths

# <a name="adding-user-defines"></a>Adding user defines
> Note that this is an annoying process and requires a lot of fine detail.  Code should be refactored in the future to make this process easier.

### <a name="adding-user-defines-core-data">Core Data stuff
See [Core Data](#core-data)

### <a name="adding-user-defines-constants">CMAConstants.h, .m
* Add a new `UDN_` prefixed constant for the new user define

### <a name="adding-user-defines-files">Add new files
* Create the new file in the format `CMAUserDefineName`
* Class must 
  * Conform to the `CMAUserDefineProtocol`
  * Be a subclass of `CMAUserDefineObject`
* See [`CMAWaterClarity`](https://github.com/cohenadair/anglers-log/blob/master/ios/AnglersLog/ApplicationModel/UserDefines/CMAWaterClarity.m) or [`CMAFishingMethod`](https://github.com/cohenadair/anglers-log/blob/master/ios/AnglersLog/ApplicationModel/UserDefines/CMAFishingMethod.m) for starting examples
* If the new class has statistical components it should include
  * `-(void)incStatPropertyName`
  * `-(void)decStatPropertyName`

### <a name="adding-user-defines-user-define">CMAUserDefine.m
* If the new user define _will not_ have it's own view controller, add a condition for it in `-emptyObjectNamed:`
* Add a `NSMutableOrderedSet` property for the new user define

### <a name="adding-user-defines-entry-h">CMAEntry.h
* Add a new property as applicable
```
// single
@property (strong, nonatomic)CMAWaterClarity *waterClarity;

// multiple
@property (strong, nonatomic)NSMutableOrderedSet *fishingMethods;
```

### <a name="adding-user-defines-entry-m">CMAEntry.m
* Add observer for the new user define property in `-addObservers`
* Confirm it is handled properly in `-observeValueForKeyPath:`

### <a name="adding-user-defines-side-menu">Side menu (navigation drawer)
#### <name="adding-user-defines-side-menu-new-icons">Add new icon images
* Use [Google Icons](https://design.google.com/icons/) if possible, fallback on [Icons8](http://icons8.com/)
* Save 100x100 icon to `Images/LargeIcons`
* Save 50x50 icon to `Images/Icons`

#### <name="adding-user-defines-side-menu-storyboard">Storyboard
* Add a new table cell if applicable
> Note that the cell's label text needs to be _exactly_ the same as the declared `UDN_` constant (see [Constant.h, .m](#adding-user-defines-constants)
* Add segue from new side menu cell to either (whichever is applicable)
  1. `CMAUserDefinesViewController` (not the embedded `UINavigationController`)
  2. If the user define requires it's own view controller
    * Create a new view controller
    * Add segue to the new view controller

#### <name="adding-user-defines-side-menu-view-controller">CMASideMenuViewController.m
* Add segue `isEqualToString:` message send to `-userDefineFromSelectedCell`

### <a name="adding-user-defines-view-controller">CMAUserDefinesViewController.m
* Add `else if` statement in `-initNoXView`

### <a name="adding-user-defines-storyboard">.storyboard
* Add the new user define to the _Add Entry_ scene if applicable
* Create necessary segues

### <a name="adding-user-defines-add-entry-vc">CMAAddEntryViewController.m
* Add `CMAEntry` property to `-initializeCellsForEditing`
* Add user define to `-prepareForSegue:sender:`
* Add `CMAEntry` property to `-checkUserInputAndSetEntry:`

### <a name="adding-user-defines-stats">Statistical properties
#### <a name="adding-user-defines-stats-journal">CMAJournal.m
* Stat properties need to be
  * Reset in `-countStatistics`
  * Handled in `-incStatsForEntry:` and `decStatsForEntry:`

### <a name="adding-user-defines-json">CMAJSONReader and CMAJSONWriter
* Handle the new user define in the importing and exporting methods for both the user define and the entry (if applicable)
* For exporting, the entry should only hold the name of the user define, not the entire object

# <a name="core-data">Core Data
### <a name="core-data-adding-entity">Adding an entity
#### <a name="core-data-adding-entity-model">.xcdatamodel
* Add an entity keeping the same naming conventions
* Auto-generate the `NSManagedObject` file, or use an existing file as a template
  * If the new entity is also a new user define, see [Adding user defines](#adding-user-defines)

#### <a name="core-data-adding-entity-constants">CMAConstants.h, .m
* Add a `CDE_` prefixed constant for the new entity

#### <a name="core-data-adding-entity-storage">CMAStorageManager.h, .m
* Add initializer for the new entity; use [existing methods](https://github.com/cohenadair/anglers-log/blob/master/ios/AnglersLog/ApplicationModel/CMAStorageManager.m#L408) as examples
* Add debugging
  * Method to the [debugging section](https://github.com/cohenadair/anglers-log/blob/master/ios/AnglersLog/ApplicationModel/CMAStorageManager.m#L310)
  * Call the new method in `-debugCoreDataObjects:`

#### <a name="core-data-adding-entity-notes">Notes
* Anytime the entity’s initializer method is called, you _must_ delete it from core data if the user, for example, cancels an _Add Entry_ scene
  * Use `-deleteManagedObject:` of `CMAStorageManager` singleton to delete core data objects that are no longer needed
* When making relationship connects, only one end of the relationship needs to be set; the other is set automatically
  * Example: Setting a `CMAImage`'s `entry` property will automatically add it to the `CMAEntry`'s images set
## Description
Tests the different scenarios in which users are upgraded or downgraded to or from Anglers' Log Pro.

## Platforms
iOS and Android

## Setup
Subscriptions are managed using RevenueCat. Their [instructions](https://docs.revenuecat.com/docs/sandbox) are clear and easy to follow for each platform. Note that when testing subscriptions, transactions will show in the Overview section when sandbox data is enabled.

iOS tests need to be done on a real device. Android can use a simulator.

## Test Cases
#### Free to pro with no cloud data; back to free
| Step | Description | Expected Output |
|---|---|---|
| 1 | Login to a new user | You're logged in to the app as a free user |
| 2 | Add one of each entity type (catch, species, etc.) and at least one photo | Entities are added locally, but not to Firebase |
| 3 | Upgrade to pro | Entities added in step 2 are added to Firebase; photo is uploaded |
| 4 | Cancel subscription and wait for it to expire (~10 min) | N/A |
| 5 | Kill and restart the app | Pro features are locked |
| 6 | Repeat step 2 | Entities are added locally, but not to Firebase |

#### Free to pro with cloud data; back to free
| Step | Description | Expected Output |
|---|---|---|
| 1 | Login to a free user that was previously pro; they have cloud data | You're logged in to the app as a free user; none of the cloud data is shown |
| 2 | Add one of each entity type (catch, species, etc.), different from what's in the cloud, and at least one photo | Entities are added locally, but not to Firebase |
| 3 | Upgrade to Pro | Entities added in step 2 are added to Firebase; photo is uploaded; cloud data is now shown |
| 4 | Cancel subscription and wait for it to expire (~10 min) | N/A |
| 5 | Kill and restart the app | Pro features are locked |

#### Pro Users Cross-Platform
| Step | Description | Expected Output |
|---|---|---|
| 1 | On Android upgrade to pro | Pro features are unlocked |
| 2 | On iOS, kill and restart the app | Pro features are unlocked |
| 3 | Cancel the subscription and wait for it to expire (~10 min) | N/A |
| 4 | Kill and restart the app on both platforms | Both platforms have pro features locked |
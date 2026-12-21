[![Release](https://img.shields.io/github/v/tag/Record360/record360-sdk-ios?label=release&style=flat)](https://github.com/Record360/record360-sdk-ios/tags)

Record360 iOS SDK
==================

![Record360 Logo](https://r360-public-media.s3.amazonaws.com/screenshots/cocoapods-sdk/360-logo.png)

# Introduction

Record360SDK.xcframework is a Cocoa framework that allows mobile clients to leverage [Record360](https://www.record360.com).  This allows the client to track and record the condition of assets using the Record360 workflow.  An account with Record360 is required.  Please contact sales@record360.com for details.

# Requirements

-   iOS 15.0 or later
-   CocoaPods 1.10 or later (for CocoaPods installs)

# Example

To run the example project, clone the repo, and run `pod install` from the Example directory.

# Preparation

In order to utilize the SDK framework, an account with Record360 is required.  Please contact sales@record360.com for details.

This SDK is not compatible with dark mode.  Please add the **Appearance** property to your info.plist file like this:

![Appearance Screenshot](https://r360-public-media.s3.amazonaws.com/screenshots/cocoapods-sdk/appearance.png)

# Installation with CocoaPods

Record360 SDK is installed with [CocoaPods](https://cocoapods.org), directly from this GitHub repository. If you do not have CocoaPods, see [CocoaPods](https://cocoapods.org) for how to install it.

> **Note:** The CocoaPods trunk is now read-only, so new Record360SDK versions are not published there. Versions up to 4.25.0 remain available from trunk; 4.25.2 and later are only available from this repository. Use the `:git` form below for all new integrations.

### Podfile

Add the SDK to your Podfile, pinned to a release tag:

```ruby
platform :ios, '15.0'
use_frameworks!

target 'YourApp' do
  pod 'Record360SDK', :git => 'https://github.com/Record360/record360-sdk-ios.git', :tag => '4.25.3'
end
```

Then run `pod install`. The SDK's own dependencies (Realm, CocoaLumberjack and others) still install from the CocoaPods trunk automatically.

Available versions are listed on the [tags page](https://github.com/Record360/record360-sdk-ios/tags). Always pin to a tag rather than a branch, so builds are reproducible.

### Updating

Change the `:tag` value to the new version and run `pod update Record360SDK`. Version operators such as `~>` do not apply to `:git` dependencies.

### Migrating from a trunk install

Replace your existing line, for example:

```ruby
pod 'Record360SDK', '~> 4.25.0'
```

with the `:git` form above, then run `pod update Record360SDK`.

### Upgrading to 4.25.3: Apple silicon simulators

Starting with 4.25.3, the SDK ships as `Record360SDK.xcframework` and runs natively on Apple silicon (arm64) simulators. If your Podfile excludes arm64 for the simulator, for example:

```ruby
config.build_settings["EXCLUDED_ARCHS[sdk=iphonesimulator*]"] = "arm64"
```

remove it. Otherwise simulator builds fail with `'Record360SDK/Record360.h' file not found`. Also remove any `EXCLUDED_ARCHS[sdk=iphonesimulator*]` entry from your app target's build settings.

Note: If you want Drivers License verification functionality packed into the SDK, please contact us at sales@record360.com.

# Installation without CocoaPods

Each release tag contains `Record360SDK.xcframework` at the root of this repository. To integrate it manually:

1. Download the repository at the release tag, for example `https://github.com/Record360/record360-sdk-ios/archive/refs/tags/4.25.3.zip`.
2. Drag `Record360SDK.xcframework` into your Xcode project and set it to **Embed & Sign** in your app target's **Frameworks, Libraries, and Embedded Content**.
3. Add the SDK's dependencies at the versions listed in `Record360SDK.podspec` for that tag (Realm, CocoaLumberjack, Analytics, Segment-Amplitude and AppAuth), and link the system frameworks and libraries listed there.

Because of those dependencies, CocoaPods is the recommended route. Contact support@record360.com if you need help with a manual integration.

# Integrating Record360

### Starting the inspection upload handling process

1. Designate a Record360Delegate that will handle inspection upload events.  Note that the upload process is asynchronous, so the delegate will not be called immediately after the process completes.

```objectivec    
@interface MyApplicationViewController () <Record360Delegate>
```

2. Create a Record360 object that will display the Record360 Inspection Interface, handle inspection file uploads and provide information about upload progress events to a delegate.  Pass in the delegate to handle the inspection upload events.
   If you pass YES to allowUserToExitRecord360, then the SDK will surface a button that when tapped will call the Record360Delegate onSDKShouldExit method. Normally, your
   implementation of onSDKShouldExit would then dismiss the SDK View Controller.

```objectivec    
Record360 *record360 = [[Record360 alloc] initWithDelegate:self allowUserToExitRecord360:YES error:nil];
```

3. Add methods to host and dismiss the SDK View Controller.  The SDK exposes its sdkViewController property to your app.  This allows you to add the View Controller to your apps View Hierarchy in any way you wish.  Commensurately,
   you will need to have a way to dismiss the View Controller (remove it from your view hierarchy).  This Example App includes two methods - hostSDKViewController and dismissSDKViewController - which you can use as is if you wish,
   along with a boolean property to help managing hosting the SDK View Controller. 
    
4. Present the Record360 Inspection Interface.  To do so, you first need to ensure you are hosting the SDK View Controller.   Next, create a Record360Identity object which encapsulates login credential details, and
   pass the identity object to one of the following methods to launch the record360 Interface:

```objectivec   
 
- (void)launchRecord360:(Record360Identity *)identity;

- (void)launchReferenceCapture:(nullable NSString *)referenceNumber
           departmentReference:(nullable NSString *)departmentReference
             sequenceReference:(nullable NSString *)sequenceReference
                     fieldData:(nullable NSDictionary *)fieldData
                      identity:(Record360Identity *)identity;
```

Here is an example that shows creating an identity with a user name and password, hosting the SDK View Controller, and then calling to launch the record360 interface:

```objectivec
Record360Identity *identity = [[Record360Identity alloc] initWithUserName:@"testuser@record360.com" password:@"P@ssword!"];

[self hostSDKViewController: ^{
    [self.record360 launchRecord360:identity];
}];
```

Here is an example that shows creating an identity with a user ID and User Token (acquired from a previously successful login), hosting the SDK View Controller, and then calling to launch the record360 interface:

```objectivec   
- (void)loginWithSavedUserIDAndToken {
    Record360Identity *identity = [[Record360Identity alloc] initWithUserID:[[NSUserDefaults standardUserDefaults] stringForKey:USER_ID_KEY] userToken:[[NSUserDefaults standardUserDefaults] stringForKey:USER_TOKEN_KEY]];

    [self hostSDKViewController: ^{
        [self.record360 launchRecord360:identity];
    }];
}

- (void)onSuccessfulAuthenticationWithToken:(NSString *)userToken andUserId:(NSString *)userId {
    [[NSUserDefaults standardUserDefaults] setObject:userId forKey:USER_ID_KEY];
    [[NSUserDefaults standardUserDefaults] setObject:userToken forKey:USER_TOKEN_KEY];
    [[NSUserDefaults standardUserDefaults] synchronize];
}

```

Your class should now look something like this:

```objectivec    
#import <Record360SDK/Record360.h>

@interface MyApplicationViewController () <Record360Delegate>

@property (nonatomic) Record360 *record360;

@end

@implementation MyApplicationViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.record360 = [[Record360 alloc] initWithDelegate:self allowUserToExitRecord360:YES error:nil];
}

- (IBAction)loginButtonPressed:(UIButton *)sender {
    if (self.username.text.length > 0 && self.password.text.length > 0) {
        Record360Identity *identity = [[Record360Identity alloc] initWithUserName:self.username.text password:self.password.text];
        [self hostSDKViewController: ^{
            [self.record360 launchRecord360:identity];
        }];
    }
}

- (void)loginWithSavedUserIDAndToken {
    Record360Identity *identity = [[Record360Identity alloc] initWithUserID:[[NSUserDefaults standardUserDefaults] stringForKey:USER_ID_KEY] userToken:[[NSUserDefaults standardUserDefaults] stringForKey:USER_TOKEN_KEY]];

    [self hostSDKViewController: ^{
        [self.record360 launchRecord360:identity];
    }];
}

```

5. If login is unsuccessful, the SDK will call the delegate onFailedAuthentication method.  You will need to first dismiss the SDK View Controller.  For Example:
 
```objectivec
- (void)onFailedAuthentication:(NSError *)error {
    [self dismissSDKViewController:NO completion:^{
        NSLog(@"Error logging in %@.  Please check credentials and try again.", error);
    }];
}
```

6. If login is successful, You may optionally persist the user's token and id for later logging the user in again without asking for their credentials.  For Example:

```objectivec
- (void)onSuccessfulAuthenticationWithToken:(NSString *)userToken andUserId:(NSString *)userId {
    [[NSUserDefaults standardUserDefaults] setObject:userId forKey:USER_ID_KEY];
    [[NSUserDefaults standardUserDefaults] setObject:userToken forKey:USER_TOKEN_KEY];
    [[NSUserDefaults standardUserDefaults] synchronize];
}
```

7. After login and the completion or cancellation of the inspection by the user, one of the Record360Delegate methods will be called.

```objectivec
- (void)onInspectionCompleteForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce record:(Record360InspectionRecord *)record;
- (void)onInspectionCancelledForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce;
```

Separately, the SDK calls `onSDKShouldExit` or `onSDKShouldRelaunch` exactly once per launch. Dismiss the SDK View Controller in `onSDKShouldExit`, and dismiss then launch again in `onSDKShouldRelaunch`. For Example:

```objectivec
- (void)onSDKShouldExit {
    [self dismissSDKViewController:NO completion:^{
        [self.record360 showProgressDialogOnViewController:self];
    }];
}
```

8. If the inspection is uploading, implement the callbacks as specified by the Record360Delegate protocol.  When the Record360 object has finished uploading an inspection, one of the Record360Delegate methods will be called.

```objectivec
- (void)onInspectionUploadedForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce record:(Record360InspectionRecord *)record;
- (void)onInspectionUploadFailedForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce error:(NSError *)error;
- (void)onInspectionUploadDeletedForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce;
```

# Record360 Class

This object handles inspection uploads.  If there are remaining inspections that haven’t been processed, the instance you create will process them when online.

Use the init method below to create a Record360 class:

```objectivec
- (nonnull Record360 *)initWithDelegate:(nullable id <Record360Delegate>)delegate allowUserToExitRecord360:(BOOL)allowUserToExitRecord360 error:(NSError **)error;
```

Get/Set the property below for the upload mode.  Options include online, hybrid or wifi-only.  In wifi-only mode, the inspections will be uploaded when a wifi network is available.

```objectivec
@property (nonatomic, assign) UploadMode uploadMode;
```

Use the method below to manually start uploading inspections:

```objectivec
- (void)startUploading;
```

Use the method below to show a progress dialog UI over the passed in UIViewController:

```objectivec
- (void)showProgressDialogOnViewController:(nonnull UIViewController *)rootViewController;
```

Present the Record360 User Interface:

```objectivec
- (void)launchRecord360:(Record360Identity *)identity;
```

Present the Record360 User Interface, and navigate directly into the pre-inspection flow, allowing you to prefill a Unit's reference number, a department, a sequence, and field data to map into the new inspection.

```objectivec
- (void)launchReferenceCapture:(nullable NSString *)referenceNumber
           departmentReference:(nullable NSString *)departmentReference
             sequenceReference:(nullable NSString *)sequenceReference
                     fieldData:(nullable NSDictionary *)fieldData
                      identity:(Record360Identity *)identity;
```

Use one of the methods below to configure the Record360 object to modify the workflow process.  Some of these settings are preset, while others are customizable.  See the [Record360Setting](#Record360Setting) section below for more details.

```objectivec
- (void)applySettings:(nonnull NSArray<Record360Setting *> *)settings;
- (void)applyDefaultSettings:(nonnull NSArray<Record360Setting *> *)settings;
```

Sets whether to show the Record360 Introduction Video.  Defaults to false.

```objectivec
- (void)setShowIntroVideo:(BOOL)showIntroVideo;
```

# Record360Delegate

Use these delegate methods to respond to various inspection upload events:

```objectivec
- (void)onInspectionCompleteForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce record:(Record360InspectionRecord *)record;
- (void)onInspectionCancelledForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce;
- (void)onSDKShouldExit;
- (void)onSDKShouldRelaunch;

@optional

- (void)onSuccessfulAuthenticationWithToken:(NSString *)userToken andUserId:(NSString *)userId;
- (void)onFailedAuthentication:(NSError *)error;
- (NSArray<Record360FieldData *> *)onReferenceNumberEntered:(NSString *)referenceNumber fieldData:(NSArray<Record360FieldData *> *)fieldData;
- (void)onInspectionStartedForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce;
- (void)onInspectionUploadedForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce record:(Record360InspectionRecord *)record;
- (void)onInspectionUploadFailedForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce error:(NSError *)error;
- (void)onInspectionUploadDeletedForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce;
- (void)onInspectionUploadProgressForReferenceNumber:(NSString *)refNum inspectionNonce:(NSString *)nonce percentComplete:(CGFloat)percentComplete;
```

# Record360InspectionRecord

A `Record360InspectionRecord` describes one inspection performed with the SDK: the one currently in progress, one that is uploading, or one that has finished uploading. Records let your app show inspection history and upload state without tracking SDK callbacks itself.

You receive a record in two ways:

- **From delegate callbacks.** `onInspectionCompleteForReferenceNumber:…record:` delivers a record built on the device as soon as the user finishes. `onInspectionUploadedForReferenceNumber:…record:` delivers the final record built from the server's response.
- **On demand from `Record360`:**

```objectivec
- (NSArray<Record360InspectionRecord *> *)inspectionRecords;
- (NSArray<Record360InspectionRecord *> *)inspectionRecordsForStatuses:(NSArray<NSNumber *> *)statuses;
- (nullable Record360InspectionRecord *)inspectionRecordForNonce:(NSString *)inspectionNonce;
```

Each record is identified by its `inspectionNonce`, which is the same nonce passed to the delegate callbacks, and carries the inspection's `referenceNumber`. Its `status` is one of:

| Status | Meaning |
|---|---|
| `Record360RecordStatusInProgress` | The inspection the user is currently performing. There is at most one, and it has no `recordJSON`. |
| `Record360RecordStatusUploading` | Completed on the device and waiting to upload or uploading. `recordJSON` is built on the device; server-assigned fields are null. |
| `Record360RecordStatusFailed` | The upload has stopped. `uploadError` explains why (see below). |
| `Record360RecordStatusCompletedUpload` | Uploaded. `recordJSON` is the server's final version and `isUploaded` is `YES`. |

`recordJSON` holds the inspection's contents: reference data, field data, checklists, forms and so on. `sourceType` says whether it came from the device (`Record360RecordSourceDevice`) or the server (`Record360RecordSourceServer`). It is nil for the in-progress inspection.

When `status` is `Failed`, `uploadError` is set to an error in `Record360InspectionRecordErrorDomain` with one of these codes:

- `Record360InspectionRecordErrorAuthentication`: the user's credentials are no longer valid.
- `Record360InspectionRecordErrorMissingMedia`: a photo or video file is missing from the device.
- `Record360InspectionRecordErrorInspectionLimit`: the account has reached its inspection limit.
- `Record360InspectionRecordErrorMaxRetriesExhausted`: any other failure, after repeated retries.

The SDK keeps the 50 most recent uploaded records. Records for inspections that haven't finished uploading are kept until they upload.

Records are read-only snapshots. Fetch them again to see the latest status.

# Record360Identity

Use one of the below init methods to create a Record360Identity which you can then pass to Record360 to present the Record360 Interface:

```objectivec
- (instancetype)initWithUserName:(NSString *)userName password:(nullable NSString *)password;
- (instancetype)initWithToken:(NSString *)token;
- (instancetype)initWithUserID:(nullable NSString *)userID userToken:(NSString *)userToken;
```

# Record360Setting

Use one of the below init methods to create a Record360Setting that can be used to modify the workflow process.  Use one of the Setting constants as the settingKey with the appropriate init method.  The [Example](#Example) project contains various settings configurations.

```objectivec
- (instancetype)initSetting:(nonnull NSString *)settingKey;
- (instancetype)initSetting:(nonnull NSString *)settingKey label:(nonnull NSString *)label;
- (instancetype)initSetting:(nonnull NSString *)settingKey canDisplay:(BOOL)canDisplay;
- (instancetype)initSetting:(nonnull NSString *)settingKey label:(nonnull NSString *)label canDisplay:(BOOL)canDisplay;
- (instancetype)initSetting:(nonnull NSString *)settingKey label:(nonnull NSString *)label link:(nonnull NSString *)link;
- (instancetype)initSetting:(nonnull NSString *)settingKey label:(nonnull NSString *)label recipient:(nonnull NSString *)recipient title:(nonnull NSString *)title;

- (instancetype)initOptionSetting:(nonnull NSString *)settingKey value:(nonnull NSString *)value;
- (instancetype)initOptionSetting:(nonnull NSString *)settingKey canDisplay:(BOOL)canDisplay value:(nonnull NSString *)value;

- (instancetype)initSwitchSetting:(nonnull NSString *)settingKey value:(BOOL)value;
- (instancetype)initSwitchSetting:(nonnull NSString *)settingKey canDisplay:(BOOL)canDisplay value:(BOOL)value;
```

Here is a list of settings and their possible values:

```objectivec
// Setting
extern NSString * const SETTING_UPLOAD_MODE;
// Possible values
extern NSString * const UPLOAD_MODE_ONLINE;
extern NSString * const UPLOAD_MODE_HYBRID;
extern NSString * const UPLOAD_MODE_WIFI_ONLY;

// Setting
extern NSString * const SETTING_RESOLUTION;
// Possible values
extern NSString * const RESOLUTION_MEDIUM;
extern NSString * const RESOLUTION_HIGH;
extern NSString * const RESOLUTION_VERY_HIGH;

// On/Off switch settings
extern NSString * const SETTING_NATIVE_PHOTO_MODE;
extern NSString * const SETTING_NOTATIONS_ON_IMAGES;
extern NSString * const SETTING_REMEMBER_LOGIN;
extern NSString * const SETTING_ADD_TIMESTAMP_TO_MEDIA;

// Other settings
extern NSString * const SETTING_ACCOUNT;
extern NSString * const SETTING_LOGOUT;
extern NSString * const SETTING_VERSION;
extern NSString * const SETTING_SHOW_INTRO_VIDEO;
extern NSString * const SETTING_SEND_SUPPORT_LOG;
extern NSString * const SETTING_RATE_RECORD360;
extern NSString * const SETTING_LINKS;
extern NSString * const SETTING_SEND_EMAIL;

// Possible values
extern NSString * const SYMBOLOGIES_ALL;
extern NSString * const SYMBOLOGIES_VIN_SCAN;
extern NSString * const SYMBOLOGIES_QR_SCAN;
extern NSString * const SYMBOLOGIES_DATA_MATRIX;
```

Questions? 

Alexis Valencia – alex@record360.com

John Detloff – jdetloff@record360.com

Ando Sonenblick – ando.sonenblick@record360.com

Visit us on the web at www.record360.com/business

# License

See the LICENSE file for more info on the Record360SDK license.

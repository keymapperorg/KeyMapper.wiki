### Why don't my volume buttons work when I press them?
Give the app Do Not Disturb access in your device settings. At the top of the homescreen in the Key Mapper app there is a "Fix" button to do this.

### Why aren't my mappings working?
If you have made sure they are enabled and they have atleast one trigger, restart the accessibility service by turning it off and on again (help below). If that doesn't work, report an issue (help below) to the developer describing your configuration (e.g the chosen action, trigger, Android version and your device/ROM).

### Why doesn't the app uninstall?
You have probably enabled the app's device administrator in your device's settings. To uninstall the app, you must turn it OFF. The location of the device admin settings page varies widely on devices but on skins close to stock-Android it is under "Security" -> "Device admin apps".

### How do I enable the accessibility service?
Open the Key Mapper app and click “Fix”, where it says, “the accessibility service must be enabled”. If that doesn’t work…
1. Open your device Settings app.
2. Find and open the “Accessibility” section. On some devices it might not be on the main screen and is sometimes under “System”.
3. Click the Key Mapper listing.
4. Press the switch to enable the Key Mapper accessibility service.

### Why can't I use the on screen keyboard with the Key Mapper input method?
Some users have wondered why they can't use the on-screen keyboard while they use the Key Mapper input method and this is why...
I decided to make the app so I could map the keys on my Bluetooth keyboard to the correct characters since it was made for an iPad. A limitation of Android is an app can only input characters and keys if it is the SELECTED input method, which is why the Key Mapper input method needs to be chosen to use the Keycode, Key and Text block actions. I didn't design it to have an on-screen keyboard since I would be using the physical keyboard anyway. But after multiple requests and suggestions I have decided to implement the AOSP keyboard into the input method at some point. This is also why there are a few settings to show the input method, since I wanted to make it as easy as possible for me to switch between my default on-screen keyboard and the Key Mapper input method.

### Why aren’t the “Keycode”, “Key” and “Text block” actions working?
The Key Mapper input method must be enabled in your device settings and chosen as the active keyboard.
#### To enable the input method service:
Open the Key Mapper app and click "Fix" where it says, "the input method service must be enabled". If that doesn't work…
1.	Open your device Settings app.
2.	Find and open the “Languages and Input” section. On some devices it might not be on the main screen and is sometimes under “System”.
3.	Click on “Key Mapper Input Method” to enable the input method service. The toggle may be hidden under sub-menus on some devices.

#### To choose Key Mapper as the active keyboard: ⌨️
1.	Click on the “Choose keyboard” (“Choose input method” on older devices) notification. Or you can click the Key Mapper “Click to choose input method” notification if you have enabled it in the Key Mapper settings.
2.	Click “Key Mapper Input Method”.

### How do I go back to my default keyboard?
Change the active keyboard as described above.

### Why isn’t the Key Mapper “choose input method” notification working?
For Android 8.1 and newer root is required since Google has blocked the ability for apps to open the input method picker outside of the app. If your device isn’t rooted, Use the Android system's “Change keyboard” notification instead.

### How can I report an issue?
Open the About activity and click “Rate and Review” to leave a review on the Google Play store or go to the XDA thread linked in the README and About activity. Or send an email to developer.sds100@gmail.com. 😀

# Introduction
We've added a subclass with `BlueshiftGameUserSettings` which provides more features, and most importantly, Blueprint support.
Specifically, this allows users to add their own properties which are saved with `GameUserSettings` - if you haven't used this before I recommend reading up on this first.

# Initial Setup
In order to access these features, you will need to either:
* Rebase your current `GameUserSettings` subclass to inherit from `BlueshiftGameUserSettings`
* Or directly set `Game User Settings Class` to `BlueshiftGameUserSettings` in your Project Settings (under _Engine > General Settings_)
<img width="477" height="144" alt="image" src="https://github.com/user-attachments/assets/4c296110-af96-4019-a25d-0a62f7c339e5" />

# Blueprint Wrapper
## Why a Plugin?
You might be asking, why do we need a plugin to add Blueprint support?
We too asked ourselves this, and in our initial implementation we did naively provide a `Blueprintable` subclass.

However, the `GameUserSettings` works by saving/loading to a Config file (specifically in `Saved/Config/[platform]/GameUserSettings.ini`), which can cause issues when using a Blueprint subclass, such as runtime crashes.
So our current solution is to provide a wrapper class.

## Getting Started
1. First create a new Blueprint, and select `BlueshiftBPGameUserSettings` as your parent class
<img width="620" height="513" alt="image" src="https://github.com/user-attachments/assets/fb3b5c6b-d2c4-4da2-b96b-82d27bbe7005" />

2. Set the _Blueprint Class_ in _Project Settings > Blueshift > Game Developer Settings_
This allows the plugin to create the new Blueprint on the fly based on that class.
<img width="482" height="122" alt="image" src="https://github.com/user-attachments/assets/407b936b-b679-406b-804c-3ab6db07492e" />

3. Success! Now your Blueprint will be created at runtime and can be accessed via various Blueprint getters to mutate/read your properties.
<img width="439" height="241" alt="image" src="https://github.com/user-attachments/assets/7ee87cd0-df82-4e61-a1fd-6b856123ba56" />

## Adding Properties
When adding new properties you want to be saved, you must tag them `Config Variable` (the same as adding `Config` to a `UPROPERTY` in C++)

<img width="440" height="437" alt="image" src="https://github.com/user-attachments/assets/1a135f27-6e45-4874-a39a-8477ffbc9195" />

## Save File
As previously mentioned, properties are saved in `Saved/Config/[platform]/GameUserSettings.ini`, specifically under a header like so:
`[/Game/Blueprints/GameSettings/BP_GameUserSettings.BP_GameUserSettings_C]`
This should look familiar if you're used to modifying config files in Unreal.

## Events
We've provided some events which are **thread-safe** (another important point to distinguish naively subclassing `UGameUserSettings`).
This means you're safe to read/modify console variables as you wish as these events are guaranteed to be called on the Game Thread via an async task.

<img width="526" height="337" alt="image" src="https://github.com/user-attachments/assets/ad5e8b8a-db82-407f-8ac0-3e16c6666d64" />

We've also provided a delegate you can bind to either from your Blueprint or base `BlueshiftGameUserSettings` called `OnApplySettings`, so you can listen to whenever your `GameUserSettings` are applied (i.e. the user hits apply in the settings) and react accordingly.
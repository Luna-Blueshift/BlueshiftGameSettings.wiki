# Introduction
Game Settings are Blueprints which help interface with specific settings and are designed for helping to expose settings in in-game settings menus.
If you've used the Lyra framework, you will be familiar with this.

# Provided Settings
We've provided some Game Settings Blueprints as content in the plugin for common quality & video settings.
If you want to customize them, we recommend subclassing them and providing your own description/name etc.

# Creating Your Own Game Settings
Adding your own Game Settings is easy enough.
1. Create a new Blueprint and choose one of the relevant classes (`BlueshiftGameSetting_[Type]`) as your parent class.
We'll pick Quality Level here as this streamlines working with quality settings.
<img width="620" height="714" alt="image" src="https://github.com/user-attachments/assets/89441bfd-1198-4f75-a6be-7ec6ac399c8a" />

2. Fill in the _Settings_ under _Class Defaults_
* Display Name - user-facing name
* Description - user-facing description, i.e. explains what the setting does
* Tags - optional tags you can use within your own settings framework to query extra data, i.e. we use these internally to tag different settings to figure out how to apply our settings
<img width="373" height="128" alt="image" src="https://github.com/user-attachments/assets/f202f12c-cff6-44de-8056-da7f46a0a0f4" />

3. Override the relevant methods - you'll see a variety of methods you can override.
We'll start with `SetValue` and `GetValue` which are the minimum to get going.
<img width="622" height="246" alt="image" src="https://github.com/user-attachments/assets/f4515501-dad0-4d8b-ad57-390d3d68d98a" />

4. Implement `GetValue` - this is called to query the value.
The most straight forward way would be to use the `GameUserSettings`. Here we'll integrate an _Anti-Aliasing Quality_ setting which interfaces with this.
You'll notice for Quality Level classes we actually interpret the data as ints.
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/f324c026-8fb8-42b1-8ac7-67825ce4fa0d" />

5. Implement `SetValue` - this is called when you mutate the value. Note if you're using `GameUserSettings`, this alone won't change the setting as you need to call `GameUserSettings::ApplySettings`.
<img width="787" height="186" alt="image" src="https://github.com/user-attachments/assets/43563304-c070-4230-8503-8bde07b3925a" />

6. That's it! Now you just need to call `GetValue` and `SetValue` on the CDO of the Blueprint, which we have provided a helper for.
_(You shouldn't need to instantiate your Blueprint because we work from the class default object)_
<img width="1337" height="307" alt="image" src="https://github.com/user-attachments/assets/366e1368-93fe-40c0-a61f-120ea631bc1b" />

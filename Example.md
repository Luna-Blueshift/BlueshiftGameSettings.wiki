# Example
Here's an example of you may use both `BlueshiftBPGameSettings` and the `Game Settings` framework together.
For this example we'll expose the Anti-Aliasing Method directly, as opposed to using the AA Quality.

1. First we create our enum, we'll call this `EAAMethod`. Fill it out with the AA methods you want to use.
<img width="683" height="575" alt="image" src="https://github.com/user-attachments/assets/cf69b898-841d-46c2-b431-0f3a55a04e65" />

2. In your Blueprint wrapper (subclass of `UBlueshiftBPGameUserSettings`), add a `EAAMethod` variable, mark it as `Config`.
<img width="453" height="834" alt="image" src="https://github.com/user-attachments/assets/15ae4a5d-fdaf-46d5-92ad-62eb503ab2b4" />

3. Override `OnSetToDefaults` - you can override the default value of your variable here. For example, we want to always assume TAA is the default.
<img width="675" height="210" alt="image" src="https://github.com/user-attachments/assets/5298c7a8-053d-41f6-bedd-9d6286184743" />

4. Override `OnApplySettings` - here we define the behaviour when our `GameUserSettings` are applied.
In this case, we just call the console command `r.AntiAliasingMethod` and pass in the value. You will notice the AA method doesn't convert its value in the order we defined them in, that's fine and it's a quirk of Unreal's own AA methods under the hood, hence the select node using our enum.
<img width="1187" height="405" alt="image" src="https://github.com/user-attachments/assets/cc732a1d-8b5c-4008-89e0-3eff4d96d754" />

5. Create a new `Game Setting` class, subclassing from `BlueshiftGameSetting_Int` (which is the default for dealing with enums).
Override `GetValue` and `SetValue` and interface with our Blueprint wrapper using `GetGameUserSettingsBlueprint`.
In this case we want the UI to line up with the order of our AA values, and we've already interpreted their true values in `OnApplySettings`.
<img width="952" height="257" alt="image" src="https://github.com/user-attachments/assets/af178b26-fe23-46fc-b53a-33fb5447e00a" />
<img width="753" height="348" alt="image" src="https://github.com/user-attachments/assets/67f60d2d-1326-4147-962a-c1ad0d2a5338" />

6. Optional: Override `GetOptions` - this allows us to convert our value to a user-facing label using `FText`. We return a `TMap<int32, FText`, where the key is the value, and the value is the label.
This is useful for interfacing with enums.
<img width="1066" height="675" alt="image" src="https://github.com/user-attachments/assets/a8a0f7c6-5426-42f7-bf53-a313143ebcfa" />

7. Implement into the frontend. This will be different for you, but for us we have a framework which allows us to create different widgets which interface with the CDO of the Game Setting class we give it. So here we have a slider that lets us change the Anti Aliasing Method (taken from X-GRAVITY).
<img width="1606" height="314" alt="image" src="https://github.com/user-attachments/assets/4766ec6e-4b83-417c-ae5b-950986240ab0" />

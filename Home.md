
## Xamarin.Forms
Install Skor.UI nuget
[Skor.Controls](https://www.nuget.org/packages/Skor.Controls/)
## Android
Add new line before LoadApplication in MainActivity
```csharp
Skor.Controls.Droid.Controls.Init();
```
## iOS
Add new line before LoadApplication in AppDelegate
```csharp
Skor.Controls.iOS.Controls.Init();
```
## UWP
Add new line after Xamarin.Forms.Init() in App
```csharp
Skor.Controls.UWP.Controls.Init();
```
## Notes
Image will use drawable at Android platform and Resources at iOS platform.
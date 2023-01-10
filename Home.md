* [Installation](#installation)
* [How it works](#how-it-works)
* [Getting started](#getting-started)


***

# Installation

> pub.dev: https://pub.dev/packages/flutter_platform_widgets/install

# How it works <a name="how-it-works"></a>

Instead of having to write conditional code like this...

```dart
if (Platform.isAndroid) {
  return ElevatedButton(onPressed: onPressed, child: child);
} else if (Platform.isIOS) {
  return CupertinoButton.filled(onPressed: onPressed, child: child);
}
```

you can use a single `platform` widget which will render the correct underlying widget based on the `ThemeData.platform` property...

```dart
return PlatformElevatedButton(onPressed: onPressed, child: child);
```
The heavy lifting of choosing the right widget is done for you.

You can also specify what design language you want for any supported platforms within flutter. These include:
* Android
* iOS
* Web
* Macos
* Windows
* Linux

# Getting started <a name="getting-started"></a>

To make the most out of a single `PlatformWidget` it is best to replace the `MaterialApp` with the `PlatformApp` and to add the `PlatformProvider` widget above it. Although strictly both are not required, some platform specific widgets may expect them to be present.

Replace the `MaterialApp` with the following...
```dart
PlatformProvider(
  builder: (context) => PlatformApp(
    localizationsDelegates: <LocalizationsDelegate<dynamic>>[
      DefaultMaterialLocalizations.delegate,
      DefaultWidgetsLocalizations.delegate,
      DefaultCupertinoLocalizations.delegate,
    ],
    title: 'Flutter Platform Widgets',
    home: _YourHomePage_(),
  ),
)
```

Properties on `PlatformProvider` widget include...

| Property  | Description  |
|---|---|
| initialPlatform  | A platform override value from `TargetPlatform` or null to default to the device's platform  |
| settings  | An instance of type `PlatformSettingsData` which can control what platform gets what design language widgets  |
| builder (required) | The main builder function which typically has the `PlatformApp` as its child  |

Notable properties on the `PlatformApp` widget include...

| Property  | Description  |
|---|---|
| PlatformApp.router  | Named constructor which configures the underlying `MaterialAp.router` or `CupertinoApp.router` widgets  |

### Important

If you plan to use a mixture of `Material` and `Cupertino` widgets within your app and use `PlatformApp` for iOS then you need to set the following

```dart
PlatformProvider(
  settings: PlatformSettingsData(iosUsesMaterialWidgets: true),
  builder: ...
)
```

This is because `material` widgets expect a `Scaffold` or `Material` parent widget which by default is not added when using the `cupertino` widgets.

### Extended properties

Each platform widget has the list of properties shared between `material` and `cupertino` within the platform constructor itself, in the same way the default flutter widgets are made. However not all properties are common between the two. So in this case you can further customise the platform widget specifically for the target platform.

Take the `PlatformTextButton` widget as an example:

```dart
return PlatformElevatedButton(
  onPressed: onPressed, 
  child: const Text('Click Me!'),
);
```

Here the `onPressed` and `child` properties are common between `material` and `cupertino` so they are provided directly on the `PlatformTextButton` constructor. However what is being used for `material` is the `TextButton` widget and for `cupertino` it is the `CupertinoButton` widget. If you want to change or handle something specific for the target platform widget you need to extend it by doing this...

```dart
return PlatformElevatedButton(
  onPressed: onPressed, 
  child: const Text('Click Me!'),
  material: (_, __) => MaterialTextButtonData(
    autofocus: true,
  ),
  cupertino: (_, __) => CupertinoTextButtonData(
    disabledColor: Colors.white
  ),
);
```

The `(_, __)` builder arguments are `BuildContext` and `PlatformTarget` which you can use explicitly if you need to use the context or need to know about the platform that is being targeted.

To get the full list of possible extended properties for each platform widget it is best to look at the source code itself as the amount of properties some of the widgets have is just too much to list.

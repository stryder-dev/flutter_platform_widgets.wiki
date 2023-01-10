
## Modal bottom sheet <a name="showplatformmodalsheet"></a> 

Display the platform specific modal bottom sheet...

```dart
 showPlatformModalSheet(
      context: context,
      builder: (_) => YourSheetContent(),
    );
```

Uses:
| Platform  | Widget function  | Extended props add...
|---|---|---|
| Material | showModalBottomSheet | material: (_, __)  => MaterialModalSheetData(...) |
| Cupertino | showCupertinoModalPopup | cupertino: (_, __) => CupertinoModalSheetData(...) |

> Note: Since Material and Cupertino content may be quite different it may be useful to use `PlatformWidget`

```dart
 showPlatformModalSheet(
      context: context,
      PlatformWidget(
        material: (_, __)  => _materialPopupContent(),
        cupertino: (_, __) => _cupertinoSheetContent(),
      ),
    );
```

## Date picker <a name="showplatformdatepicker"></a> 

Display either the default `material` date picker or use a slightly opioninated version of a date picker for `cupertino` which uses a bottom sheet.

```dart
 showPlatformDatePicker(
    context: context,
    initialDate: DateTime.now(),
    firstDate: DateTime.now().subtract(const Duration(days: 1000)),
    lastDate: DateTime.now().add(const Duration(days: 1000)),
  );
```

Uses:
| Platform  | Widget function  | Extended props add...
|---|---|---|
| Material | showDatePicker | material: (_, __)  => MaterialDatePickerData(...) |
| Cupertino | (custom) | cupertino: (_, __) => CupertinoDatePickerData(...) |

> Note: The Cupertino popup uses a modal bottom sheet with a default cupertino date picker tumbler. If you need to customize the look then set the `cupertinoContentBuilder` property and return a custom content. If you create your own content builder you will need to manage the state of the date yourself. See the implementation of using `StatefulBuilder` or `StatefulWidget` to manage state updates within the example project.

```dart
final date = await showPlatformDatePicker(
  context: context,
  firstDate: DateTime.now().subtract(const Duration(days: 100)),
  lastDate: DateTime.now().add(const Duration(days: 100)),
  initialDate: DateTime.now(),
  cupertinoContentBuilder: (contentData, data) =>
      _CustomCupertinoDatePicker(contentData: contentData),
);
```

`cupertinoContentBuilder` is a builder function passing in an instance of `DatePickerContentData` and optional `CupertinoDatePickerData`. The returned widget will be a custom designed widget that you return to display within the modal bottom sheet.
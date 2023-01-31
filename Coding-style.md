## Immutability

Immutability is when all fields of an Object are final or late final. They are set exactly once upon construction.

Immutability is required everywhere in the project, except where it makes sense to use it, for performance or other practical reason, in that case mutability must be contained to a function scope and the exposed API must be immutable.

To understand why immutability is important, [riverpod has a good documentation about it](https://docs-v2.riverpod.dev/docs/concepts/why_immutability).

Dart supports immutability with some caveats. The main one is that core collections are *not* immutable.

- Use [freezed](https://pub.dev/packages/freezed) to create data classes
- Never use the mutable API of dart core collection: there's always the possibility to update the collection without mutating it; Example:
  - use [spread operator](https://dart.dev/guides/language/language-tour#spread-operator) to add elements to a collection
  - use [skip](https://api.dart.dev/stable/2.19.0/dart-core/Iterable/skip.html) instead of `remove`,
  - etc.
- Use [fast_immutable_collections](https://pub.dev/packages/fast_immutable_collections/install)

## Strong typing

Strong typing is preferred everywhere possible. Prefer using a `Duration` instead of an `int`, etc.

## Functional programming

In this project functional programming is encouraged over the imperative style. This often goes well with immutability and makes the code more readable, especially when writing UI code.

Don't do:
```dart
final List<Widget> widgets = [];
if (check) {
  widgets.add(Text('I\'m here if check is true'));
}
for (el in myStuff) {
  widgets.add(Text(el.name));
}
return widgets;
```

Prefer `collection if` and `collection for`:
```dart
return [
  if (check)
    Text('I\'m here if check is true');
  for (el in myStuff)
    Text(el.name);
];
```

## Writing UI code

Here is a list of practical tips when writing widgets. They're a generally coding best practices in flutter, and serve to keep the project consistent.

### Avoid imperative style

Check the [functional programming section](Coding-style#functional-programming).

### Avoid writing functions to return widgets

Official explanation: https://stackoverflow.com/questions/53234825/what-is-the-difference-between-functions-and-classes-to-create-reusable-widgets

It is ok for private functions that are used only once, and of course for widgets that accepts `builder` as param.

In general it is good to respect these rules:

- don't write a private function (or private class) for a widget that is used only once, just write it directly
- write a `StatelessWidget` for a reusable widget, even if its scope is limited to a single screen

### Use the trailing comma

Use wisely the trailing comma to make the code more readable. Example:

```dart
// bad, indentation makes it less readable
[
  ...
  SizedBox(
      width: 30,
      child: Text(
        'My Test',
        style: const TextStyle(color: Colors.red),
      )),
]

// better
[
  ...
  SizedBox(
    width: 30,
    child: Text(
      '${progress.abs()}',
      style: const TextStyle(color: LichessColors.red),
    ),
  ),
]
```

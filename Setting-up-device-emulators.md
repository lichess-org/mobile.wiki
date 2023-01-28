## Android

### Use with a local `lila` instance

Some more steps are required for the android emulator to reach lila.

1. start the emulator
2. run `adb reverse tcp:9663 tcp:9663`
3. run flutter with `flutter run -d '<emulator name>' --dart-define=LICHESS_HOST=http://localhost:9663`

Avoid 10.0.2.x networking as it will confuse CORS. Use `localhost:9663`.

### Troubleshooting

If Chrome instacrashes, it is likely you need to disable vulkan in emulator settings.

If you cannot access internet you can try launching the emulator with a DNS address:

```
$ emulator -avd <YourAVD> -dns-server 1.1.1.1
```

If you experience high lags or freezes, check the memory settings and be sure to enable hardware acceleration. Also disabling the snapshot storage may help:

```
$ emulator -avd <YourAVD> -no-snapshot-load -no-snapstorage -no-snapshot -no-snapshot-save'
```
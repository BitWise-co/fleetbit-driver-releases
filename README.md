# FleetBit Delivery Driver for Android

The driver app for teams on [FleetBit](https://fleetbit.co): orders, proof of delivery and chat on the driver's phone.

Download `FleetBit-Driver.apk` from the [latest release](https://github.com/BitWise-co/fleetbit-driver-releases/releases/latest). The [download page](https://fleetbit.co/android) has the install steps in English, and in [Spanish](https://fleetbit.co/es/android).

- Android 7 or later.
- Sign-in takes a phone number that a FleetBit dispatcher registered.
- The preview does not share the driver's location with dispatch.

Each release holds a `SHA256SUMS` file. To check a download:

```sh
shasum -a 256 FleetBit-Driver.apk
```

The app is signed with one key, so a newer version installs over an older one. The signing certificate's SHA-1 is `7B:CB:1F:4B:6A:08:0A:2D:DF:E5:9B:2F:13:55:4B:6D:B6:07:4E:F4`.

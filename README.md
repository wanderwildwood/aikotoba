<img src="screenshots/icon-512.png" width="96" alt="">

# Passwords

Sign-ins and their two-step codes, kept in a KeePass file that you open with your master password. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![The codes](screenshots/1-codes.png) | ![Every sign-in](screenshots/2-all.png) | ![A new password](screenshots/3-generator.png) | ![One sign-in](screenshots/4-entry.png) |

## Features

- **Your KeePass file:** KDBX 3 or 4, on the phone, in a synced folder or through Cabinet.
- **Two-step codes:** beside the passwords, copied with one press.
- **Adding codes:** scan a QR code, paste a link, type the secret, or import from other authenticators.
- **Filling:** sign-ins in browsers and other apps.
- **New passwords:** random characters or words, with their strength shown.
- **Locking:** when the screen goes dark or after time away, with fingerprint unlock if you want it.
- **Careful copying:** a copied password or code leaves the clipboard after thirty seconds.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- The vault file is the only copy unless you make another. Keep it somewhere that is copied elsewhere, or use **Save a copy**.
- If you forget the master password, nobody can open the file.
- On a Kompakt, if the fill list stops appearing, switch Passwords on in DuraSpeed.

## Install

Download [aikotoba.apk](https://github.com/wanderwildwood/aikotoba/releases/latest/download/aikotoba.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

The app has no internet permission, so nothing leaves the phone through it. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

[kotpass](https://github.com/keemobile/kotpass) (MIT) reads and writes the files. [Argon2Kt](https://github.com/lambdapioneer/argon2kt) (MIT) and the reference [Argon2](https://github.com/P-H-C/phc-winner-argon2) (CC0) derive the key. The code generation and code readers are from [kAuth](https://github.com/ok1cdj/kAuth) by Ondrej Kolonicny (OK1CDJ) (GPL-3.0-or-later). The QR scanner is from [Calm QR](https://github.com/jacobrmoss/calm-qr) by Jacob Moss (Apache 2.0). [ZXing](https://github.com/zxing/zxing) and [CameraX](https://developer.android.com/jetpack/androidx/releases/camera) (both Apache 2.0) handle QR codes and the camera. Passphrases use the [EFF large word list](https://www.eff.org/dice) (CC BY 3.0). Interface with Mudita's [MMD](https://github.com/mudita/MMD) (Apache 2.0), icons from Material Symbols (Apache 2.0).

[GPL-3.0-only](LICENSE). The kAuth and Calm QR files keep their own notices. Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).

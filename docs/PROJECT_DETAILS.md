# Undercover Space

Undercover Space is an Android app maintained by **Sharodshahi Al-Amin · Undercover IT Firm**. It uses UndercoverEngine to run copies of supported apps in virtual Spaces.

For downloads and installation, see the [repository README](../README.md). To report a problem, see [support and troubleshooting](SUPPORT.md).

## Core concepts

- A **Space** holds a group of app copies and its profile settings.
- An **app copy** is a separate instance with virtual data and settings managed by UndercoverEngine.
- A **device profile** sets the device details and identifiers that guest apps can read through supported Android APIs.

Account sharing and profile settings can differ between copies in one Space and across separate Spaces. All copies run on the phone's installed version of Android.

## What you can manage

You can import apps, make copies, and open or stop them. You can also set profiles, manage virtual accounts, browse and edit files, and collect diagnostics. Available actions depend on the guest app, Android version and phone.

Register or sign in through the guest app's usual account flow. Its account service decides whether to accept the request. Device profiles only set device information. You can browse and edit virtual files with the tools built into Undercover Space.

Guest code runs inside the Undercover Space host app's Android security boundary. Treat it as code running with the host app's privileges.


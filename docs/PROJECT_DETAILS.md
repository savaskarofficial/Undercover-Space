# Undercover Space

Undercover Space is an Android virtual-app host maintained by **Sharodshahi Al-Amin · Undercover IT Firm**. Its virtualization engine is **UndercoverEngine**. The project brings compatible app copies, virtual Spaces, device profiles, and app-management tools into one host application.

For downloads and installation information, start with the [repository README](../README.md). See [support and troubleshooting](SUPPORT.md) when reporting a problem.

## Core concepts

- **Space:** a group of virtual applications and their associated profile settings.
- **App copy:** a separate application instance whose virtual data and settings are managed by UndercoverEngine.
- **Device profile:** configured device characteristics and identifiers presented through supported virtualization paths.

Independent Spaces and copies inside the same Space can have different account-sharing and profile relationships. A virtual copy is not a complete Android device or a separate operating system.

## Product capabilities

The project covers app import and copy management, launching and stopping virtual applications, profile controls, virtual account workflows, file navigation and editing, and diagnostic tools. Available controls and successful workflows depend on the installed application, guest app, Android environment, and phone manufacturer.

Account authentication still depends on the guest application's services and normal sign-in flow. Configuring a device profile does not itself register an account or guarantee acceptance by an external service. Built-in file tools are separate from third-party file-manager applications.

UndercoverEngine operates within an Android host app. Its virtual boundaries should not be treated as an operating-system security boundary for hostile guest code.


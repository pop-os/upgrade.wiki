# About

This utility was created to enable more reliable distribution release upgrades for
Pop!\_OS. In addition to upgrading releases, it also supports upgrading the recovery
partition. This is a replacement for Ubuntu's `do-release-upgrade` family of Python
scripts, and is written in Rust.

The tool provides a [Dbus API](./DBus-API.md) to be used as a backend for integration
into GNOME Control Center, the included CLI frontend, and any tool which wishes to
integrate with the upgrader.

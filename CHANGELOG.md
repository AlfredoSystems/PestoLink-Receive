# Changelog

All notable changes to this library are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 1.13 - 2026-12-05

### Fixed

- Boards no longer crash and reboot in a loop when `PestoLink.begin()` is called on arduino-esp32 core 4.0 and newer. Core 4.0 renamed the header that tells it to keep Bluetooth memory, so the memory was being freed at boot. The library now includes the new header on core 4.x and the old one on core 3.x.

### Changed

- Removed the maintainer email address from `library.properties`.

# Changelog

All notable changes to bus-reservation-system-cpp are listed here, newest first. Versions follow [Semantic Versioning](https://semver.org).

## 1.3.0 - 2026-11-24

- The build needs C++20 and CMake 3.12.

## 1.2.1 - 2026-11-23

- A new bus always starts with no booked seats.
- A cancelled ticket can no longer push the booked seats of a bus below 0.

## 1.2.0 - 2026-11-23

- The default admin password is gone. The first login asks for a new one, and the app stores only a salted hash.
- Ticket numbers (PNR) are random and unique. The app converts the ticket file of 1.1.x on its first start and keeps a backup.
- Wrong menu input or a failed save no longer freezes the app or damages the data files.

## 1.1.0 - 2024-07-07

- The class `Reservation` replaces the old ticket code, and the README is longer.

## 1.0.0 - 2022-07-24

- First release.

## Introduction

This document provides an user guide do the ACCU - Android Command and Control Unit. It is meant to be used as a reference book/guide and provide basic know-how about the application.

### Target audience

ACCU User’s Manual is designed for ACCU User’s that want to know how to use the application to control and monitor vehicles in the field.

## Basics

### Description

ACCU was developed with two goals in mind: Portability and the possibility to operate with off-the-shelf hardware. Using the existing IMCJava API from LSTS and the Android operating system it was possible to rapidly develop a stable application that improved significantly our operation scenarios.

### Requirements

* Operational requirements:
  - Low battery consumption through a smart usage of resources
  - Low CPU usage (development phone was a ZTE Blade equipped with a 600Mhz ARM CPU)
  - Run on the biggest possible range of devices and Android versions.
  - Presently ACCU run successfully and smoothly in various devices ranging from Android 2.2 (minimum version) up to the most recent version Android Kit Kat 5.0, in both Tablet and Smartphone devices.
  - In terms of battery autonomy, ACCU can be used for a regular operation day (~8 hours) depending on GPS usage.

### Installation

Make sure you have the option to install from unknown sources checked under Settings->Security.
To install ACCU on your Android device you need to download and install the ACCU application package (APK) You can always download the latest release from Github and install it on you phone: https://github.com/LSTS/accu/releases. ACCU requires permissions to send SMSes as it can be used by other CCU (like Neptus) as an SMS relay.

## Timeline

1. Check the System List to see how many vehicles are inside the network(don't forget to turn on wi-fi), the device’s wifi network must be configured with subnet mask of 16 bits, otherwise it won’t be able to communicate with the other systems.
2. Connect to a vehicle using a long-press selection from the visible vehicles from this panel(normally a vehicle is ready to operate if the selection mode is with a light blue color). After you select the vehicle it will be shown a toast with the message “Main System change to ...” to the current selected vehicle and a (M) right to the name.
3. Switch to Entity List Panel and check vehicle readiness before starting teleoperation.
4. Switch to the Tele-Operation panel and choose one of the layout modes by pressing the menu button.
5. Verify if the vehicle is inside the vision field of the user. Use the Finder and Vehicle State panels to check the status and position of the vehicle.
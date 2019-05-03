# Contribution Guide

## Why Use our Application ?

Use this application if you would like an early prototype of a weight trainer build with commercial parts.

## What it does?

* Reads inertial measurements from hardware
* Classifies them based on primitive classifier
* Communicates with phone application
* Phone application displays status of connections and result feedback

## Requirements

* Android Studio
* Java 1.8 SDK
* 1 or more Android Pi 0 W
* Android Phone with Bluetooth
* Adafruit Inertial Measurement Unit, 1 per Raspberry Pi.

## HOW-TO - ANDROID  APP
* Clone the repository
* Load **only** the _SendDataBluetooth_ folder into Android Studio.
* initiate the project.
* Edit UUID to a custom unique UUID.
* Change previous MAC address in _MainActivity.java_ to the address of your PI.
* Modify files as needed and _enjoy_.

## HOW-TO - PI  APP
* Connect raspberry pi to network.
* SSH into pi and git clone the repository.
* ****Modify UUID in _Server.py_ to a unique UUID in the same format.****
* In order to run, use only the _Server.py_ file. 
* BNO.py contains the sensor readings, modify this file to directly interact with IMU.
* Modify Server.Py to edit interaction with android application.

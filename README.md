# CampusFinder – DeKUT Campus Navigation App

## Overview
CampusFinder is an Android application developed using Java and OpenStreetMap (OSM). It is designed as a campus mapping and navigation project centred on Dedan Kimathi University of Technology (DeKUT), Nyeri, Kenya.

The project demonstrates how OpenStreetMap can be integrated into an Android application using the osmdroid library.

## Features
- Displays an interactive OpenStreetMap.
- Centres the map on DeKUT Main Campus.
- Displays a campus location marker.
- Supports map zooming and touch interaction.
- Uses OpenStreetMap Mapnik tiles.

## Technologies Used
- **Language:** Java
- **IDE:** Android Studio
- **Map Library:** osmdroid 6.1.20
- **Location Services Dependency:** Google Play Services Location 21.4.0
- **Map Data:** OpenStreetMap
- **Minimum Android SDK:** 26
- **Compile SDK:** 35
- **Target SDK:** 35

## Project Setup
1. Clone or download this repository.
2. Open the project in Android Studio.
3. Allow Gradle to sync and download the required dependencies.
4. Connect an Android device or start an emulator.
5. Run the application.

An internet connection is required to load OpenStreetMap tiles.

## Project Structure
- `app/src/main/java/` – Java source code.
- `app/src/main/res/layout/` – XML user interface layouts.
- `app/src/main/AndroidManifest.xml` – Application configuration and permissions.
- `app/build.gradle.kts` – App-level Gradle dependencies and build configuration.

## Map Attribution
Map data and map tiles are provided through OpenStreetMap. OpenStreetMap contributors retain their respective rights.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

## Project Purpose
This project was developed as part of an Android Maps and Locations laboratory practical, demonstrating the integration of an interactive OpenStreetMap view into an Android application.

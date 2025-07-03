[Prev](DocGisDatabaseLostFound) ('Lost & Found' Folder) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Text Editor Templates) [Next](DocGisTemplates)
- - -

***Table of contents***

* [Working with GPS Devices](#working-with-gps-devices)
    * [Supported USB protocols](#supported-usb-protocols)
    * [Setup in QMapShack](#setup-in-qmapshack)
    * [Garmin additional memory card](#garmin-additional-memory-card)
    * [USB mass storage specific](#usb-mass-storage-specific)
        * [Specific to Garmin GPSmap 60CSx and similar devices](#specific-to-garmin-gpsmap-60csx-and-similar-devices)
    * [USB MTP specific](#usb-mtp-specific)
        * [Garmin devices based on MTP](#garmin-devices-based-on-mtp)
        * [Generic devices based on MTP](#generic-devices-based-on-mtp)
            * [JSON file QmsMtpDevice.json](#json-file-qmsmtpdevice.json)
            * [Explanation for a mobile phone Google Pixel 6a](#explanation-for-a-mobile-phone-google-pixel-6a)
            * [Connect a Wahoo Elemnt ACE GPS device](#connect-a-wahoo-elemnt-ace-gps-device)
    * [Handling in QMapShack](#handling-in-qmapshack)

* * * * * * * * * *

# Working with GPS Devices

## Supported USB protocols

QMapsShack supports the connection of GPS devices by using two USB protocol modes: 
* USB mass storage mode
* Media Transfer Protocol (MTP) mode (Linux GNOME and KDE only) 

## Setup in QMapShack

Before using your GPS device in QMapShack check in the workspace setup, if device support is enabled. To do so

* select the main menu entry `Workspace - Setup workspace`,
* select the `Enable device support` option.

## Garmin additional memory card

If you want to connect an additional Garmin device SD memory card you have to copy the file _GarminDevice.xml_ from the internal _Garmin_ folder to the _Garmin_ folder on your SD memory card.

## USB mass storage specific

QMapShack supports data exchange with several GPS outdoor devices based on mass storage mode. All "classic" Garmin devices will work. And all devices based on the CompeGPS software TwoNav, that are accessible by mass storage. Newer devices are supported mainly by the USB MTP protocol.

**Linux:** Make sure you have installed the UDisks2 package.

**Windows:** Supported from version 1.0.0 on.

**MacOS:** Make sure that QMapShack has access to removable volumes. To check it, take the following steps:

1. Go to "System Preferences" -> "Security & Privacy".
2. Select tab "Privacy". Select "Files and Folders" (on the left side).
3. Look for QMapShack.app (on the right side).
4. Tick the checkbox "Removable Volumes".

### Specific to Garmin GPSmap 60CSx and similar devices

If the following _GarminDevice.xml_ file is copied to the _Garmin_ folder of the SD memory card then the QMapShacks projects can be stored to the memory card of the device.

```
<?xml version="1.0" encoding="UTF-8"?>
<Device xmlns="http://www.garmin.com/xmlschemas/GarminDevice/v2"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.garmin.com/xmlschemas/GarminDevice/v2 http://www.garmin.com/xmlschemas/GarminDevicev2.xsd">
  <Model>
    <PartNumber>000-BBBB-00</PartNumber>
    <Description>GPSmap 60CSx</Description>
  </Model>
  <Id>12345678</Id>
  <MassStorageMode>
    <DataType>
      <Name>GPSData</Name>
      <File>
        <Specification>
          <Identifier>http://www.topografix.com/GPX/1/1</Identifier>
          <Documentation>http://www.topografix.com/GPX/1/1/gpx.xsd</Documentation>
        </Specification>
        <Location>
          <Path>.</Path>
        </Location>
      </File>
    </DataType>
  </MassStorageMode>
</Device>
```

## USB MTP specific
With versions **larger** than 1.17.1 QMapShack supports MTP devices for Linux GNOME (gvfs) and Linux KDE (kio).

### 1.5.1. Garmin devices based on MTP

Garmins built-in specification file _GarminDevice.xml_ will be interpreted when the devices is connected by USB MTP and the device will by shown as an item in the QMapshack workspace tree.

### Generic devices based on MTP

For non-Garmin devices such as the Wahoo or Hammerhead, or even mobile phones, a dedicated setup is required to establish the connection between the device and QMapShack.

#### JSON file QmsMtpDevice.json

A text file named `QmsMtpDevice.json` has to be created in the top level storage path of the device. The JSON file described the needed information to establish the connection. QMapShack will interpret the JSON file when the device is connected via USB MTP, after which the device will be displayed as an item in the QMapShack workspace tree.

#### Explanation for a mobile phone Google Pixel 6a

**JSON File `QmsMtpDevice.json`**
```
{
  "description": "Pixel 6a"
  , "rootPath": "My QMS Data Folder/"
  , "exportPaths": ["Directory to the Data/My planned Tours"]
  , "importPaths": ["Directory to the Data/My Activities"
                    , "An old Activity Directory"]
  , "icon": "../Pixel6a.png"
}
```
* `Description`: The label for the device in the QMapshack workspace tree
* `rootPath`: The path to the import and export directories
* `exportsPaths`: One or more pathes to define the directories where QMS will store projects as GPX files **to** the device. The paths must be defined as JSON array separated by commata `[... , ...]`. A path must be defined relative to the `rootPath`
* `importPaths`: One or more pathes to define the directories where QMapShack will read the files **from** the device. The paths must be defined as JSON array separated by commata `[... , ...]`. A path must be defined relative to the `rootPath`
* `icon`: The path and filename to an optional icon. The icon is displayed next to the label in the QMapShack workspace. The path must be defined relative to the `rootPath`

![Directory structure on the mobile phone](images/DocGisDevices/mobilePhoneDirectories.png "Directory structure on the mobile phone")

![Workspace tree in QMapShack](images/DocGisDevices/mobilePhoneWorkspace.png "Workspace tree in QMapShack")

#### Connect a Wahoo Elemnt ACE GPS device

The **Wahoo Elemnt ACE** has the following prerequisites for the directory structure:

* In the toplevel directory **`routes`** the planned activities has be stored in GPX file format
* In the toplevel directory **`exports`** the Wahoo Elemnt ACE stores the realized activities files in FIT file format

**JSON File `QmsMtpDevice.json`**

```
{
  "description": "Wahoo Elemnt ACE"
  , "rootPath": ""
  , "exportPaths": ["routes"]
  , "importPaths": ["exports"]
  , "icon": "Wahoo.png"
}
```

## Handling in QMapShack

After you plugged your device into the PC you should see something link this:

![Device shown in workspace](images/DocGisDevices/qmapshack2.png "Device shown in workspace")

Each memory of the device is listed in the workspace. If data is found on the device it will be attached as project to its device entry.

The important part to understand is that a project on the device is stored differently than on the workspace. For example, devices won't be able to deal with the idea of hidden trackpoints. Or it simply has no way to store all the information QMapShack can store. That is why projects have to be copied via the device entry to the device. And consequently, projects on the device can't be copied to the workspace. This would lead to a project clash that is hard to resolve and very likely to lose data.

![Drag-n-drop from device to workspace](images/DocGisDevices/qmapshack4.png "Drag-n-drop from device to workspace")

That understood you copy projects by drag-n-drop to the device entry you want to store them. And after the tour, you copy items like track recordings by drag-n-drop to whatever project on the workspace you want them.

![Copy from device to workspace](images/DocGisDevices/qmapshack5.png "Copy from device to workspace")

A workspace project can be automatically synchronized with the device. To do so, open the context menu of the workspace project and select the menu entry `Autom. sync. w. device`. An uppercase letter **S** in front of the project name is an indicator that autosynchronization is active. Click again the same menu entry to switch it off _(Feature available starting with commit c022f38233 - 2021-01-27)_.

The context menu for items on devices is working, too. However with a limited range of options, as the items on the
device are read-only. Copy them to the workspace to change them or to derive other items from them.
Next to drag-n-drop you can use the copy option from the menu.

![Device context menu](images/DocGisDevices/qmapshack6.png "Device context menu")

The context menu for the projects is working, too. Note that _Close_ is replaced with _Delete_. This will delete the project from your device's memory.

- - -
[Prev](DocGisDatabaseLostFound) ('Lost & Found' Folder) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Text Editor Templates) [Next](DocGisTemplates)

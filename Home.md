

<img src="https://github.com/user-attachments/assets/65cb6de0-45ba-4e96-b9e7-2e9a92aa910f" width="300">


#### Latest release is [2.3.0.0709](https://github.com/ViciousSquid/Fio/releases/tag/v2.3.0.0709) for Windows, macOS and Linux | [changelog](https://github.com/ViciousSquid/Fio/wiki/changelog)
<br><br>



#### [Getting started & Basic Navigation](https://github.com/ViciousSquid/Fio/wiki/Getting-started--&-Basic-Navigation) - Begin here

#### [Basic-concept: Brushes](https://github.com/ViciousSquid/Fio/wiki/Basic-concept:--Brushes) - the fundamental building blocks of a level

#### [Entities (Things)](https://github.com/ViciousSquid/Fio/wiki/Entities-(Things)) - Monsters, Weapons, Lights & Speakers

#### [Triggers & The I/O Logic System](https://github.com/ViciousSquid/Fio/wiki/Triggers-&-The-I-O-Logic-System) - make stuff happen in a level

#### [Procedural level generator](https://github.com/ViciousSquid/Fio/wiki/Procedural-level-generator) - Playable liminal spaces with one click

## UI:

#### [Logic Graph Editor](https://github.com/ViciousSquid/Fio/wiki/Logic-Graph-Editor) - Visual Scripting system

#### [Asset Browser](https://github.com/ViciousSquid/Fio/wiki/Asset-Browser) - Textures and Models

#### [Property editor](https://github.com/ViciousSquid/Fio/wiki/Property-editor) - Settings & Flags

#### [Scene Hierarchy](https://github.com/ViciousSquid/Fio/wiki/Scene-Hierarchy) - Tree view of all brushes + entities

#### [System Monitor ](https://github.com/ViciousSquid/Fio/wiki/System-Monitor-(SysMon))- Frame times & frustum culling

## Technical:

```
                 FIO
                  │
       ┌──────────┴──────────┐
       │                     │
    EDITOR                 ENGINE
       │                     │
       │          ┌──────────┼──────────┐
       │          │          │          │
     Brushes   Renderer   Physics    Logic
       │          │          │          │
       └──────────┴──────────┴──────────┘
                             │
                        World system
                             │
                         BigWorld
                             │
                  ┌──────────┴──────────┐
                  │                     │
              Streaming             Persistence
                  │                     │
             Cell state             UUIDs
                                        │
                                        ▼
                                   Save / Delta
```

#### [Stable UUIDs](https://github.com/ViciousSquid/Fio/wiki/Stable-UUIDs) - Uniquely identifiable everything

#### [Plugin API](https://github.com/ViciousSquid/Fio/wiki/Plugin-API) - Create Plugins to extend functionality

#### [Map Format](https://github.com/ViciousSquid/Fio/wiki/Map-format-(.json)) - structured plain UTF-8 JSON files

#### [`.fiopak` archive](https://github.com/ViciousSquid/Fio/wiki/.fiopak-archive) format for sharing created worlds

#### [Renderer Technical overview](https://github.com/ViciousSquid/Fio/wiki/Renderer-Technical-overview) - Architecture

#### Current [Limitations](https://github.com/ViciousSquid/Fio/wiki/Limitations)

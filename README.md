# Map Grid Crosses Generator

Map Grid Crosses Generator is an Autodesk® AutoCAD® add-in application that makes it easy to create grid crosses in your drawing.

### Features

- Generates crosses inside complex (self-intersecting) polygons
- Imports crosses from a file
- Exports crosses to a file

### Commands

- *DrawCrosses*
- *DrawCrossesInPolygon*
- *ImportCrosses*
- *ExportCrosses*

### Todos

 - Write More Tests
 - Add Code Comments

### License

[MIT](LICENSE). Copyright © 2016–2020 Nanko Geshkov

### Any questions, comments or additions?

If you have a feature request or bug report, leave an issue on the [issues page](https://github.com/Nanich87/Map-Grid-Crosses-Generator/issues) or send a [pull request](https://github.com/Nanich87/Map-Grid-Crosses-Generator/pulls).

### How To Install

- git clone https://github.com/Nanich87/Map-Grid-Crosses-Generator.git
- copy `AcCoreMgd.dll` and `AcDbMgd.dll` to `ObjectArx\2017\` in the repository folder. They belong to Autodesk and can't be published here; take them from the AutoCAD 2017 or Civil 3D 2017 installation folder (for example `C:\Program Files\Autodesk\AutoCAD 2017`) or from the [ObjectARX SDK](https://aps.autodesk.com/developer/overview/autocad)
- open MapGridCrossesGenerator.sln in Visual Studio or Mono Develop
- right click on project MapGridCrossesGenerator -> Build
- in AutoCAD type NETLOAD and select MapGridCrossesGenerator.dll (can be found in bin/Debug or bin/Release)

### Demo

[![Map Grid Crosses Generator](https://img.youtube.com/vi/0keqHmFkyTk/0.jpg)](https://www.youtube.com/watch?v=0keqHmFkyTk)

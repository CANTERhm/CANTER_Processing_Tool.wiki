***
## Table of Content

1. [Data for jpk-force-map files](#1-data-for-jpk-force-map-files)
2. ...

***

## 1. Data for jpk-force-map files

File origin: the hierarchical highest *header.properties* text file in the force-map zip folder

Info panel number|panel field name|Line number|Text file line|Value example|Display unit
-----------------|----------------|-----------|--------------|-------------|----------
1a)|SPM Version|17|force-scan-map.description.source-software|5.0.130|-/-
1b)|Start Date|10|force-scan-map.start-time|2018-08-22|jjjj-mm-dd
2)|Start Time|10|force-scan-map.start-time|09\:47\:16.836 +0200|hh:mm:ss time-zone
3a)|Feedback Mode|75|force-scan-map.feedback-mode.name|contact|-/-
3b)|Closed loop|40|force-scan-map.settings.force-settings.closed-loop|true|boolean
4)|Account|15|force-scan-map.description.user-name|jpkuser|-/-
5)|XY Scanner|82|force-scan-map.environment.xy-scanner-position-map.xy-scanner.tip-scanner.xy-scanner.description|The internal tip scanner (100x100 um)|-/-
6)|Z Scanner|89|force-scan-map.environment.z-scanner-map.z-scanner.internal-z-scanner.z-scanner-environment.z-scanner.fancy-name|Head Internal|-/-
7)|Z Range|94|force-scan-map.environment.z-scanner-map.z-scanner.internal-z-scanner.z-scanner-environment.z-range.fancyname|15 \u00B5m (max range)|µm
8)|Size|67&68|force-scan-map.position-pattern.grid.ulength & force-scan-map.position-pattern.grid.vlength|3.000000000000001E-6 & 3.000000000000001E-6|µm
9)|Pixels|73&74|force-scan-map.position-pattern.grid.ilength & force-scan-map.position-pattern.grid.jlength|25 & 25|
10a)|Force Settings|20|force-scan-map.settings.force-settings.type|relative-force-settings|-/-
10b)|Setpoint|60|force-scan-map.settings.force-settings.relative-setpoint|3.0|V
11)|Z Lengt|61&62|force-scan-map.settings.force-settings.relative-z-start & force-scan-map.settings.force-settings.relative-z-end|2.9999999999999997E-6 & 0.0|µm
12)|Extend Time|27|force-scan-map.settings.force-settings.extend-scan-time|0.19999999999999998|s or ms
13)|Tip Speed|11)/12)|Z Length / Extend Time|3.000000000E-6 / 0.19999999999999998 = 1.5E-5|µm/s
14)|Pixel Num|21|force-scan-map.settings.force-settings.extend-k-length|1000|-/-
15)|Sample Rate|14)/12)|Pixel Num / Extend Time|1000 / 0.19999999999999998 = 5000|Hz

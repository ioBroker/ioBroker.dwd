# Older changes
## 3.0.1 (2026-10-27)
- (@GermanBluefox) A truncated JSONP answer of the DWD (no closing `}`) no longer hangs the adapter in an endless loop, it is logged as a parse error

## 3.0.0 (2026-10-11)
- (@BeSiRe1) Optional warncell ID of a municipality: its warnings are read from the DWD geoserver and written below `warncell.`, in addition to the region (idea from #306 by BeSiRe1)
- (@GermanBluefox) The vis-2 widget, the devices tile and the instance settings read the first warning from `warning` - `warning0` does not exist
- (@GermanBluefox) The instance settings now show the warnings that are currently active
- (@GermanBluefox) The vis widgets were ported to vis-2: the two templates became one widget with a layout setting ([documentation](docs/en/README.md))
- (@GermanBluefox) New widget for the ioBroker.devices dashboard
- (@GermanBluefox) Added the 24 missing inland lake regions (Bodensee, Chiemsee, Starnberger See, Müritz, Steinhuder Meer, ...)
- (@GermanBluefox) The adapter was refactored to TypeScript, the sources are now in `src/` and are compiled to `build/`
- (@GermanBluefox) The configuration dialog was migrated to JsonConfig
- (@GermanBluefox) Adapter requires node.js >= 22 now

## 2.8.7 (2026-05-19)
* (arteck) fix invalid JSON
* (arteck) add info.lastUpdate
* (arteck) add eslint
* (arteck) Dependencies have been updated
* (arteck) fix hint dp in widget

## 2.8.5 (2023-06-15)
* (Quarkmax) added the hint for warning instructions

## 2.8.3 (2022-03-23)
* (Apollon77) Do not add unused warning0

## 2.8.2 (2022-03-22)
* (Apollon77) Add instruction text to warning data
* (Apollon77) Check missing objects and add them

## 2.7.7 (2021-07-01)
* (Apollon77) Fix start/end dates

## 2.7.6 (2021-06-28)
* (sbormann) Added new states to `warning.severity`
* (bluefox) Removed warnings
* (bluefox) Replaces `request` packet with `axios`
* (bluefox) Breaking change: Rename state `numberofwarnings` to `numberOfWarnings`

## 2.7.5 (2021-02-09)
* (Apollon77) Update the region list to the official one completely

## 2.7.4 (2021-02-04)
* (Apollon77) Fix region list entry

## 2.7.2 (2021-01-19)
* (Apollon77) Fix issue on deleting old objects

## 2.7.1 (2021-01-19)
* (Apollon77) Make sure to end the process when no data could be received

## 2.7.0 (2021-01-18)
* (Apollon77) restructure code to not exit before really done with setting all states
* (Apollon77) js-controller 2.0 is now required at the minimum

## 2.6.1 (2021-01-16)
* (wendy2702) correct Region "Leer"

## 2.6.0 (2021-01-11)
* (maeb3) Add datapoint for number of warnings

## 2.5.2 (2020-12-25)
* (Apollon77) fix state cleanup for warnings to prevent invalid ones to be deleted

## 2.5.1 (2020-11-17)
* (Apollon77) Crash prevented (Sentry IOBROKER-DWD-F)
* (Homoran) Add background colors for new conditions

## 2.5.0 (2020-06-21)
* (bluefox) Compact mode is supported

## 2.4.10 (2020-05-16)
* (Apollon77) Better handle errors when adapter ends (again Sentry)

## 2.4.9 (2020-05-11)
* (Apollon77) Better handle errors when adapter ends (Sentry IOBROKER-DWD-1)

## 2.4.8 (2020-04-30)
* (Apollon77) Better handle errors when adapter ends

## 2.4.7 (2020-04-18)
* (Apollon77) Add Sentry for error reporting with js-controller 3.0
* (Apollon77) Fix crash because of undefined lat/long

## 2.4.6 (2020-02-24)
* (bluefox) Time format added to widget

## 2.4.5 (2020-02-23)
* (ticaki) Datetime corrected

## 2.4.3 (2018-08-05)
* (bluefox) Invalid certificate are accepted too

## 2.4.2 (2018-08-05)
* (bluefox) Update cities

## 2.4.0 (2018-07-30)
* (bluefox) Update package versions
* (bluefox) Update cities
* (bluefox) Map was added

## 2.3.0 (2018-02-05)
* (Apollon77) Added tests

## 2.2.2 (2018-02-05)
* (cernst1980) Changed sort order

## 2.2.1 (2017-08-16)
* (BuZZy1337) Updated regionNames and deleted Duplicates
* (BuZZy1337) Update Names

## 2.2.0 (2017-07-12)
* (Werner Dondl) fixes for widget display of warnings
* (DeepCoreSystem) fixed missing warning type and level from DWD JSON data

## 2.1.1 (2016-07-01)
* (jens-maus) fixed bug where cb() needs to be called with a null parameter

## 2.1.0 (2016-06-24)
* (bluefox) add widgets to adapter

## 2.0.3 (2016-03-24)
* (bluefox) full url if empty (compatibility)

## 2.0.2 (2016-03-20)
* (bluefox) autocomplete cities
* (bluefox) clear begin and end if no warnings

## 2.0.1 (2016-03-15)
* (bluefox) add tests
* (bluefox) change colors

## 2.0.0 (2016-03-03)
* (bluefox) use json file as source

## 1.0.1 (2015-11-04)
* (bluefox) check files yyyC too

## 1.0.0 (2015-11-04)
* (bluefox) adapt to new structure of DWD FTP Server

## 0.1.10 (2015-08-12)
* (bluefox) update packages
* (bluefox) change for Hessen and Rheinland-Pfalz: EM_H => OF_H

## 0.1.9 (2015-04-28)
* (bluefox) fix error with date

## 0.1.7 (2015-03-04)
* (bluefox) change the codes of regions

## 0.1.6 (2015-02-14)
* (bluefox) fix "forecast" object

## 0.1.5 (2015-01-02)
* (bluefox) fix timeout problem under windows

## 0.1.3 (2015-01-02)
* (bluefox) start adapter one time on config change or restart

## 0.1.2 (2015-01-02)
* (bluefox) enable npm install

## 0.1.1 (2014-11-22)
* (bluefox) change variables to no-"io.*"

## 0.1.0 (2014-10-25)
* (bluefox) change variables to io.*

## 0.0.4 (2014-10-23)
* (bluefox) support of timeouts

## 0.0.3 (2014-10-22)
* (bluefox) fix error if ftp problem

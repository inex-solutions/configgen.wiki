### v2.0.21-beta (15/08/2017)
* Fix: preferences not being honoured from spreadsheet worksheet
* Fix: inconsistent version number being reported by cfg.exe

### v2.0.20-beta (15/08/2017)
* Fix issue #5: "When using the --filename-setting preference, the specified setting is not considered to have been 'used'"
* Added --error-on-file-changed support
* Added --inhibit-write support

### v2.0.16-beta (29/07/2017)
* Fix issue #4: "ExitCode = Success if errors found during generation"

### v2.0.13-beta (08/09/2016)
* RazorTemplate now uses [RazorEngine] (https://github.com/Antaris/RazorEngine) internally. This fixes [Issue #1 - RazorTemplate does not support writing attributes with Razor content] (https://github.com/inex-solutions/configgen/issues/1)  
* PrettyPrint preferences renamed to XmlPrettyPrint
* XmlPrettyPrint moved from XmlTemplate to the output pipeline. This fixes [Issue #2 - Razor templates should support pretty-printing] (https://github.com/inex-solutions/configgen/issues/2)
* Preferences can now be specified in Excel spreadsheet, and in xml and razor templates.


### v2.0.7-beta (20/08/2016)
* Improvements to ConsoleRunner.  
* OutputDirectory support added.  
* Minor fixes.  


### v2.0.5-beta  (19/08/2016)  
* Razor & Xml template support.  
* Xls, xls, xml, csv settings support.  
* Console runner.  


### pre-alpha
* Razor template support.  
* Basic XML templa support.  
* No settings file support.  
* No runner support.  
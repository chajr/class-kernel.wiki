# Change Log
All notable changes to this project will be documented in this file.

## 0.3.1 - 2015-04-20
### Added
* Array merge with intiger key replacement [issue #63](https://github.com/chajr/class-kernel/issues/63)

### Fixed
* Fix collection [issue #65](https://github.com/chajr/class-kernel/issues/65)

## 0.3.0 - 2015-03-17
### Added
* Add unit tests [issue #58](https://github.com/chajr/class-kernel/issues/58) and [issue #7](https://github.com/chajr/class-kernel/issues/7)
* Insert different data format after creation [issue #54](https://github.com/chajr/class-kernel/issues/54)
* *Data methods rebuild [issue #51](https://github.com/chajr/class-kernel/issues/51)
* Data preparation in __constructor [issue #53](https://github.com/chajr/class-kernel/issues/35)
* Serialize by Zend\Serialize [issue #33](https://github.com/chajr/class-kernel/issues/33)
* CSV format support [issue #31](https://github.com/chajr/class-kernel/issues/31)
* Allow to turn on/off validation [issue #28](https://github.com/chajr/class-kernel/issues/28)
* Improve data validation [issue #24](https://github.com/chajr/class-kernel/issues/24)
* Created collection class [issue #4](https://github.com/chajr/class-kernel/issues/4) **(for now its not fully implemented)**
* Applied [Travis CI](https://travis-ci.com/) support for automatic tests
* Added **_beforeInitializeObject** method for BlueObject and Collection
* Added **destroy** magic method
* Allow to give closure for __is*__ and __not*__ magic methods
* Added INI files handling
* Allow to give many validation rules for one key (not only regular expression)

### Fixed
* Data preparation in __constructor [issue #48](https://github.com/chajr/class-kernel/issues/48)
* Data preparatnion lunch when its disabled [issue #47](https://github.com/chajr/class-kernel/issues/47)
* Fixed Register
* Fixed serialize skip objects


## 0.2.9 - 2014-11-29
### Fixed
* object creation fix [issue #52](https://github.com/chajr/class-kernel/issues/52)

## 0.2.8 - 2014-11-21
### Fixed
* Data preparation in __constructor [issue #48](https://github.com/chajr/class-kernel/issues/48)

## 0.2.7 - 2014-11-19
### Fixed
* DataReturn callback error on getData [issue #46](https://github.com/chajr/class-kernel/issues/46)

## 0.2.6 - 2014-11-10
### Fixed
* array_key_exist in _arrayToXml error [issue #44](https://github.com/chajr/class-kernel/issues/44)

## 0.2.5 - 2014-11-09
### Fixed
* keyDataChanged fix (fixed comparation between data set up in DATA array and data stored in originalDATA)

## 0.2.3 & 0.2.4 - 2014-11-08
### Fixed
* hasData error [issue #39](https://github.com/chajr/class-kernel/issues/39)
* solved some problems with versioning (final version set to **0.2.4**)

## 0.2.2 - 2014-11-04
### Fixed
* set data with check [issue #11](https://github.com/chajr/class-kernel/issues/11)

## 0.2.1 - 2014-10-27
### Fixed
* change all data with getData [issue #26](https://github.com/chajr/class-kernel/issues/26)
* getData with null key [issue #32](https://github.com/chajr/class-kernel/issues/32)

## 0.2.0 - 2014-10-22
### Added
* Implement default PHP interfaces [issue #27](https://github.com/chajr/class-kernel/issues/27)
* method naming changes [issue #25](https://github.com/chajr/class-kernel/issues/25)
  changed methods naming:
  * **getObjectError** to **returnObjectError**
  * **getOriginalData** to **returnOriginalData**
  * **hasDataChanged** to **dataChanged**
  * **hasErrors** to **checkErrors**
  * **clearObjectError** to **removeObjectError**
* data preparation [issue #21](https://github.com/chajr/class-kernel/issues/21)
* Add is magic method [issue #15](https://github.com/chajr/class-kernel/issues/15)
* More details about called objects [issue #14](https://github.com/chajr/class-kernel/issues/14)
* Add is magic method [issue #18](https://github.com/chajr/class-kernel/issues/18)
* compare objects [issue #13](https://github.com/chajr/class-kernel/issues/13)
* Documentation change [issue #20](https://github.com/chajr/class-kernel/issues/20)
* set data with check [issue #11](https://github.com/chajr/class-kernel/issues/11)

## 0.1.2 - 2014-10-10
### Fixed
* unserialize BlueObject [issue #22](https://github.com/chajr/class-kernel/issues/22)

## 0.1.1 - 2014-10-06
### Fixed
* _setClassCounter undefined index [issue #16](https://github.com/chajr/class-kernel/issues/16)

## 0.1.0 - 2014-10-05
### Added
* First release
* Xml object refactor [issue #1](https://github.com/chajr/class-kernel/issues/1)
* return BlueObject as stdClass [issue #2](https://github.com/chajr/class-kernel/issues/2)
* Finish BlueObject class [issue #3](https://github.com/chajr/class-kernel/issues/3)
* Add documentation [issue #5](https://github.com/chajr/class-kernel/issues/5)
* Add examples [issue #6](https://github.com/chajr/class-kernel/issues/6)
* Finish Register class [issue #8](https://github.com/chajr/class-kernel/issues/8)
* xml data handling [issue #9](https://github.com/chajr/class-kernel/issues/9)
* restoreData restore all date [issue #12](https://github.com/chajr/class-kernel/issues/12)
* Some errors fixed, and minor changes
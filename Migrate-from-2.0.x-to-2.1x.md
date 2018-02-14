> 2.0 describe the version of Polyfony 2 that instanciate Models/{Table}() objects upon Database->select()

> 2.0-alpha describes the version of Polyfony that instance only Polyfony/Record() objects upon Database->select()

### This how to is about 2.0 to 2.1, it is NOT about 2.0-alpha to 2.1

* rename your existing domain to domain.previous
* create a new polyfony project (`composer create-project sib-retail/polyfony domain`)
* do NOT remove the .git/.svn folders if that is offered to you
* `cp -R domain.previous/Bundles/* domain/Bundles/` (You may want to keep the new Tools bundle for a while)
* `cp domain.previous/Models/* domain/Models/`
* `cp domain.previous/Storage/Database/* domain/Storage/Database/`
* `cp -R domain.previous/Storage/Data/* domain/Storage/Data/`
* `cp -R domain.previous/Storage/Store/* domain/Storage/Store/`
* `cp domain.previous/Config/Dev.ini domain/Config/`
* `cp domain.previous/Config/Prod.ini domain/Config/`
* apply manually your settings from `domain.previous/Config/Config.ini` to `domain/Config.ini` (overriding existing values but not the whole file) 
* install what was in you previous `Vendor/` folder using composer require
* install any remaining library by hand in `Vendor/` (and map their namespace in `composer.json>autoload>psr-4`)
* execute a `composer dumpautoload`

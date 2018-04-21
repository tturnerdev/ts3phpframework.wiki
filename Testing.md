## Targets
| PHP | Database | Operating System | Character Encoding |
| - | - | - | - |
| 5.6, 7.x | Sqlite, Maria DB | Win, Mac, *nix | ASCII, UTF8 |

## Tooling

### PHPUnit

**Version:** `^4.8.35 || ^5.4.3 || ^6.0`

Note on PHP and PHPUnit version compatibility:
* PHPUnit version 6.x and higher only support PHP 7.x and higher.
* PHPUnit 6 refactored class names to PSR4, we provide backwards compatibility for tests written in PHPUnit 5.
* Please write new tests to be compatible with PHPUnit 6 and higher when developing on PHP 7 and higher.

### Travis CI [![Build Status](https://travis-ci.org/ronindesign/ts3phpframework.svg?branch=testing)](https://travis-ci.org/ronindesign/ts3phpframework)

**Overview:** https://travis-ci.org/ronindesign/ts3phpframework

### Coveralls [![Coverage Status](https://coveralls.io/repos/github/ronindesign/ts3phpframework/badge.svg?branch=testing)](https://coveralls.io/github/ronindesign/ts3phpframework?branch=testing)

**Version:** `^1.1 || ^2.0`

**Overview:** https://coveralls.io/github/ronindesign/ts3phpframework

### Code Climate [![Maintainability](https://api.codeclimate.com/v1/badges/2d622e0d178f85f5c363/maintainability)](https://codeclimate.com/github/ronindesign/ts3phpframework/maintainability) [![Test Coverage](https://api.codeclimate.com/v1/badges/2d622e0d178f85f5c363/test_coverage)](https://codeclimate.com/github/ronindesign/ts3phpframework/test_coverage)

**Overview:** https://codeclimate.com/github/ronindesign/ts3phpframework

### PHP Coding Standards Fixer

**Version:** `^2.0`

**Overview:** http://cs.sensiolabs.org/

### TS3AudioBot

_Used when testing commands that require a target client_

**Version:** `^8.0`

**Overview:** https://github.com/Splamy/TS3AudioBot

**Download (direct):** https://splamy.de/api/nightly/ts3ab/master/download

Example `wget -O TS3AudioBot.zip https://splamy.de/api/nightly/ts3ab/master/download && unzip TS3AudioBot.zip`

**Dependencies:** Mono `^5.10` | libopus | ffmpeg

Example: `sudo apt-get install libopus-dev ffmpeg`

_Mono install takes a few [extra steps](http://www.mono-project.com/download/stable/#download-lin)_

Running client: `cd TS3AudioBot/ && mono TS3AudioBot.exe`

## Pull Request Requirement

Any pull request that adds functional code must be accompanied by related (unit) test(s).

While unit tests are required, additional levels of testing, e.g. integration or acceptance, are greatly appreciated, but not required.

We also recommend (but not require) you check your contribution against PSR for coding standards.
You can easily check PSR-2 compliance with PHP CS Fixer already installed by composer:

`php -n -d memory_limit=768M vendor/bin/php-cs-fixer fix --config=.php_cs --verbose --dry-run`

If you want to include code diff (warning: may output lots of text), you can use `--diff` flag:

`php -n -d memory_limit=768M vendor/bin/php-cs-fixer fix --config=.php_cs --verbose --diff --dry-run`

## Testing Types

**Unit**

Tests that [check one thing, and check it well](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well) by being precise, unassuming, and leaving no room for error or ambiguity. Typically these tests are checking logic and corner cases, e.g. boundary conditions, to make sure nothing breaks when refactoring or adding to the framework.

These tests are usually performed on class methods, prioritizing those which modify, manipulate, or format data from one state to another, e.g. _Helper_ class methods.

**Integration**

Integration tests target inter-class logic, ensuring that classes work together as expected, as well as other components of the system. These tests also target interactions with the TeamSpeak 3 server, as it takes the place of an interface in traditional integration testing.

Interface testing may include checking for default values, responses, or other initial state or state manipulation, including modifying, adding, and removing content from the TeamSpeak 3 server. In these tests, it's critical to perform only one action, then test the resulting state. Otherwise, side-effects can cascade, costing more time for a contributor to troubleshoot what happened.

**Functional**

Functional tests check the expected or required state and behavior of the working environment. While these tests may be few, they are important in checking for dependencies that the framework and TeamSpeak 3 server expect. These tests will catch missing requirements or environments with incompatible state, e.g. checking if language or system modules exist and are correct version.

**System**

System tests check for inconsistencies between environments. Tests may include anything from different operating system or kernel, architecture, or word size to filesystem case sensitivity, default line endings, or character encoding.

**Stress**

Stress tests check for invalid, erroneous, or unexpected data when the system is under unfavorable conditions. Tests include checking for race conditions, (async) message order, blocking, dropped or missed data, and ungraceful timeouts. To clarify, this is not performance testing.

**Acceptance**

Acceptance or operational tests are performed from the end-user's perspective and check responses or effects of the framework given an input or action. These tests may be performed from both a developer and non-developer user context. In some cases, e.g. the html viewer, the end-user is not the developer using the framework, but rather the user viewing a final product, e.g. in a web browser, and this context must be tested as well.

## Mock / Database
When possible, mock objects are used to imitate different states of a TeamSpeak 3 server. However, in some cases it's easier to use existing data directly from the TeamSpeak 3 server. We want to test the actual, real state of TeamSpeak 3 when it's deployed, since it may change over time. We want to reduce the risk of making an inaccurate assumption of the initial data state when TeamSpeak 3 is installed.

In cases where we use the database, the test suite assumes existing data in one of the following states:
* None - No database (sqlite file missing, specified Maria DB unavailable). This is unusual.
* Default - Data strictly matches what TeamSpeak 3 adds when installed.
* Active - Data exists and is not in the `Default` state. Assume user is currently using this database.

It’s important to distinguish between persistent and non-persistent database content in the test suite. When phpunit is invoked, the test suite wipes the test database clean and performs a clean installation. This data – such as the default content – is persistent through the tests and is considered the `Default` state of the database.

Database modifications made during test, on the other hand, are not persistent. Before each test, the suite opens a MySQL transaction (START TRANSACTION) with autocommit disabled, and at the end of each test the transaction is rolled back (ROLLBACK). This means that database operations performed from within a test, such as the creation of test fixtures, are discarded after each test. For more information on transactions, see the official MySQL documentation, and especially the section on statements that trigger commits.


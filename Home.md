# ezDB
_ezDB is a light ORM that makes it easy and fast to deal with databases._

_This project was inspired by [ezSQL](https://github.com/ezSQL/ezsql) and [Laravel Eloquent](https://github.com/illuminate/database). It borrows most of its syntax from Eloquent and I would like to thank all the awesome developers that worked have worked on it._


# Install

## With Composer

ezDB can be installed using composer by running the command below,

`terminusstudio/ezdb`

and require the `autoload.php` file in your script.

`require_once __DIR__ . '/vendor/autoload.php';`

## Without Composer

For a simple project, ezDB can also be included manually. Follow the steps below:

1. Download the latest [release from here](https://github.com/TerminusStudio/ezDB/releases/).
2. Extract the **ezDB** folder to your project.
3. In your program include the following line,

`require_once '<PATH TO ezDB>/load.php';`

4. This will include all the files that are necessary for ezDB to function. To improve performance, create a copy of load.php and include only the classes that you will use.

# Connections

# License
Copyright © 2020-2021 Terminus Studio
Licensed under the MIT license, see LICENSE.md for details.

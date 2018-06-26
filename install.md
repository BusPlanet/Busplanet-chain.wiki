# **Busplanet-chain Installation**

# System Environment
###  Ubuntu 14.04 (LTS) - x86_64
#### Install essentials:

* `$ sudo apt-get update`
* `$ sudo apt-get install curl build-essential python`

#### Install SQLite3 (version 3.8.2):
* `$ apt-get install -y sqlite3`

#### Install Node.js (version 4.6.2) + npm:
* `$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash`
* `$ nvm install 4.6.2`

### MAC OSX (>=10.9)
#### Install Homebrew
* `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

#### Install SQLite3:
* `brew install sqlite3`

#### Install Node.js (version 4.6.2) + npm via the macOS installer

# Installation

#### Install grunt-cli (globally):
* `$ npm install grunt-cli -g`

#### Install bower (globally):
* `$ npm install bower -g`

#### Clone Busplanet-chain：
* `$ git clone https://github.com/BusPlanet/Busplanet-chain.git`

#### Install node modules:
* `$ cd Busplanet-chain`
* `$ npm install`

#### Build the user-interface:
* `$ cd public`
* `$ npm install`
* `$ bower install`
* `$ grunt release`

# Launch
#### To launch Busplanet-chain:
* `$ node app.js`

**NOTE**: The **port**, **address** and **config-path** can be overridden by providing the relevant command switch:

* `$ node app.js -p [port] -a [address] -c [config-path]`

# Tests
Before running any tests, please ensure Busplanet is configured to run on a local testnet (this is the default), and not the mainnet.

#### Install mocha (globally):
* `$ npm install mocha -g`

#### Run the test suite:
* `$ npm test`

#### Run individual tests:
* `$ mocha test/lib/accounts.js`
* `$ mocha test/lib/transactions.js`

# License
#### The MIT License (MIT)

#### Copyright (c) 2018 Busplanet
#### Copyright (c) 2014-2015 Crypti
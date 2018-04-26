If you want to use the BitGoExpress of this SDK you need to install the BitGo Express

# BitGo Express Installation

First you need to install and run the bitgo-express executable. Bitgo-Express is a Nodejs program contained within the BitGo SDK repository, so you need to install the SDK's source code. You can do this two ways, depending on whether you want to use npm or git to install it. Both ways are equally straightforward and give you access to the SDK source code, so choose whichever you like:

```shell
# Using git
git clone https://github.com/BitGo/BitGoJS
cd BitGoJS
./bin/bitgo-express
```

```shell
# Using NPM
mkdir bitgo-express
cd bitgo-express
npm init
npm install bitgo
./node_modules/bitgo/bin/bitgo-express
```

# BitGoSDK PHP Initialization

You can see the BitGoSDK PHP installation guide [here](https://github.com/neto737/BitGoSDK-PHP/wiki/Installation)

```php
require 'vendor/autoload.php';

use neto737\BitGoSDK\BitGoExpress;
use neto737\BitGoSDK\Enum\CurrencyCode;

$hostname = 'localhost'; //THE HOSTNAME YOU INSTALLED THE BITGOEXPRESS (1st step)
$port = 3080; //THE PORT YOU SET IN YOUR BITGOEXPRESS INSTALLATION
$coin = CurrencyCode::BITCOIN_TESTNET; //THE COIN YOU WANT TO USE

$bitgoExpress = new BitGoExpress($hostname, $port, $coin);
$bitgoExpress->accessToken = 'YOUR_API_KEY_HERE'; //YOUR API KEY (you can get it using 'login' function of this SDK)
$bitgoExpress->walletId = 'YOUR_WALLET_ID_HERE';
```
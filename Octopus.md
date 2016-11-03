Octopus is the smart-card ticketing system in use in Hong Kong.

Octopus cards are FeliCa cards.  They are readable by the [official Octopus App](http://www.octopus.com.hk/customer-service/checking-your-balance-and-transactions/octopus-app/en/index.html), but only with an internet connection.

**nfcard** has a reader for this: [FelicaReader](https://github.com/sinpolib/nfcard/blob/master/src/com/sinpo/xnfc/nfc/reader/FelicaReader.java).

All references to FeliCa Codes are little endian, and references to card data are big endian.

## Detecting

FeliCa card normally respond to a poll for all System Codes, and polling for Service Codes in a System Code, however Octopus does not always do this.  Instead, detection is done by explicitly polling for Octopus' System Code (`0x0880`) and then the hidden Service Code (`0x0117`) is read.

## Balance data

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
0     | 4    | 4      | Balance in 0.1 dollar units plus 350  (eg: `401` = `5.1 HKD`)


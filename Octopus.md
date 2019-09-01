**Octopus** is the smart-card ticketing system in use in Hong Kong.

Early **[[Shenzhen Tong]]** (SZT) cards are a similar system used in Shenzhen, PRC.  Current [[Shenzhen Tong]] cards are ISO7816 based cards, and use a different reader.

There are also **Hu Tong Xing** (互通行) cards which are dual-purpose Octopus and first-generation SZT cards.

Octopus uses [[Sony FeliCa|FeliCa]] card media.  They are readable by the [official Octopus App][], but only with an internet connection.

**nfcard** has a reader for this: [FelicaReader](https://github.com/sinpolib/nfcard/blob/master/src/com/sinpo/xnfc/nfc/reader/FelicaReader.java).

All references to [[FeliCa]] Codes are little endian, and references to card data are big endian.

Metrodroid supports Octopus and first-generation SZT cards since v2.9.29.

## Detecting

[[FeliCa]] cards normally respond to a poll for all System Codes, and polling for Service Codes in a System Code, however Octopus does not always do this.  Instead, detection is done by explicitly polling for Octopus' System Code (`0x0880`) and then the hidden Service Code (`0x0117`) is read.

Shenzhen Tong cards have System Code `0x8005` and Service Code `0x0118`.

## Balance data

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
0     | 4    | 4      | Balance in units of 0.1 HKD, plus 500  (eg: `551` = `5.1 HKD`)

**Note:** For Shenzhen Tong, the balance is in `CNY` rather than `HKD`.

**Note:** As of 2017-10, [cards allow a negative balance of up to 50 HKD][octopus-negative] (previously 35 HKD). This results in the balance being encoded differently.


[octopus-negative]: https://www.octopus.com.hk/en/consumer/customer-service/faq/get-your-octopus/about-octopus.html#3532
[official Octopus App]: https://www.octopus.com.hk/customer-service/checking-your-balance-and-transactions/octopus-app/en/index.html
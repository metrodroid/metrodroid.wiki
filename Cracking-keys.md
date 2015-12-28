# Mifare Classic

Mifare Classic is used by many older public transit smartcard systems.  There is a newer revision of the card, Mifare Plus, which can emulate Mifare Classic cards without the security flaws.

In order to continue, you'll need a Linux computer with a libnfc-compatible NFC device.

**TODO:** Document adafruit/dx kit builds

## libnfc configuration file

```
$ cat /etc/nfc/libnfc.conf
device.name = "pn532"
device.connstring = "pn532_uart:/dev/ttyUSB0:115200"
```

This is for a PN532 NFC chipset connected via UART, with a USB-UART adapter on `/dev/ttyUSB0`.  You may need to be in the `dialout` group in order to write to the serial device.

## Have no keys at all?

You'll want to begin by using `mfcuk`.  This tool is basically unmaintained, and **does not** function against current libnfc.  The current `master` version of `mfcuk` does not work either.  You'll need current `libnfc` for the second tool, so this will walk through building it in a different prefix.

Check out nfc-tools/libnfc@6752951, and nfc-tools/mfcuk@1b6d022, and install these into a different prefix, eg:

```
./configure --prefix=$HOME/nfc/prefix --with-drivers=pn532_uart,pn53x_usb --enable-serial-autoprobe
```

Once you have built both tools, you can then run it with:

```
LD_LIBRARY_PATH=$HOME/nfc/prefix/lib/ ~/mfcuk/src/mfcuk -C -R 3:A -o mycard.mfc -v 3 -s 250 -S 250
```

There should be a lot of output given to stdout.  You want the `diff Nt` value to stay below about 300, and `auths <= diff Nt * 256`.  If the numbers stay about the same, or the number of `diff Nt` increases above 300, then there is either an issue with your reader, or you have a Mifare Plus card.

This process should not take more than an hour.

Once this is complete, you will get output with a 6 byte key (represented as 10 hex digits; ie: base16 encoded) for one of the sectors.  From here you can proceed with the instructions for "At least 1 known key"

## At least one known key?

nfc-tools/mfoc works with the current version of libnfc.  You should be able to just clone the repository and build it against your system libnfc.

You run the tool, specifying keys like the following:

```
~/mfoc/src/mfoc -O mycard.mfc -k 112233445566 -k 665544332211
```

You can specify many keys, and there are also some hard coded default keys you can try.

This should take no more than an hour.

After this is complete, you will have a complete (binary) dump of the card in `mycard.mfc`, as well as a list of keys.

## Importing keys for Farebot

You only need one of the sets of keys (either the A key or the B key) in order to read the data on the card.  You don't need to specify it many times.

In the `extra` folder there is a tool [textkeys_to_farebotkeys](https://github.com/micolous/farebot/blob/master/extra/textkeys_to_farebotkeys.py) which will take a newline separated, base16 encoded list of keys, and turn it into a farebotkeys file:

```
$ python extra/textkeys_to_farebotkeys.py keyw.txt -o keys.farebotkeys
16 keys added
```

Once this is complete, copy the file to your phone, then open it.  Farebot M will then prompt you to scan the card the keys are for, and it will be added to your local database.

## Importing card dumps

If you want to do some testing, or your phone doesn't support Mifare Classic, you can import the mfc dump files from mfoc with [mfcdump_to_farebotxml](https://github.com/micolous/farebot/blob/master/extra/mfcdump_to_farebotxml.py):

```
$ python extra/mfcdump_to_farebotxml.py mycard.mfc -o mycard.xml
```

You can then copy this to your phone.  Then import it with "Scanned Cards" > "Import" > "Import from File".  This also works with Google Drive.

# Mifare Desfire / EV1

Need more information here. Information suggests that this is difficult.
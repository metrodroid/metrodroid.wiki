Zolotaya Korona (Russian: Золотая Корона, translation: Golden Crown) is a system present in many Russian cities. Full list is available from their website: t-karta.ru . They use MFC cards.

#Layout

* Sector 0 is MAD. Key is standard MAD key (a0a1a2a3a4a5)
* Sector 4 is trip and refill data (MAD type 0x18ee)
* Sector 6 is the purse (MAD type 0x18ee)
* Sector 15 is card information sector (MAD type 0x0005)
* All other sectors are empty and unused

# Sector 4

Block 0

|---------------|-------------|-----------------|----------------|
| Start (bytes) | End (bytes) | Length (bytes)  | Description    |
|---------------|-------------|-----------------|----------------|
|               |             |                 |                |
|---------------|-------------|-----------------|----------------|
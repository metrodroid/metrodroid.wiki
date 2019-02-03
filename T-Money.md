T-Money is a system used in South Korea.

They are ISO7816-based cards. The application has ID `d4100000030001` with ISO7816 files and few own commands.

A variant of T-Money is used by [[Snapper Plus cards (Wellington, New Zealand)|Snapper]].

## Applications

### d4100000030001

This is the main T-Money application (KS X 6923/6924).

All date/times are BCD-encoded YYYYMMDD[HHMMSS].

#### FCI, tag b0

Start byte | End byte | Length | Meaning
-----------|----------|--------|---------
0          | 0        | 1      | `CARDTYPE` Card identification code
1          | 1        | 1      | `ALG` Encryption algorithm
2          | 2        | 1      | `VK` Keyset version
3          | 3        | 1      | `IDCENTER` Issuer ID, allocated by Korea Electronic Payment Industry Association
4          | 11       | 8      | `CSN` Card number (binary-coded decimal), issuer ID is first three bytes
12         | 16       | 5      | `IDTR` Card usage authentication ID (binary-coded decimal)
17         | 20       | 4      | `DISS` Date of issue (YYYYMMDD, binary-coded decimal)
21         | 24       | 4      | `DEXP` Expiry date (YYYYMMDD, binary-coded decimal)
25         | 25       | 1      | `USERCODE` Card-holder identification code
26         | 26       | 1      | `DISRATE`
27         | 30       | 4      | `BALMAX`
31         | 32       | 2      | `BRA` (binary-coded decimal)
33         | 36       | 4      | `MMAX`
37         | 37       | 1      | `DISRATE`
38         | 37       | 1      | `DISRATE`
39         | 46       | 8      | `RFU`


##### `CARDTYPE`

* `0x10`: Post-pay card
* `0x15`: Mobile post-pay card
* Other values reserved for future use

##### `ALG`

* `0x00`: SEED
* `0x10`: 3DES
* Other values reserved for future use

##### `IDCENTER`

* `0x00`: Reserved
* `0x01`: Korea Financial Telecommunications and Clearings Institute (금융결제원)
* `0x02`: A-CASH (?) (에이캐시)
* `0x03`: Mybi (마이비)
* `0x04`: Reserved
* `0x05`: V-Cash (?) (브이캐시)
* `0x06`: Mondex Korea (몬덱스코리아)

* `0x0a`: Reserved

#### Balance command

* Class: `0x90`
* Command: `0x4c`
* P1: 0
* P2: 0

Returns 4 bytes representing balance in big-endian in wons.

#### Directory d4100000030001

##### File 1

##### File 2 (`EFPERSE_INFO`)

##### File 3 (`EFTRANS`)

##### File 4 (`EFPURSE`)

Transaction records. Each record has following layout:

Start byte | End byte | Length | Meaning
-----------|----------|--------|---------
0          | 0        | 1      | Transaction type (1 = trip, 2 = topup)
1          | 1        | 1      | Unknown
2          | 5        | 4      | `BALEP` New balance
6          | 9        | 4      | `NTEP` Transaction number
10         | 13       | 4      | `M` Fare
14         | 21       | 8      | `IDSAM` Terminal ID (binary-coded decimal)
22         | 25       | 4      | `NTSAM` Terminal transaction number (per-terminal)
26         | 32       | 7      | `TIME` Timestamp (binary-coded decimal)
33         | 39       | 7      | (reserved for future use) Always zero
40         | 43       | 4      | (reserved for future use) Unknown
44         | 45       | 2      | (reserved for future use) Always zero

##### File 5


## References

* KS X 6923 / 6924 (only available in Korean)
* [TTAK.KO 12.0240](http://www.tta.or.kr/include/Download.jsp?filename=stnfile/TTAK.KO-12.0240_[2].pdf) (in Korean)

  Section 10 (모바일 후불 파일시스템 / `com.moiba.applet.credittransport`) describes AID `d4100000030001`.

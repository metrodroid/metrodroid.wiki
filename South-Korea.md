**South Korea** uses a national interoperable transportation card system, **One Card All Pass**. In addition to public transportation fares, it can be used to pay for small retail purchases and road tolls.

This is built on multiple layers:

* **ISO 7816**: This sits ontop of the **ISO 14443 Type A** (NFC) radio interface, and specifies the basic command protocol and application selection procedures.  This is the same protocol used by EMV (credit cards).

* The transaction layer is split between two standards (only written in Korean, and can only be purchased):

  * **KS X 6923:** Describes the purchase SAM (Secure Application Module), which is embedded in ticket validators and other systems that need to communicate with the user's payment card.
  * **KS X 6924:** Describes a mechanism for processing transactions on a contactless smart card

* **[국토해양부 고시 제2010-180호](http://molit.go.kr/USR/I0204/m_45/dtl.jsp?idx=6869) (Ministry of Land Transportation Notice 2010-180)**, 교통카드 관련 장비의 전국호환성 인증 요령 (National Compatibility Certification of Transportation Card Equipment), only written in Korean, but freely available.

  Compatibility between Korean transportation cards is legislated in this document (and is amended several times in supplementary notices), and also describes the protocols. However the value of the Config DF AID (`a0000004520001`) is not recorded.

**Note:** Many of the standards use the term "IC" as a synonym for _smartcard_. This totally different to the [[Japanese IC system|IC (Japan)]].

In addition to usage on public transportation, the card/protocol may also be used for highway tolls and other retail payments.

**T-Money** has multiple types of cards in use:

* Single journey ticket: unknown -- does not appear to read successfully.

* T-Money (contactless pre-paid/post pay IC card): These are ISO7816-based cards, with a data format and some extra proprietary commands defined in KS X 6924.  Their AID is `d4100000030001`.

  A variant of T-Money is used by [[Snapper Plus cards (Wellington, New Zealand)|Snapper]].

**U-Pass** (유패스) is a different transit ticketing system (the first MIFARE Classic-based transit ticketing system, introduced in 1996).

## Applications

AID              | Name        | Operator
-----------------|-------------|-------------------------
`a0000004520001` | Config DF   | _all_ except [[Snapper]] and Cashbee
`d4100000030001` | [[Snapper]] | Korea Smart Card Corp and Snapper Services Ltd.
[`d4100000030001`](#d4100000030001) | T-Money     | Korea Smart Card Corp
[`d4100000140001`](#d4100000140001) | Cashbee     | EB Card Corporation
`d4100000300001` | MOIBA       | Korea Mobile Industry Association
`d4106509900020` | K-CASH      | Korea Financial Telecommunications & Clearings Institute

* All date and times are BCD-encoded:

  * `YYYYMMDD` for dates
  * `YYYYMMDDHHMMSS` for timestamps (date + time)

* Multi-byte integers are big endian unless otherwise specified.

* All currency values are in won (or cents, for [[Snapper]])

### a0000004520001

This is the `CONFIG DF`.  This not on [[Snapper]] cards.

Selecting the application returns the `FCI` (BER tag `6f`), which has the tags:

* tag `84`: DF Name (`a0000004520001`)
* tag `a5`: Proprietary template:

  * tag `50`: 2 bytes: `01 00` for pre-paid cards, `11 00` for post-paid cards.
  * tag `47`: 2 bytes: Supported protocols (big-endian bitfield)
  * tag `43`: 1 byte: `IDCENTER` (see below)
  * tag `11`: 5 bytes, optional: command to get balance, as `CLA INS P1 P2 ReturnLength`, eg: `90 4c 00 00 04`
  * tag `4f`: 5-16 bytes: AID of main application (ADF AID), eg: `d4 10 00 00 03 00 01`
  * tag `9f10`: multiple of 3 bytes: Additional information file references, as: file type (3 bits), SFI (5 bits), max length (2 bytes). File type `0b001`: "transparent / read binary", `0b111`: "cyclic record / read record".
  * tag `45`: 1 byte, optional: `USERCODE` (see below)
  * tag `5f24`: 2 bytes: expiry date, as `YYMM` (BCD)
  * tag `12`: 8 bytes, required for post-paid: Card serial number (`CSN`), as BCD
  * tag `13`: 8 bytes, optional: Operator-assigned card serial number, may be different to `CSN`
  * tag `bf0c`: optional: FCI issuer-discretionary information.

The tag `a5` of the FCI is also repeated in SFI file 1 record 1, as tag `87`.

#### Supported protocols (`a5`/`47`)

* bit 0: ISO 14443-3
* bit 1: ISO 14443-4
* bit 2: Config DF
* bit 3: HighPass / Hi-Pass (used for paying highway tolls)
* bit 4-15: reserved

### d4100000030001

The main **T-Money** application (ADF), which implements KS X 6924.  This is also present on [[Snapper]].

Selecting the application returns the `FCI` (BER TLV tag `6f`). Inside is the purse information (tag `b0`):

#### FCI (`6f`), tag b0: Purse information

Start byte | End byte | Length | Meaning
-----------|----------|--------|---------
0          | 0        | 1      | `CARDTYPE` Card identification code
1          | 1        | 1      | `ALG` Encryption algorithm
2          | 2        | 1      | `VK` Keyset version
3          | 3        | 1      | `IDCENTER` Issuer ID, allocated by Korea Electronic Payment Industry Association
4          | 11       | 8      | `CSN` Card number (binary-coded decimal), issuer ID is first three bytes
12         | 16       | 5      | `IDTR` Card usage authentication ID (binary-coded decimal)
17         | 20       | 4      | `DISS` Date of issue
21         | 24       | 4      | `DEXP` Expiry date
25         | 25       | 1      | `USERCODE` Card-holder identification code
26         | 26       | 1      | `DISRATE` Discount rate ID
27         | 30       | 4      | `BALMAX` Maximum balance that may be applied to the card
31         | 32       | 2      | `BRA` Branch code (binary-coded decimal)
33         | 36       | 4      | `MMAX` One-time transaction limit
37         | 37       | 1      | `TCODE` Telecommunications carrier ID
38         | 37       | 1      | `CCODE` Credit card/bank company ID
39         | 46       | 8      | `RFU` _reserved_

#### Additional commands

CLA    | INS    | P1     | P2     | Name        | Description 
-------|--------|--------|--------|-------------|-------------
`0x90` | `0x4c` | `0x00` | `0x00` | Get Balance | Returns 4 bytes, the pre-paid card's balance.
`0x90` | `0x78` | _id_   | `0x00` | Proprietary Get Record | Gets some record from the card, meaning unknown. _id_ is a value between `0x00` and `0x0f`. Records are always 16 bytes long. Seen on the [[Snapper]] app.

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

### d4100000140001

The main **Cashbee** application (ADF), which implements KS X 6924.

Selecting the application returns the `FCI` (BER TLV tag `6f`).

TODO: finish writing this

#### Additional commands

CLA    | INS    | P1     | P2     | Name        | Description 
-------|--------|--------|--------|-------------|-------------
`0x90` | `0x4c` | `0x00` | `0x00` | Get Balance | Returns 4 bytes, the pre-paid card's balance.


## IDs

These values are specific to T-Money, unless otherwise specified. Other users of KS X 6924 may assign different meanings to these values.

### `CARDTYPE`

* `0x00`: Pre-paid card
* `0x10`: Post-pay card
* `0x15`: Mobile post-pay card
* Other values reserved for future use

### `ALG` (Encryption algorithms)

* `0x00`: [SEED](https://en.wikipedia.org/wiki/SEED)
* `0x10`: [3DES](https://en.wikipedia.org/wiki/Triple_DES)
* Other values reserved for future use

### `IDCENTER` (Issuer ID)

Values from `CFIP.ST.FINIC-2012` and `TTAK.KO 12.0240`.

* `0x00`: _reserved_
* `0x01`: [Korea Financial Telecommunications and Clearings Institute](https://en.wikipedia.org/wiki/Korea_Financial_Telecommunications_%26_Clearings_Institute) (금융결제원)
* `0x02`: A-CASH (에이캐시) (Also used by [[Snapper]])
* `0x03`: [Mybi](https://en.wikipedia.org/wiki/Mybi) (마이비)
* `0x04`: _reserved_
* `0x05`: V-Cash (브이캐시)
* `0x06`: [Mondex Korea](https://en.wikipedia.org/wiki/Mondex) (몬덱스코리아)
* `0x07`: [Korea Expressway Corporation](https://en.wikipedia.org/wiki/Korea_Expressway_Corporation) (한국도로공사)
* `0x08`: [Korea Smart Card Corporation](https://en.wikipedia.org/wiki/T-money) (한국스마트카드)
* `0x09`: [KORAIL Networks](https://en.wikipedia.org/wiki/Korail) (코레일네트웍스)
* `0x0a`: _reserved_
* `0x0b`: EB Card Corporation (이비카드)
* `0x0c`: [Seoul Bus Transport Association](https://en.wikipedia.org/wiki/Seoul_Buses) (서울특별시버스운송사업조합)
* `0x0d`: Cardnet (카드넷)

### `USERCODE` (Card-holder ID)

"Standard" here refers both `CFIP.ST.FINIC-2012` and `교통카드 관련 장비의 전국호환성 인증 - 신청 안내 매뉴얼 2014. 4`.  `TTAK.KO 12.0240` indicates some values differently – this is either an error, or something specific to those cards.

Code   | Standards    | TTAK.KO 12.0240
-------| ------------ | ----------------
`0x01` | Normal (일반) | Normal (일반)
`0x02` | Child (어린이) | Child (어린이)
`0x03` | Youth (청소년) | _reserved_
`0x04` | Senior (경로) | Youth (청소년)
`0x05` | Disabled (장애인) | _reserved_
`0x06` | _not indicated_ | Senior (경로)
`0x07` - `0x0e` | _not indicated_ | _reserved_
`0x0f` | _not indicated_ | Test (테스트)
`0x11` | Bus (버스) | _not indicated_
`0x12` | Lorry/truck (화물차) | _not indicated_
`0xff` | _not indicated_ | Inactive (비활성)

Bus and lorry/truck fare types are probably used for toll road passes.

Other values are not indicated in any of the standards documents.

### `DISRATE` (Discount rate ID)

Values from `TTAK.KO 12.0240`.

* `0x10`: Disabled, basic (장애, 기본)
* `0x11`: Disabled, companion (장애, 동반 무임)
* `0x12` - `0x1f`: _reserved_
* `0x20`: Veteran, basic (유공, 기본)
* `0x21`: Veteran, companion (유공, 동반 무임)
* `0x22` - `0x2f`: _reserved_

### `TCODE` (Telecommunications carrier ID)

Values from `TTAK.KO 12.0240`.

* `0x01`: [SK Telecom](https://en.wikipedia.org/wiki/SK_Telecom)
* `0x02`: [Korea Telecom (KT)](https://en.wikipedia.org/wiki/KT_Corporation)
* `0x03`: [LG Uplus](https://en.wikipedia.org/wiki/LG_Uplus)

### `CCODE` (Credit card / bank ID)

Values from `TTAK.KO 12.0240`.

* `0x01`: [KB Kookmin Bank](https://en.wikipedia.org/wiki/KB_Financial_Group_Inc) (국민)
* `0x02`: [Nonghyup Bank](https://en.wikipedia.org/wiki/Nonghyup_Bank) (농협)
* `0x03`: [Lotte Card](https://en.wikipedia.org/wiki/Lotte_Card) (롯데)
* `0x04`: [BC Card](https://en.wikipedia.org/wiki/BC_Card) (비씨)
* `0x05`: [Samsung Card](https://en.wikipedia.org/wiki/Samsung_Card) (삼성)
* `0x06`: [Shinhan Bank](https://en.wikipedia.org/wiki/Shinhan_Bank) (신한)
* `0x07`: [Citibank Korea](https://en.wikipedia.org/wiki/Citibank_Korea) (씨티)
* `0x08`: [Korea Exchange Bank](https://en.wikipedia.org/wiki/Korea_Exchange_Bank) (외환)
* `0x09`: [Woori Bank](https://en.wikipedia.org/wiki/Woori_Bank) (우리)
* `0x0a`: [Hana SK Card](https://en.wikipedia.org/wiki/Hana_Financial_Group) (하나 SK)
* `0x0b`: [Hyundai Capital Services](https://en.wikipedia.org/wiki/Hyundai_Capital) (현대)

## References

* [교통카드 관련 장비의 전국호환성 인증 - 신청 안내 매뉴얼 2014. 4.](https://www.kaia.re.kr/portal/cmm/fms/FileDown.do?atchFileId=FILE_000000000008766&fileSn=1): Describes the Config DF (`a0000004520001`), only available in Korean.

* [CFIP.ST.FINIC-2012 - Standards for Financial IC Cards Specification](https://www.bok.or.kr/portal/bbs/B0000239/view.do?nttId=182187&menuNo=200729&pageIndex=1): Describes the Config DF, only available in Korean.

* [KS X 6923](https://kssn.net/en/search/stddetail.do?itemNo=K001010104925): Describes the interface for the Payment SAM (Secure Access Module), only available in Korean.  This is a SIM form factor contact smartcard, which is embedded in the validator units.

  See notes below: this isn't really useful.

* [KS X 6924](https://kssn.net/en/search/stddetail.do?itemNo=K001010104929): Describes the interface for the user card, only available in Korean.

  See notes below: this isn't really useful.

* [TTAK.KO 12.0240](http://www.tta.or.kr/include/Download.jsp?filename=stnfile/TTAK.KO-12.0240_[2].pdf) 모바일 후불 교통카드 - Mobile Deferred Payment Traffic Card (in Korean)

  This describes a superset of KS X 6924 for applets to be embedded in a mobile phone SIM card (AID `d410 000030 0001 00 0001`) -- but this also describes most of the data format and command set for regular cards as well (AID `d410 000003 0001`) in Section 10 (모바일 후불 파일시스템 / `com.moiba.applet.credittransport`).

  Section 12 describes the Config DF (`a0000004520001`).

  This disagrees with other documents about `USERCODE` values.

**The KS X 6923/6924 standards documents aren't really that helpful,** and only document a handful of commands which are used for transactions (ie: you can't fetch the balance or travel history):

CLA  | INS  | 7816-4 | 6923 | 6924 | Description
-----|------|--------|------|------|----------------
`00` | `A4` | ✅     | ❌   | ✅  | Generic select file/application command
`00` | `B0` | ✅     | ❌   | ✅  | Generic read binary command
`00` | `B2` | ✅     | ❌   | ✅  | Generic read record command
`00` | `C0` | ?      | ❌   | ✅  | Get Response
`00` | `D6` | ✅     | ❌   | ✅  | Generic update binary command
`00` | `DC` | ✅     | ❌   | ✅  | Generic update record command
`00` | `E2` | ✅     | ❌   | ✅  | Generic append record command
`80` | `02` | _n/a_  | ✅   | ❌  | Initialise SAM
`80` | `04` | _n/a_  | ✅   | ❌  | Credit SAM
`80` | `22` | _n/a_  | ✅   | ❌  | Re-initialise SAM
`80` | `44` | _n/a_  | ✅   | ❌  | Re-credit SAM
`80` | `46` | _n/a_  | ✅   | ❌  | Initialise SAM for cancellation
`80` | `48` | _n/a_  | ✅   | ❌  | Cancel SAM
`80` | `4C` | _n/a_  | ✅   | ❌  | Update SAM key
`80` | `A0` | _n/a_  | ✅   | ❌  | Get info (for challenge-response authentication)
`80` | `A2` | _n/a_  | ✅   | ❌  | Get auth
`80` | `A8` | _n/a_  | ✅   | ❌  | Register center
`90` | `02` | _n/a_  | _n/a_ | ✅  | Initialise card
`90` | `04` | _n/a_  | _n/a_ | ✅  | Purchase card
`90` | `4C` | _n/a_  | _n/a_ | ❌  | Get pre-paid card balance
`90` | `78` | _n/a_  | ?    | ❌  | Proprietary "get record"-like command

* This indicates whether the command is documented in a particular standard, not whether or not it is supported.
* CLA `80` and `90` are used for proprietary commands in ISO 7816-4, so won't be documented there.

These standards don't document the `CONFIG DF` or the `AID`. You're better off searching for the AIDs on the internet, you will find _much_ more detail.

### Other related documents

* [국토교통부 고시 제2010-357호](http://molit.go.kr/USR/I0204/m_45/dtl.jsp?idx=7067) (Ministry of Land, Transport and Communications Notice 2010-367): Establishes a certification fee for conformance testing against [국토해양부 고시 제2010-180호](http://molit.go.kr/USR/I0204/m_45/dtl.jsp?idx=6869).



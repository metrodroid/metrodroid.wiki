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
4          | 12       | 8      | Card number (binary-coded decimal)
17         | 18       | 2      | Year of issue (binary-coded decimal)
19         | 19       | 1      | Month of issue (binary-coded decimal)

#### Balance command

* Class: 90
* Command: 4c
* P1: 0
* P2: 0

Returns 4 bytes representing balance in big-endian in wons.

#### Directory d4100000030001

##### File 1

##### File 2

##### File 3

##### File 4

Transaction records. Each record has following layout:

Start byte | End byte | Length | Meaning
-----------|----------|--------|---------
0          | 0        | 1      | Transaction type (1 = trip, 2 = topup)
1          | 1        | 1      | Unknown
2          | 5        | 4      | New balance
6          | 9        | 4      | Transaction counter
10         | 13       | 4      | Fare
14         | 25       | 12     | Looks like some kind of terminal ID
26         | 32       | 7      | Timestamp
33         | 39       | 7      | Always zero
40         | 43       | 4      | Unknown
44         | 45       | 2      | Always zero

##### File 5


## References

* KS X 6923 / 6924 (only available in Korean)

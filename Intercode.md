The Intercode standard (NF P99-405-1) is used by many French transit companies. The standard allows multiple companies to record tickets on the same card, but multiple competing cards exist in the country.

The standard allows to record card and cardholder information, some history of transit with a lot of possible details, and some history of subscriptions and bought tickets.

## Tisséo (Toulouse, France)

The Tisséo network operates in Toulouse, France using the Pastel card, an Intercode card. It is possible to correlate some information from the card with information in the Tisséo mobile application. Currently, we need to find the mapping for line numbers, station names (metro, tramway and cable car), as well as subscription/ticket IDs. The following was observed on multiple cards.

### Subscriptions / Tickets

 ID | Type
----|-----------------------------------------------------------------
300 | Carnet 10 tickets
307 | Tickets individuels
335 | Abonnement mensuel
336 | Abonnement mensuel
455 | abonnement annuel (mensualisé ?)
672 | abonnement annuel -26 ans de niveau 2
674 | abonnement mensuel -26 ans de niveau 2
676 | carnet 10 tickets -26 ans
950 | accès aux parkings à vélos

Some of them are unclear as they were observed without comparing with the Tisséo application.

### Line Numbers

  ID  | Transportation Mode & Number
------|-----------------------------
  0x5 | bus L5
  0x6 | bus L6
 0x22 | bus 34
 0x4a | bus 78
 0x4b | bus 79
 0x51 | bus 81
 0x6d | bus 109
 0x73 | bus 115
0x3E7 | bicycle parking
0x3E9 | metro A
0x3EA | metro B
0x3ED | tram 1
0x3EE | tram 2
0x3eF | cable car ("Téléo")

It seems that buses are simply numbered in hexadecimal, even special buses ("Linéo") that used to have a different number now use the same ID as their new commercial number. The 5 remaining lines could be found easily.

Bicycle parking entrance is recorded as an event on the card and appears in the app. The most significant 4 bytes are 0xf (transport mode) on a single sample.

### Station Names

"?" as ID means it was not yet observed on a card. Only metro lines and cable car line have fixed validation machines, so only them have a station number. Other transport modes record the vehicle number.

#### Métro A

 ID  | Station
-----|--------
0x17 | Arènes
0x1D | Capitole
0x1E | Esquirol
0x23 | Jolimont
0x25 | Basso Cambo

#### Métro B

From observations, it seems that Metro line IDs are ordered alphabetically for that line, not in the order of stations on the line. The same station can have multiple IDs, one for each entrance with turnstiles.

 ID  | Station
-----|--------
  ?  | Barrière de Paris
  ?  | Borderouge
  ?  | Canal du Midi
0x2F | Carmes
  ?  | Compans Caffarelli
  ?  | Empalot
  ?  | Faculté de Pharmacie
0x32 | François Verdier
0x35 | Jean Jaurès (transfer from line A to line B)
  ?  | Jean Jaurès
  ?  | Jeanne d'Arc
  ?  | La Vache
  ?  | Minimes Claude Nougaro
0x39 | Palais de Justice
0x3b | Ramonville (entrée nord)
0x3c | Ramonville (entrée sud)
  ?  | Rangueil
0x3e | Saint-Agne SNCF
  ?  | Saint-Michel Marcel Langer
  ?  | Saouzelong
  ?  | Trois Cocus
0x42 | Université Paul Sabatier

#### Téléo

 ID  | Station
-----|---------------------------------
  ?  | Oncopôle
0x56 | Hôpital Rangueil (vers Oncopôle)
0x52 | Hôpital Rangueil (vers UPS)
0x53 | Université Paul Sabatier
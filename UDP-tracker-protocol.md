## Introduction

The UDP tracker protocol is a high-performance low-overhead BitTorrent tracker protocol. URLs for this protocol look like udp://tracker:port.

[Azureus](http://azureus.sourceforge.net/), [XBT Client](client) and [XBT Tracker](tracker) support this protocol.

All values are send in network byte order (big endian). Do not expect packets to be exactly of a certain size. Future extensions could increase the size of packets.

Set n to 0.  
If no response is received after 60 * 2 ^ n seconds, resend the connect request and increase n.  
If a response is received, reset n to 0.  

* * *

## HTTP vs UDP

*   Ethernet: 14 bytes
*   IP: 20 bytes
*   TCP: 20 bytes
*   UDP: 8 bytes

<table>

<tbody>

<tr>

<th>Protocol</th>

<th>Packets</th>

<th>Non-user</th>

<th>User</th>

<th>Total</th>

</tr>

<tr>

<td>HTTP</td>

<td align="right">10</td>

<td align="right">540</td>

<td align="right">247 + 119 + 6 * N = 366 + 6 * N</td>

<td align="right">906 + 6 * N</td>

</tr>

<tr>

<td>UDP</td>

<td align="right">4</td>

<td align="right">168</td>

<td align="right">16 + 16 + 98 + 20 + 6 * N = 150 + 6 * N</td>

<td align="right">318 + 6 * N</td>

</tr>

<tr>

<td>HTTP - UDP</td>

<td align="right">6</td>

<td align="right">372</td>

<td align="right">216</td>

<td align="right">588</td>

</tr>

<tr>

<td>HTTP / UDP</td>

<td align="right">2.5</td>

<td align="right">3.2</td>

<td align="right">1.5</td>

<td align="right">2.0</td>

</tr>

</tbody>

</table>

The UDP tracker protocol uses (less than) 50% of the bandwidth the HTTP tracker protocol uses. And because UDP is stateless, limits to the number of (open) TCP connections a router or server can handle, do not apply.

* * *

## Structures

Before announcing or scraping, you have to obtain a connection ID.

1.  Choose a (random) transaction ID.
2.  Fill the connect input structure.
3.  Send the packet.

<table><caption>connect input</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

<th>Value</th>

</tr>

<tr>

<td align="right">0</td>

<td>64-bit integer</td>

<td>connection_id</td>

<td align="right">0x41727101980</td>

</tr>

<tr>

<td align="right">8</td>

<td>32-bit integer</td>

<td>action</td>

<td align="right">0</td>

</tr>

<tr>

<td align="right">12</td>

<td>32-bit integer</td>

<td>transaction_id</td>

</tr>

<tr>

<td align="right">16</td>

</tr>

</tbody>

</table>

1.  Receive the packet.
2.  Check whether the packet is at least 16 bytes.
3.  Check whether the transaction ID is equal to the one you chose.
4.  Check whether the action is connect.
5.  Store the connection ID for future use.

<table><caption>connect output</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

<th>Value</th>

</tr>

<tr>

<td align="right">0</td>

<td>32-bit integer</td>

<td>action</td>

<td align="right">0</td>

</tr>

<tr>

<td align="right">4</td>

<td>32-bit integer</td>

<td>transaction_id</td>

</tr>

<tr>

<td align="right">8</td>

<td>64-bit integer</td>

<td>connection_id</td>

</tr>

<tr>

<td align="right">16</td>

</tr>

</tbody>

</table>

1.  Choose a (random) transaction ID.
2.  Fill the announce input structure.
3.  Send the packet.

<table><caption>announce input</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

<th>Value</th>

</tr>

<tr>

<td align="right">0</td>

<td>64-bit integer</td>

<td>connection_id</td>

</tr>

<tr>

<td align="right">8</td>

<td>32-bit integer</td>

<td>action</td>

<td align="right">1</td>

</tr>

<tr>

<td align="right">12</td>

<td>32-bit integer</td>

<td>transaction_id</td>

</tr>

<tr>

<td align="right">16</td>

<td>20-byte string</td>

<td>info_hash</td>

</tr>

<tr>

<td align="right">36</td>

<td>20-byte string</td>

<td>peer_id</td>

</tr>

<tr>

<td align="right">56</td>

<td>64-bit integer</td>

<td>downloaded</td>

</tr>

<tr>

<td align="right">64</td>

<td>64-bit integer</td>

<td>left</td>

</tr>

<tr>

<td align="right">72</td>

<td>64-bit integer</td>

<td>uploaded</td>

</tr>

<tr>

<td align="right">80</td>

<td>32-bit integer</td>

<td>event</td>

</tr>

<tr>

<td align="right">84</td>

<td>32-bit integer</td>

<td>IP address</td>

<td align="right">0</td>

</tr>

<tr>

<td align="right">88</td>

<td>32-bit integer</td>

<td>key</td>

</tr>

<tr>

<td align="right">92</td>

<td>32-bit integer</td>

<td>num_want</td>

<td align="right">-1</td>

</tr>

<tr>

<td align="right">96</td>

<td>16-bit integer</td>

<td>port</td>

</tr>

<tr>

<td align="right">98</td>

</tr>

</tbody>

</table>

1.  Receive the packet.
2.  Check whether the packet is at least 20 bytes.
3.  Check whether the transaction ID is equal to the one you chose.
4.  Check whether the action is announce.
5.  Do not announce again until interval seconds have passed or an event has happened.

<table><caption>announce output</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

<th>Value</th>

</tr>

<tr>

<td align="right">0</td>

<td>32-bit integer</td>

<td>action</td>

<td align="right">1</td>

</tr>

<tr>

<td align="right">4</td>

<td>32-bit integer</td>

<td>transaction_id</td>

</tr>

<tr>

<td align="right">8</td>

<td>32-bit integer</td>

<td>interval</td>

</tr>

<tr>

<td align="right">12</td>

<td>32-bit integer</td>

<td>leechers</td>

</tr>

<tr>

<td align="right">16</td>

<td>32-bit integer</td>

<td>seeders</td>

</tr>

<tr>

<td align="right">20 + 6 * n</td>

<td>32-bit integer</td>

<td>IP address</td>

</tr>

<tr>

<td align="right">24 + 6 * n</td>

<td>16-bit integer</td>

<td>TCP port</td>

</tr>

<tr>

<td align="right">20 + 6 * N</td>

</tr>

</tbody>

</table>

Up to about 74 torrents can be scraped at once. A full scrape can't be done with this protocol.

1.  Choose a (random) transaction ID.
2.  Fill the scrape input structure.
3.  Send the packet.

<table><caption>scrape input</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

<th>Value</th>

</tr>

<tr>

<td align="right">0</td>

<td>64-bit integer</td>

<td>connection_id</td>

</tr>

<tr>

<td align="right">8</td>

<td>32-bit integer</td>

<td>action</td>

<td align="right">2</td>

</tr>

<tr>

<td align="right">12</td>

<td>32-bit integer</td>

<td>transaction_id</td>

</tr>

<tr>

<td align="right">16 + 20 * n</td>

<td>20-byte string</td>

<td>info_hash</td>

</tr>

<tr>

<td align="right">16 + 20 * N</td>

</tr>

</tbody>

</table>

1.  Receive the packet.
2.  Check whether the packet is at least 8 bytes.
3.  Check whether the transaction ID is equal to the one you chose.
4.  Check whether the action is scrape.

<table><caption>scrape output</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

<th>Value</th>

</tr>

<tr>

<td align="right">0</td>

<td>32-bit integer</td>

<td>action</td>

<td align="right">2</td>

</tr>

<tr>

<td align="right">4</td>

<td>32-bit integer</td>

<td>transaction_id</td>

</tr>

<tr>

<td align="right">8 + 12 * n</td>

<td>32-bit integer</td>

<td>seeders</td>

</tr>

<tr>

<td align="right">12 + 12 * n</td>

<td>32-bit integer</td>

<td>completed</td>

</tr>

<tr>

<td align="right">16 + 12 * n</td>

<td>32-bit integer</td>

<td>leechers</td>

</tr>

<tr>

<td align="right">8 + 12 * N</td>

</tr>

</tbody>

</table>

If the tracker encounters an error, it might send an error packet.

1.  Receive the packet.
2.  Check whether the packet is at least 8 bytes.
3.  Check whether the transaction ID is equal to the one you chose.

<table><caption>error output</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

<th>Value</th>

</tr>

<tr>

<td align="right">0</td>

<td>32-bit integer</td>

<td>action</td>

<td align="right">3</td>

</tr>

<tr>

<td align="right">4</td>

<td>32-bit integer</td>

<td>transaction_id</td>

</tr>

<tr>

<td align="right">8</td>

<td>string</td>

<td>message</td>

</tr>

</tbody>

</table>

If the tracker requires authentication, an authentication structure has to be appended to every packet you send to the tracker. The hash is the first 8 bytes of sha1(input + username + sha1(password)).

<table><caption>authenticate input</caption>

<tbody>

<tr>

<th>Offset</th>

<th>Size</th>

<th>Name</th>

</tr>

<tr>

<td align="right">0</td>

<td>8-byte zero-padded string</td>

<td>username</td>

</tr>

<tr>

<td align="right">8</td>

<td>8-byte string</td>

<td>hash</td>

</tr>

<tr>

<td align="right">16</td>

</tr>

</tbody>

</table>

* * *

## Actions

*   0: connect
*   1: announce
*   2: scrape
*   3: error

* * *

## Events

*   0: none
*   1: completed
*   2: started
*   3: stopped
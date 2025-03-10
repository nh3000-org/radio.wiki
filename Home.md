This software is used to run a broadcast radio station.  We have included hooks to play MP4's to see if it is a viable solution for you tube live streamers who are just playing archived content.  You Tube streaming is experimental now.

# Certificates

Regenerate the TLS certs and keys should be the first step in setting up.  TLS is used for the content store (NATS) and the data base (postgresql).  See [How To](https://github.com/nh3000-org/nh3000/wiki)  this base code was forked from this repository.

#  Software Requirements

* Postgresql [postgresql.org](https://www.postgresql.org/)
* NATS [nats.io](https://nats.io/)

Postgresql is used to manage system definitions ie: schedule, inventory etc...

NATS is used to store the mp3's or mp4's for playback. Here is a [How To](https://github.com/nh3000-org/nh3000/wiki/NATS-Server-Setup).

Video requirements may include ffmpv...(WIP)

# Hardware Requirements

* 32 Gb Memory
* 5 ssd's as 1 boot drive and 1 home drive and 1 ZFS Raid with 3 drives
* Modern Day Graphics Card
* 8 core CPU with 16 threads
* 1 Audio Sciences Audio Card for Balanced Output
* Cabinet and power supply to support above
* 2 network connection network card 1Gb
* Raspberry PI 5 for Postgresql and NATS replication

Hewlett Packard Enterprise ProLiant ML30 Gen11 with 5 samsung ssd 1tb drives looks like a good fit.
or 

[HPE ProLiant ML110 Gen11 5416S 2.0GHz 16-core 1P 32GB-R VROC 8SFF 800W RPS Server](https://www.newegg.com/hpe-proliant-ml110-gen11-tower/p/0XP-00VY-00AY3?Item=0XP-00VY-00AY3&SoldByNewegg=1)

[Dell PowerEdge T150](https://www.newegg.com/server-system-configurator/PowerEdge-T150-Server/59-155-957)



# Networking

* Business Router with 8 RJ45 Connections
* Business Router that Supports Tunneling VPN

This is a single computer offering a remote desktop and radio station control.  Individual assets or batch upload is supported (stub).  Automated and on-demand reports.  This computer plays the broadcast based on the configuration provided by the schedule.

VPN provider [Cloudflare](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/download-warp/)

# Schedule

The core of the player is the schedule which defines how the items are played.

# Billing

A third party billing system is required. Quick-books for example.  The system keeps track of traffic and provides an export that can be used to generate billing.  Each inventory in addition to schedule placement contains a start and stop date down to the minute.  This feature along with traffic provides everything necessary to manage add campaigns. 

Use the ALBUM portion of the Inventory to link adds to quick books.

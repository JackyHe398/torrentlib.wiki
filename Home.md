Welcome to the torrentlib wiki!

## torrentlib

Python helpers for BitTorrent tracker queries, peer communication, and metadata inspection.

`torrentlib` is not a full BitTorrent client. It can:

- load `.torrent` metadata
- announce to HTTP and UDP trackers
- collect IPv4 and IPv6 peer lists
- connect to peers and download metadata
- process peer exchange (`ut_pex`) messages
- edit and rebuild `.torrent` files
- parse magnet links, including tracker and peer hints

It does not manage piece downloads/uploads for complete content transfer.

## Library overview
<img src="https://github.com/user-attachments/assets/6b8ef0e1-6c1b-4fe0-b7b8-4e80b4f9d5eb" />

## Installation

```bash
pip install torrentlib
```

Python 3.10 through 3.14 are supported.

To begin using the library, start by [creating a `Torrent` object](https://github.com/JackyHe398/torrentlib/wiki/Working-With-%60Torrent%60-Object) from metainfo, an info hash, or a [magnet link](https://github.com/JackyHe398/torrentlib/wiki/Working-With-%60Torrent%60-Object#from-a-magnet-link), and then [querying trackers for peers](https://github.com/JackyHe398/torrentlib/wiki/Tracker-Queries). If you start without full metainfo, you will also need to [contact a peer](https://github.com/JackyHe398/torrentlib/wiki/Peer-Communication) to [download the metadata](https://github.com/JackyHe398/torrentlib/wiki/Metadata-Download).

Beyond the core torrent lifecycle, the library provides built-in interfaces to [check tracker health](https://github.com/JackyHe398/torrentlib/wiki/Tracker-Health-Checks) and to [modify, retrieve information from, or rebuild `.torrent` files](https://github.com/JackyHe398/torrentlib/wiki/Retrieve-information-from-%60.torrent%60-file). For implementation details and troubleshooting, you can explore the [error handling](https://github.com/JackyHe398/torrentlib/wiki/Error-Handling) guide and comprehensive [usage examples](https://github.com/JackyHe398/torrentlib/wiki/Usage-Examples).

## License
The project is distributed using MIT. See [LICENSE](https://github.com/JackyHe398/torrentlib/blob/main/LICENSE).

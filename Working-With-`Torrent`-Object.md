## Introduction to torrents

A torrent can be identified using a `.torrent` file, a magnet link, or an info hash. A `.torrent` file contains the metainfo needed to validate downloaded content, while an info hash identifies that metainfo. When starting with only an info hash, the client must retrieve the metainfo from a peer that supports `ut_metadata`.

## Creating a `Torrent` object

The library currently creates torrents from a `.torrent` file, a `TorrentMetaInfo` object, or an info hash. Direct magnet-link parsing is in progress. Until it is available, extract the info hash from the magnet link and use the info-hash form below.

### From a torrent file

```python
from torrentlib import Torrent

torrent = Torrent.from_file("example.torrent")
```

### From a `TorrentMetaInfo` object

```python
from torrentlib import Torrent, TorrentMetaInfo

metainfo = TorrentMetaInfo.from_file("example.torrent")
torrent = Torrent.from_metainfo(metainfo)
```

### From an info hash

Create a minimal `Torrent` when you only have an info hash. This is also the current route for magnet links after extracting their info hash:

```python
from torrentlib import Torrent

torrent = Torrent(
    info_hash="1234567890abcdef1234567890abcdef12345678"
)
```

### With explicit runtime state

```python
from torrentlib import Torrent, TorrentStatus

torrent = Torrent(
    info_hash="1234567890abcdef1234567890abcdef12345678",
    total_size=1145141919810,
    left=1145141919810,
    downloaded=0,
    uploaded=0,
    event=TorrentStatus.STOPPED,
    name="example_file.iso",
    piece_length=None,
    num_pieces=None,
)
```


## Retrieving information from a `Torrent` object

```python
print(torrent)
print(torrent.name)
print(torrent.info_hash)
print(torrent.total_size)
print(torrent.piece_length)
print(torrent.num_pieces)
print(torrent.has_metainfo)
print(torrent.metadata)  # Bencoded info dictionary, or None.

files = torrent.get_files_info()  # Returns None until metadata is available.
if files:
    for file_hash, file_info in files.items():
        print(file_hash, file_info["name"], file_info["length"])

        same_file = torrent.get_file_by_hash(file_hash)
        print(same_file)
```

## Updating runtime state

```python
from torrentlib import TorrentStatus

torrent.update_downloaded(1024)
torrent.update_uploaded(512)
torrent.set_event(TorrentStatus.COMPLETED)
```

## Notes

- `Torrent` owns runtime swarm state such as `downloaded`, `uploaded`, `left`, `event`, and peer caches.
- `TorrentStatus` provides `COMPLETED`, `STARTED`, and `STOPPED`.
- `Torrent.update_from_metadata()` verifies that received metadata matches the original info hash.

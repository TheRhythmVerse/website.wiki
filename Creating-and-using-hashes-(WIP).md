Hashes are a way to univocally identify content over the RhythmVerse. They are primarily used to pull data from the API. Their purpose is to identify content for gameplay purposes.

First of all, some terminology:
**Container**
It's the format in which the files used by the game are stored. It can be a file, like a .zip file, or a directory uncompressed
**Game files**
A generic description for what a game loads and let players play, the content of the container
**Song**
A recording the game file is based on
**Release**
A unique entity for a game file. Each game file has one release and can have multiple updates
**Version**
An update to a game file for a release
**Gameplay file**
This is the data file that contains information needed by the game for gameplay purposes: the notes the players must hit, the lyrics, etc.
**Configuration file**
This is the data file that contains information needed by the game to describe the content: song title, artist, creator, etc.
**Authoring**
The way a chart has been authored on all difficulties

# Challenges of creating a hash
Creating a unique hash for a file carries a set of challenges. 

## Container and mutability
The same release can have multiple game files scattered around multiple sources and on those sources the game files can have different containers. A creator could publish a release on two different Google Drives and use two different containers, for example a .zip file for one drive and the uncompressed folder for the other. Maybe the uncompressed folder has a checksum file added to it, the .zip file doesn't, etc. We might get different hashes for the exact same release and version.
## Availability of full content
RhythmVerse indexes a number of formats and sources and for some we might not have access to all files within the game file. For example, we might have acquired .mid file and .ini file for a commercially available game, which we use for indexing purposes, but not the encrypted audio file which we don't need. For that reason, the hash RhythmVerse produces would be different from the actual hash of the game files.
## Relevance of content to hash
Not all files within a container are game files and not all game files are relevant to a unique hash. For example, a container might contain, as noted previously, a checksum file that is irrelevant to the game. It might also contain game files that are cosmetic and irrelevant to the identification of the release (for example and updated album art)

# Hashes in the RhythmVerse
To address all the issues discussed, we decided to create a flexible sistem of hashes that only takes into account essential game files. Only the gameplay file and the configuration file are needed to univocally identifa a release, regardless of any minor update. Our API will return information about the creator, the artist, difficulty, etc. and all that information can be reliably served just by knowing which gameplay and configuration files make up that release.
We have 3 kinds of hashes and 2 methods of identification. We hash both the gameplay file and the configuration file separately, and then we hash them both together.
## Game files hash
This is the most reliable hash to use when accessing the Rhythmverse API. Always use this hash when you have control of both the gameplay file and the configuration file.
## Gameplay file hash
As a general rule, the gameplay file itself is a very good predictor of which song and authoring the game files are from, so when it comes to acquiring information from the RhythmVerse for scoring purposes, it can be reliable enough. 
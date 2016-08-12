# What?

We want to be able to publish a new version of a folder of lightly compressed files to a node or central resource and have all other instances of the folder on N nodes update to the newest version. Bandwidth should be maximised by p2p sharing. So far, that's mostly just bittorrent. We believe we can improve (reduce synchronisation time and bandwidth use) on a naive bittorrent implementation by taking advantage of similarities between versions of the folder and by performing more compression.

# Prior art

Other distributed file or folder synchronisation software

Block based synchronisation:

* Syncthing
* bittorrent
* IPFS

Not investigated (but probably block based):

* SymmetricDS
* Resilio Sync
* Librevault

# Todo

* Determine if target file types are amenable to diff/patch.
    * Get example fileset for three consequtive versions
    * https://community.bistudio.com/wiki/BankRev - PBOs can be diffed? Needs to be tested on linux. Some PBOs can be "rapified" (binarised?) and this may stop bankrev accessing them. mikero pbodll can rapify/derapify. Not sure it can diff. Linux build available. https://dev.withsix.com/projects/mikero-pbodll/wiki/DePbo_dll
* If compression/packing is getting in the way, how expensive to unpack? Can an identical repacking be achieved (is an identical signature required?)?
* Test if syncthing is doing anything cleverer than bittorrent for similar file updates.
    * If yes, find out what it is.
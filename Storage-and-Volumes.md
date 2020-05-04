**Overview**
* A Docker image is built up from a series of layers
* Storage Driver piece all these things together for you 
* There are multiple storage drivers available with different trade off
* There are various storage drivers available in Docker. Overlay2 is the default storage driver in current Docker build 
  * AUFS
  * Device Mapper
  * OvelayFS
  * ZFS
  * VFS
  * Brtfs

**Block and Object storage**
* Block Storage
  * In block storage, data is stored in terms of blocks
  * Data stored in blocks are normally read and written entirely a whole block at the same time
  * Most of the file systems are based on block storage
  * Every block has an address and application can call through SCSI call via it's address
  * There is no storage side metadata associated with the block except it's address
  * Thus block has no description, owner 
* Object Storage
  * Object storage is a data storage architecture that manages data as objects as opposed to blocks of storage 
  * An object is defined as a data (file) along with all it's metadata which is combined together as an object 
  * This object is given an ID which is calculated from the content of the object (from the data and metadata). Application then can call object with the unique object ID

**Change storage driver**
  * We can change storage driver of Docker
  * When storage driver is changed, the Docker containers running with previous storage driver and the folder used by previous storage driver will be inaccessible
  * Each storage driver store the data in a different directory and in different format
  * Device Mapper - It is going to be deprecated and should be avoided to use
    * The device mapper is a a framework provided by the Linux kernel for mapping physical block devices onto higher level virtual block devices
    * Device mapper creates logical devices on top of physical block devices and provides features like RAID, encryption, Cache and others
    * two mode of Device mapper storage driver 
      * loop-lvm mode - This use loopback mechanism which is generally slower and that is the reason it should be used only in the testing environment 
      * direct-lvm mode - This is much faster and should be used in the production

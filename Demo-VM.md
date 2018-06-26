# Demo VM

* Xubuntu 18.04
* User: tango
* Pwd: tango

### Interface

* Use interface `enp0s8` with IP `192.168.222.1`
* Setup via network-manager GUI (`/etc/network/interfaces` doesn't work in 18.04)

Packager pushes to OSM via 127.0.0.1 (`.bashrc`):

```
# environment to configure packager
export STORE_BACKEND=OsmNbiBackend
export CATALOGUE_URL=127.0.0.1

# environment to configure osmclient
export OSM_HOSTNAME=127.0.0.1
export OSM_SOL005=True
```
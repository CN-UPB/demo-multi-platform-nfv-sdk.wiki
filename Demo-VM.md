# Demo VM

* Xubuntu 18.04
* User: tango
* Pwd: tango
* Check details in this issue: https://github.com/CN-UPB/demo-multi-platform-nfv-sdk/issues/9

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

### Containernet setup

* Replace `iproute` with `iproute2` in `util/install.sh` on 18.04
* Install backports as package not via pip:
```
sudo pip uninstall backports.ssl-match-hostname
sudo apt-get install python-backports.ssl-match-hostname
```

### OSM installation

If OSM was previously already installed but isn't working properly anymore, remove it with 

```bash
wget https://osm-download.etsi.org/ftp/osm-4.0-four/install_osm.sh
chmod +x install_osm.sh
./install_osm.sh --uninstall
```

It might also be necessary to [prune previous Docker images and volumes](https://docs.docker.com/config/pruning/#prune-everything) (CAREFUL: this command deletes ALL Docker images, containers, and volumes on the machine!):

```bash
docker system prune -a --volumes
```

Install OSM as described on the [website](https://osm.etsi.org/wikipub/index.php/OSM_Release_FOUR#Default_installation_procedure):

```bash
wget https://osm-download.etsi.org/ftp/osm-4.0-four/install_osm.sh
chmod +x install_osm.sh
./install_osm.sh 2>&1 | tee osm_install_log.txt
```

Attach vim-emu as VIM to OSM, using static IP:
```
osm vim-create --user username --password password --auth_url http://192.168.222.1:6001/v2.0 --tenant tenantName --account_type openstack --name emu-vim1
```

Should be listed when calling `osm vim-list`

### Installation of demo VNFs

After checking out this demo repository:

```bash
cd vnfs
./build.sh
```

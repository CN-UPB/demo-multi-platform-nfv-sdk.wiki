This page describes how to set up `tng-sdk-package` for the demo.

## Installation

To upload packages we depend on `osmclient` which is by default installed together with OSM. However, we need it for Python 3, so we need to install it by hand.

### Ubuntu

```sh
# install missing packages
sudo apt install python3-dev
sudo pip uninstall backports.ssl-match-hostname
sudo apt-get install python-backports.ssl-match-hostname
sudo apt-get install libcurl4-openssl-dev
# (may be incomplete)
pip install git+https://osm.etsi.org/gerrit/osm/osmclient
```

### OS X
```sh
brew install libmagic
pip uninstall pycurl
export PYCURL_SSL_LIBRARY=openssl
export LDFLAGS=-L/usr/local/opt/openssl/lib;export CPPFLAGS=-I/usr/local/opt/openssl/include;pip install pycurl --compile --no-cache-dir

pip install git+https://osm.etsi.org/gerrit/osm/osmclient
```

## Configuration

```sh
# environment to configure packager
export STORE_BACKEND=OsmNbiBackend
export CATALOGUE_URL=fgcn-osm1.cs.upb.de

# environment to configure osmclient
export OSM_HOSTNAME=fgcn-osm1.cs.upb.de
export OSM_SOL005=True
```

## Start

```sh
# bare metal service
tng-pkg -s -v

# docker based service (use -e to pass ENV configs)
TODO
```

## Example
```sh
# create package
tng-pkg -p demo-service-cdn/

# push package to packager, which pushes its artifacts to OSM
curl -X POST -v -H "Content-Type: multipart/form-data" \
    -F package="@de.upb.generated-project.0.1.tgo" \
    http://127.0.0.1:5099/api/v1/packages
```

# Helper

## vim-emu bare metal execution and attachment
```sh
# start emulator
sudo python vim-emu/examples/osm_default_daemon_topology_2_pop.py

# attach emulator as vim
osm vim-create --user username --password password --auth_url http://fgcn-osm1.cs.upb.de:6001/v2.0 --tenant tenantName --account_type openstack --name emu-vim1
```

**ATTENTION: The VirtualBox VM will need an interface with static IP to do this.**

## accessing the service

```sh
# get proxy ip
docker inspect mn.dc1_demo8.default-vnf2.2.vdu01

# download video
curl -x http://172.17.0.4:3128 20.0.0.2:8899/bunny.mp4 > /dev/null
```

## Restart emulator container (not used)
```sh
# stop
docker stop vim-emu
# start
docker run --name vim-emu -t -d --rm --privileged --pid='host' --network=netOSM -v /var/run/docker.sock:/var/run/docker.sock vim-emu-img python examples/osm_default_daemon_topology_2_pop.py
```

## Emulator Dashboard

* http://fgcn-osm1.cs.upb.de:5001/dashboard/index_upb.html
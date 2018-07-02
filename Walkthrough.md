# Setup
Attach VIM to OSM, using static IP: 
```
osm vim-create --user username --password password --auth_url http://192.168.222.1:6001/v2.0 --tenant tenantName --account_type openstack --name emu-vim1
```

Start virtualenv: `source venv-tng-sdk/bin/activate`

# Walkthrough
## Descriptor generation
* Open descriptor generator Firefox bookmark
* Add VNFs: (**TODO: set as default for demo**)
  * proxy-squid-img
  * l4fw-socat-img
  * http-apache-img

## Project status
* `cd Downloads`
* `tng-prj -p descriptors --status`

## Packaging
* `cd Downloads`
* `tng-pkg -p descriptors`
* Start packager: `tng-pkg -s -v`

## Start emulator
* `sudo python vim-emu/examples/osm_default_daemon_topology_2_pop.py`

## OSM
* Open bookmarked OSM dashboard
* Log in using `admin` as user and password

## Package push
```
curl -X POST -v -H "Content-Type: multipart/form-data" \
    -F package="@eu.5gtango.generated-project.0.1.tgo" \
    http://127.0.0.1:5099/api/v1/packages
```
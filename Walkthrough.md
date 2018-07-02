# Setup
* Attach VIM to OSM: `osm vim-create --user username --password password --auth_url http://192.168.222.1:6001/v2.0 --tenant tenantName --account_type openstack --name emu-vim1`

# Walkthrough
## Generator

* Open generator open Firefox bookmark
* Add VNFs:
  * proxy-squid-img
  * l4fw-socat-img
  * http-apache-img

## Project
* cd Downloads
* `tng-prj -p descriptors --status`

## Packager
* `tng-pkg -p descriptors`
* Start packager: `tng-pkg -s -v`

## Start emulator
* `sudo python vim-emu/examples/osm_default_daemon_topology_2_pop.py`

## OSM
* Open bookmarked dashboard
* User: admin, Pwd: admin

## Package push
* curl -X POST -v -H "Content-Type: multipart/form-data" \
    -F package="@eu.5gtango.generated-project.0.1.tgo" \
    http://127.0.0.1:5099/api/v1/packages
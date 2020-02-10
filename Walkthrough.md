# Setup
Attach VIM to OSM, using static IP (only necessary once): 
```
osm vim-create --user username --password password --auth_url http://192.168.222.1:6001/v2.0 --tenant tenantName --account_type openstack --name emu-vim1
```

Start virtualenv: `source venv-tng-sdk/bin/activate`

# Walkthrough

* Start by having a look at the [demo slides](https://github.com/CN-UPB/demo-multi-platform-nfv-sdk/blob/master/slides/video-slides.pptx).

## Descriptor generation
* Open descriptor generator Firefox bookmark: https://sonata-nfv.github.io/tng-sdk-descriptorgen/
* Add VNFs:
  * proxy-squid-img
  * l4fw-socat-img
  * http-apache-img
* See the generated 5GTANGO _and_ OSM descriptors (incl. generated vLinks, VNF-FG, ...)
* Download and unzip

## Project status
* `cd Downloads`
* `tng-prj -p descriptors --status`

## Packaging
* `cd Downloads`
* `tng-pkg -p descriptors`
* Start packager: `tng-pkg -s -v`

## Start emulator
* `cd`
* `sudo python vim-emu/examples/osm_default_daemon_topology_2_pop.py`

## OSM
* Open bookmarked OSM dashboard
* Log in using `admin` as user and password

## Package push
`tng-push eu.5gtango.generated-project.0.1.tgo`

or

```
curl -X POST -v -H "Content-Type: multipart/form-data" \
    -F package="@eu.5gtango.generated-project.0.1.tgo" \
    http://127.0.0.1:5099/api/v1/packages
```

## OSM instantiation
* Open emulator dashboard: Should show 2 PoPs and no running containers
* Important: Instantiate as `demo1`
* Quickly switch to emulator dashboard (bookmarked)

## Start the service
* `./chrome_with_proxy.sh`

## Stop demo and clean up
* OSM dashboard: Stop NS instance (trash can)
  * Show vim-emu dashboard: Containers are being stopped
  * Video stream doesn't work anymore
* Stop vim-emu (Ctrl+C)
* Remove NSD and VNFD packages in OSM
* Remove downloaded descriptors
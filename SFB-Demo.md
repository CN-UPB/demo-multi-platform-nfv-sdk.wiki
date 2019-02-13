Assumption: OSMr5 installed without vim-emu. vim-emu repo and this repo cloned.

Related issue (debugging OSM descriptors): [here](https://github.com/sonata-nfv/son-emu/issues/297)

### Prepare
Attention: See in which folders each command needs to be executed!
#### Build VNF containers
```
~/demo-multi-platform-nfv-sdk/vnfs$ ./build.sh
```

#### Package VNFDs and NSDs for on-boarding
```
~/demo-multi-platform-nfv-sdk/osm-demo-service-cdn$ ./pack.sh
```

#### Build vim-emu container from latest code
```
~/vim-emu$ docker build -t vim-emu-img .
```
### Walkthrough

The following is executed in `~/demo-multi-platform-nfv-sdk/scripts/`

#### Start Emulator and add VIM
```
./sfb_start_emulator.sh
```
#### On-board service
```
./sfb_onboard.sh
```

#### Instantiate

**Attention:** Service instance name must be `service1 ` to not break the service access script to start the browser.

```
./sfb_instantiate.sh
```

#### Use the service
```
./chrome_with_proxy.py
```

#### Terminate
```
./sfb_terminate.sh
```

#### Delete service NSD, VNFDs etc.
```
./sfb_delete_artefacts.sh
```

#### Stop Emulator and remove VIM
```
./sfb_stop_emulator.sh
```
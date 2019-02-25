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

#### On-board service

The following is executed in `~/demo-multi-platform-nfv-sdk/scripts/`
If not done before.

```
./sfb_onboard.sh
```

#### Instantiate

**Attention:** Service instance name must be `service1 ` to not break the service access script to start the browser.



### Walkthrough

#### Start Emulator and add VIM

The following is executed in `~/demo-multi-platform-nfv-sdk/scripts/`

```
./sfb_start_emulator.sh
```

Show empty emulated network:

```bash
watch docker exec vim-emu vim-emu compute list
```

Optional: Show vim-emu logs as service is instantiated:

```bash
docker logs -f vim-emu
```

#### In OSM GUI

**Attention:** Service instance name must be `service1 ` to not break the service access script to start the browser.

1. Show VNF and NS structure
1. Instantiate NS
1. Access service: `./access_service.py` (in `demo-multi-platform-nfv-sdk/scripts`)
1. Terminate service

Alternatively, instantiation and termination via CLI:

```
./sfb_instantiate.sh
```

```
./sfb_terminate.sh
```

#### Stop Emulator and remove VIM
```
./sfb_stop_emulator.sh
```

### Final cleanup

Removing all artifacts requires new onboarding

```
./sfb_delete_artefacts.sh
```

Assumption: OSMr5 installed, vim-emu Docker container build with name `vim-emu-img`:

```
vim-emu$ docker build -t vim-emu-img .
```
## Walkthrough

The following is executed in `demo-multi-platform-nfv-sdk/scripts/`

### Start Emulator and add VIM
```
./sfb_start_emulator.sh
```
### On-board service
```
./sfb_onboard.sh
```

### Instantiate
```
./sfb_instantiate.sh
```

### Terminate
```
./sfb_terminate.sh
```

### Delete service NSD, VNFDs etc.
```
./sfb_delete_artefacts.sh
```

### Stop Emulator and remove VIM
```
./sfb_stop_emulator.sh
```
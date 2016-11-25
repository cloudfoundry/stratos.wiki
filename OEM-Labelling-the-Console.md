### Creating a Brand folder

TODO

### Creating a Console with OEM branding applied


1. 
```
docker run -ti --volume [PATH to brand folder]:/brand --volume [PATH to dist folder]:/dist stackato/hsc-console-oem-builder:latest -c stackato/hsc-console:oem -n stackatotest/hsc-console:suse

```



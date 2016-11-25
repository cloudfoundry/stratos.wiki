### Creating a Brand folder

TODO

### Creating a Console with OEM branding applied


1. 
```
docker run -ti \
--volume [path to brand folder]:/brand \
--volume [path to dist folder]:/dist \
stackato/hsc-console-oem-builder:[VERSION] \
-c stackato/hsc-console:[VERSION]

```



### Creating a Brand folder

TODO

### Creating a Console with OEM branding applied


1. 
```
docker run -ti \
--volume [path to brand folder]:/brand \
--volume [path to dist folder]:/dist \
stackato/hsc-console-oem-builder:[VERSION] \
-c myDockerOrg/hsc-console:[VERSION]

```

2. Dist folder will contain...
```
$ cd [path to dist folder]
$ docker build \
-f Dockerfile
-t myDockerOrg/hsc-console:mybranded_version \ 
.
```

3. Patch SDL

```
    {
      "name": "hsc-console",
      "version": "1.1.0-0-g4a7767e",
      "vendor": "HPE",
      "min_RAM_mb": 1024,
      "min_disk_gb": 1,
      "min_VCPU": 1,
      "platform": "linux-x86_64",
      "capabilities": [],
      "repository": "docker.io",
      "organization": "myDockerOrg",
      "image": "hsc-console",
      "tag": "mybranded_version",
      "workload_type": "container",
      "entrypoint": [],
      "parameters": [
```

Update the property `tag`.

4. Either upgrade version of delete instance and re-create console.



## Applying an OEM Brand to the Console

TODO 

## Creating a Brand folder

Create a folder, with the following structure:

1. `brand.scss`: This SASS stylesheet should contain all the overrides required for the brand styling

2. `favicon.ico`: The brands' favicon.

3. `images`: Any images that need to be replaced in the console.

4. `product_strings.json`: This JSON file will contain overrides for the product names.


See stratos-ui/oem/examples for samples.

## Creating a custom Console image with OEM branding applied

Creating a custom image involves the following two steps:

1. Running the hsc-console-oem-builder docker image which compiles all brand assets into a format they can be used to update the hsc-console image. This step will also produce a `Dockerfile` which will patch the hsc-console image
2. Building the updated hsc-console image using the generated Dockerfile.

###  
```
docker run -ti \
--volume [BRAND_FOLDER_PATH]:/brand \
--volume [DIST_FOLDER_PATH]:/dist \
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



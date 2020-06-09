This page aims to be a rough guide to creating your own repository like this one for porting BalenaOS to another set of hardware.

## Existing Balena board support repositories

Before creating a new repository for supporting your hardware, it is a good idea to check Balena's [list of officially and community-supported hardware targets](https://www.balena.io/docs/reference/hardware/devices/). If the device you intend to use is listed, it's probably a good idea to use the pre-existing repository. If not, some of the repositories for hardware most similar to yours could be useful to reference when creating your own.

## Recommended Reading

I highly recommend you read and follow the instructions [Balena's guide to porting BalenaOS](https://www.balena.io/os/docs/custom-build/) first, because it describes the specific files and directory layout needed to successfully build. This guide is meant mostly as a supplement for the existing guide.

## Barys

`BARYS`, or the Build A Resin Yocto Script, is a build script provided by Balena that can help automate BalenaOS builds for multiple hardware targets. It is essentially a thin wrapper over the `bitbake` commands which actually start the build process.

BARYS starts by processing the Coffeescript described in the Balena guide, which each represent Balena-specific configuration settings for each hardware target. Then it exports the settings passed into it to the Yocto environment, and it starts the Balena build.

BARYS can be instructed to build for a certain Yocto machie with

```
./balena-yocto-scripts/build/barys -m <machine-name>
```
but if the build environment is already set up, the build step can be run without reparsing all the Balena configuration files with
```
source layers/poky/oe-init-build-env
bitbake resin-image
```

## meta-balena-<board family>

This directory is a Yocto meta layer that provides Balena-specific configuration for the Yocto build.

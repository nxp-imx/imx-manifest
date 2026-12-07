i.MX Repo Manifest README
=========================

This repository is used to download manifests for i.MX BSP releases.

Specific instructions are provided in README files in each branch.

The branch name is based on the release type (Linux or Android) and the Yocto Project release name, with manifests in each branch tied to the base BSP release.

For example, for i.MX Linux BSP releases based on Yocto Project `Wrynose`, the branch is `imx-linux-wrynose`.

Install the `repo` utility
--------------------------

To use this manifest repository, the `repo` tool must be installed first.

```
$ mkdir ~/bin
$ curl https://commondatastorage.googleapis.com/git-repo-downloads/repo  > ~/bin/repo
$ chmod a+x ~/bin/repo
$ PATH=${PATH}:~/bin
```

Install essential host packages
--------------------------------
Your build host must install the required packages for the Yocto build.
Refer to the "Build Host Packages" section in the "Yocto Project Quick Build" document.
- https://docs.yoctoproject.org/6.0/brief-yoctoprojectqs/index.html#build-host-packages

Download the Yocto Project BSP
------------------------------

```
$ mkdir <release>
$ cd <release>
$ repo init -u https://github.com/nxp-imx/imx-manifest -b <branch name> [-m <release manifest>]
$ repo sync
```

Each branch has a detailed README describing exact syntax.

Examples
--------

To download the 6.18.54-2.2.0 release
```
$ repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-wrynose -m imx-6.18.54-2.2.0.xml
```

To download the 6.18.37-2.1.0 release
```
$ repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-wrynose -m imx-6.18.37-2.1.0.xml
```

To download the 6.18.20-2.0.0 release
```
$ repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-wrynose -m imx-6.18.20-2.0.0.xml
```

Set up the build folder for a BSP release
-----------------------------------------

Note: The remaining instructions are for setting up a BSP release only. For setting up a demo, see `imx-manifest/README-<demo>` for further instructions.

```
$ [MACHINE=<machine>] [DISTRO=fsl-imx-<backend>] source ./imx-setup-release.sh -b bld-<backend>
```
where
- `<machine>` -- Machine configuration file (default: `imx6qsabresd`)
- `<backend>` -- Graphics backend type
    - `xwayland`  Wayland with X11 support (default distro)
    - `wayland`   Wayland
    - `fb`        Framebuffer (not supported for i.MX 8 and 9)

Note: If the Poky community distro is used, build breaks can occur with some components in the `meta-imx` layer.

Examples:
- Setup for XWayland.
```
$ MACHINE=imx95evk DISTRO=fsl-imx-xwayland source ./imx-setup-release.sh -b bld-xwayland
```

Build an image
--------------

```
$ bitbake <image recipe>
```

Some image recipes:

| Image Name           | Description                                       |
| ---------------------|---------------------------------------------------|
| imx-image-core       | base image with Weston desktop                    |
| imx-image-multimedia | image with multimedia and graphics                |
| imx-image-full       | image with multimedia, machine learning, and Qt   |

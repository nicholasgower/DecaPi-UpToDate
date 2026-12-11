# 🤖 DecaPi-UpToDate

*The latest OctoPi release with the latest DecaPrint nightly already included*

A fork of [OctoPi-UpToDate](https://github.com/OctoPrint/OctoPi-UpToDate) that replaces OctoPrint with
[DecaPrint](https://github.com/nicholasgower/DecaPrint).

This repository automatically updates the DecaPrint installation, kernel and bootloader on the latest OctoPi image
and provides the resulting image ready to flash. Checkout the [releases](https://github.com/nicholasgower/DecaPi-UpToDate/releases).

The reference DecaPrint release is the rolling nightly prerelease (`nightly` tag) of
[nicholasgower/DecaPrint](https://github.com/nicholasgower/DecaPrint/releases/tag/nightly), rebuilt daily from its
`dev` branch. Nightly builds are pre-releases and can be broken; DecaPi-UpToDate releases built from them are
likewise published as pre-releases.

## How does this work?

A bunch of simple update scripts are run via [CustoPiZer](https://github.com/OctoPrint/CustoPiZer):

  * `00-enforce-32bit-kernel`: Ensures only 32bit kernels are installed (since RPi kernel 6.1 64bit will be installed even on 32bit)
  * `01-add-yq`: Installs `yq` if it isn't already present
  * `02-update-decaprint`: Updates DecaPrint to the latest nightly build
  * `03-update-boot`: Updates bootloader and kernel to the latest version
  * `04-update-libcamera-apps`: Updates the the libcamera apps to the latest version
  * `80-install-user-fix`: Installs a compatibility layer to support renaming the `pi` user, if needed.
  * `81-fix-octopi-txt`: Replaces `/boot/octopi.txt` with one with updated documentation regarding camera options.
  * `82-fix-welcome-banner`: Fixes the welcome banner's OctoPrint version lookup
  * `83-fix-service-dependencies`: Fixes the OctoPrint service's `network-online.target` dependency
  * `99-write-build`: Writes the build tag to `/etc/decapiuptodate_build`

## How do I run this?

There's a [Taskfile](https://taskfile.dev) in this repository that you can use to run the update scripts locally.

  - Install [Taskfile](https://taskfile.dev/installation/)
  - Install [Docker](https://www.docker.com/)
  - Create a `workspace` directory and place your `input.img` in that
  - Run `task build`

When run via GitHub Actions, the build resolves the latest DecaPrint nightly once and installs that exact wheel into
the image. When run locally, `02-update-decaprint` resolves the latest nightly itself for the image's architecture
(set `DECAPRINT_VERSION` to pin a specific nightly version instead, or `DECAPRINT_WHEEL_URL` to pin a wheel directly).

Alternatively, you can also manually run `docker`:

```
docker run --rm --privileged -v $(pwd)/workspace:/CustoPiZer/workspace -v $(pwd)/scripts:/CustoPiZer/workspace/scripts ghcr.io/octoprint/custopizer:latest
```

## Can I do something like this as well?

Sure, check out [CustoPiZer's README](https://github.com/OctoPrint/CustoPiZer) for 
instructions on how to set up your own image build for modified but clean OctoPi images!

## Are these images available on the download page and in the Raspberry Pi Imager?

No, DecaPi-UpToDate images are only available from this repository's [releases](https://github.com/nicholasgower/DecaPi-UpToDate/releases).

## I have a problem, where's the issue tracker for this project?

If you need support with DecaPrint, please [open an issue on the DecaPrint issue tracker](https://github.com/nicholasgower/DecaPrint/issues).
If you need support with OctoPi, [please get in touch on the OctoPrint Community Forums](https://community.octoprint.org).

For issues *specific to this project*, please [open an issue here](https://github.com/nicholasgower/DecaPi-UpToDate/issues/new?template=bug_report.yml). Please note that the only issues accepted here are those related to *modifications* done by this build process, as described above.

Anything not touched by the modification scripts should *not* be reported here, but rather on the [DecaPrint issue tracker](https://github.com/nicholasgower/DecaPrint/issues) or the [OctoPi issue tracker](https://github.com/guysoft/OctoPi/issues).

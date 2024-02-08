# How to install snap software without snap.

## Background

Increasingly, CAEN insists on packaging its software as snaps.  This is
annnoying to us because there are several reasons we don't really want to run
snap servers on our DAQ systems.  I'm not going into the reasons for those here but
one thing to consider is that snap server can updae snaps whenever it feels like it
and that could have impacts on running experiments that we cannot foresee.


## What are snaps

See http://https://snapcraft.io/ for more information about snaps.  For our
purposes, snaps can be thought of as a light-weight container.  A snap contains
software and all of its dependencies in a single package, a file with the
file type ```.snap```


A .snap file is a squashfs disk image.  The disk image looks like a subset of a
root directory tree.  It normally has at least ```bin``` and ```lib``` directory
trees containing the software and the libraries it depends on.  The ```lib``` directory
tree contains _all_ of the dependencies for the programs in the ```bin``` directory.

The top level of the directory tree may contain ```.wrapper``` files which setup
the environment variables needed to run the program.  These usually define
```LD_LIBRARY_PATH``` so that the snap software, when run, will load its dependency
libraries from the snap directory tree.

One can therefore imagine that when running a snap, the snap run-time would invoke
the wrapper scripts, passing in information about where the filesystem of the snap
was mounted in the host filesystem and then run the software.


## How to install software distributed as a .snap at the FRIB

CAEN, at least distributes software as compressed tarballs (```.tgz`` files).  When 
those tarballs are unwrapped, you will get an installer script  and the snap file
allong with licenses and other stuff.

For example, the CAEN Spectrocsopy Amp control software unpacks into:

*    SpectroscopyAmplifierControlSw_License_Agreement.txt - Software license
*    SpectroscopyAmplifierControlSw_Readme.txt  - relatively useless Readme.
*    SpectroscopyAmplifierControlSw_ReleaseNotes.txt - release notes that may be useful.
*    caenspettriscopyamplifiersw_1.3.0_amd64.snap - the squahsfs containing the software
*    install.sh  - Their installer script - which is useless to us as it uses snap
to install the software and we don't want that.

First step is to unwrap the squashfs file into a directory tree.  To do that
we need a container or a system with squashfs-tools installed.  I built one
at https://hub.docker.com/repository/docker/rfoxnscl/unsquash/general

The singularity image is installed on our dev system; genesis at /scratch/unsquash.img

Start that image with the bindings you need to see the unwrapped tarball.  Use
unsquashfs to unwrap the .snap for example

```
unsquashfs -d caenspec caenspettriscopyamplifiersw_1.3.0_amd64.snap
```

This creates a directory named ```caenspec``` containing the unwrapped
squashfs .snap file.

In the case of the Spectroscopy amp software there are, for reasons I don't understand,
several .wrapper scripts.  I chose one and copied it to ```snap-setup.wrapper```
since there was no way I'd be able to type any of the variously mis-spelled wrapper
scripts in the original snap.

Examining the wrapper script shows that it looks like:

```
#!/bin/sh
export PATH="$SNAP/usr/sbin:$SNAP/usr/bin:$SNAP/sbin:$SNAP/bin${PATH:+:$PATH}"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$SNAP/lib:$SNAP/usr/lib:$SNAP/lib/x86_64-linux-gnu:$SNAP/usr/lib/x86_64-linux-gnu"
export LD_LIBRARY_PATH="$SNAP_LIBRARY_PATH${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
echo $LD_LIBRARY_PATH | grep -qE "::|^:|:$" && echo "WARNING: an empty LD_LIBRARY_PATH has been set. CWD will be added to the library path. This can cause the incorrect library to be loaded."
exec "$SNAP/bin/CAENSpectroscopyAmplifierControlSw" "$@"

```

Where that echo is a really stupid way to try to do the same thing as:

```
if test  "$LD_LIBRARY_PATH" = ""
then
    echo "WARNING: an empty LD_LIBRARY_PATH has been set. CWD will be added to the library path. This can cause the incorrect library to be loaded."
fi
```
that actually does not work.

Examining this script it's clear that we need to have the following defined:

*   SNAP - top level installation directory.
*   SNAP_LIBRARY_PATH - where any additional libraries needed by the snap might
live (there are none for this .snap).


So after editing ```snap-setup.wrapper``` to be correct and clear:

```
#!/bin/sh
export PATH="$SNAP/usr/sbin:$SNAP/usr/bin:$SNAP/sbin:$SNAP/bin${PATH:+:$PATH}"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$SNAP/lib:$SNAP/usr/lib:$SNAP/lib/x86_64-linux-gnu:$SNAP/usr/lib/x86_64-linux-gnu"
export LD_LIBRARY_PATH="$SNAP_LIBRARY_PATH${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
if test  "$LD_LIBRARY_PATH" = ""
then
    echo "WARNING: an empty LD_LIBRARY_PATH has been set. CWD will be added to the library path. This can cause the incorrect library to be loaded."
fi
```

We just need a script the user can run to execute the snap.  In my case I called it
CAENSpectrocsopyAmplifierControlSw and installed it in the top level directory
of the unwrapped snap:

```
#!/bin/bash

instdir=$( cd -- "$( dirname -- "${BASH_SOURCE[0]}" )" &> /dev/null && pwd)

bindir=$instdir/bin
libdir=$instdir/lib

SNAP=$instdir
SNAP_LIBRARY_PATH=$libdir
. $instdir/snap-setup.wrapper

```

Where that instdir line gets the absolute path of the directory tree.

Once this is done you can test the whole thing and, when it works put the
directory tree in the appropriate /usr/opt tree.





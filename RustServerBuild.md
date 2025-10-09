# Motivation
  

While, starting with NSCLDAQ 12.2, the RUST components (portmanager, ringmaster and ring2stdout) are built by the system build, the resulting executables are not necessarily runnable out side of a container, which was one of the points after all.   This is because the C run time library and the linux loader it depends on are linked as shared images.  The C run time library is backwards compatible with older releases (standard adherence and all that).

This article describes what you need to do to build
the servers so that they can be run external to any container.

## Procedure

It is necessary to do this in the container or native environment that matches the oldest (or older) host system Linux version.  I prefer building in a containerized environment as Rust tools are installed in that environment.  The last built was  done in the buster container.
Steps:
*  Add the path to rust tools to the PATH variable: ```export PATH=$PATH:/usr/cargo/bin```
*  Build the port manager:
```
git clone https://github.com/FRIBDAQ/rust-portman.git
cd rust-portman
cargo build --release # creates target/release/portman
```
* Build the ringmaster:
```
git clone https://github.com/FRIBDAQ/rust-ringmaster.git
cd rust-ringmaster
cargo build --release # Creates target/release/nscldaq_ringmaster
```
* build the ring2stdout tool the ring master needs to hoist to remote systems.
```
git clone https://github.com/FRIBDAQ/rust-ringtostdout.git
cd rust-ringtostdout
cargo buid --release # creates target/release/ring2stdout
```

A last note.  When the nscldaq_ringmaster is run, it must have ring2stdout in its PATH.

To record at each run the information related to currents, magnets for ARIS and the transfer all copy the following procedures

```tcl
# Copy the newest timestamped file(s) to dstDir, prefixing the name with the mode.
# Mode "ARIS"          -> latest file from FTC_ARIS only
# Mode "ARIS+Transfer" -> latest file from FTC_ARIS and latest from hlc_th_exp
# Expects names like 2026_10_27_08h56m58.txt in both directories.

set ::ftcSrcDir "/departments/ARIS/info/FTC_ARIS"
set ::expSrcDir "/departments/ARIS/info/EXP_ARIS/hlc_th_exp"

# Find the file with the newest timestamp in its name in srcDir and copy it
# to dstDir as <prefix><original name>. Returns the destination path.
proc copyLatestByName {dstDir {pattern *.txt} {srcDir ""} {prefix ""}} {
    if {$srcDir eq ""} { set srcDir $::ftcSrcDir }
    if {![file isdirectory $srcDir]} {
        error "source directory not found or not reachable: $srcDir"
    }

    set latestFile ""
    set latestTime -1

    foreach f [glob -nocomplain -directory $srcDir -type f $pattern] {
        set name [file tail $f]
        # match YYYY_MM_DD_HHhMMmSS.txt and capture the whole timestamp
        if {![regexp {^(\d{4}_\d{2}_\d{2}_\d{2}h\d{2}m\d{2})\.txt$} $name -> stamp]} {
            continue
        }
        set ts [clock scan $stamp -format "%Y_%m_%d_%Hh%Mm%S"]
        if {$ts > $latestTime} {
            set latestTime $ts
            set latestFile $f
        }
    }


    if {$latestFile eq ""} {
        error "no file with a timestamp found in $srcDir"
    }

    file mkdir $dstDir
    set dstFile [file join $dstDir "${prefix}[file tail $latestFile]"]
    file copy -force $latestFile $dstFile
    return $dstFile
}

# Copy according to mode ("ARIS" or "ARIS+Transfer").
# Returns the list of copied destination paths.
proc copyLatest {mode dstDir} {
    switch -exact -- $mode {
        "ARIS" {
            set dirs [list $::ftcSrcDir]
        }
        "ARIS+Transfer" {
            set dirs [list $::ftcSrcDir $::expSrcDir]
        }
        default {
            error "unknown mode \"$mode\": expected \"ARIS\" or \"ARIS+Transfer\""
        }
    }

    set copied {}
    foreach d $dirs {
        lappend copied [copyLatestByName $dstDir *.txt $d "${mode}_"]
    }
    return $copied
}
```

Inside ReadoutCallouts::OnBegin{} add

```tcl
foreach f [copyLatest "ARIS+Transfer" "/path/to/destination"] {
    puts "Copied: $f"
}
```

so the latest files are automatically copied to a destination of choice.
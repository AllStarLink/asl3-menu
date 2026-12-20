% asl-show-version(1) asl3-menu
% AllStarLink
% December 2026

# NAME
asl-show-version - Report the versions of AllStarLink software

# SYNOPSIS
**/usr/bin/asl-show-version** [ **\-\-asl** | **\-\-whiptail** ]

Optional arguments :

**\-\-asl**
: print only the AllStarLink (app\_rpt) version, with no newline

**\-\-whiptail**
: show the full report in a whiptail message box

# DESCRIPTION
asl-show-version reports the version of the operating system, kernel,
Asterisk and AllStarLink (app\_rpt), and the installed AllStarLink
Debian packages and their versions. Include its output in bug reports
and support requests.

It must be run as root, or as a user that can write to Asterisk's
control socket (/var/run/asterisk/asterisk.ctl), because it asks the
running Asterisk for the app\_rpt version.

# EXAMPLE
```
sudo asl-show-version
```

# SEE ALSO
**asl-menu**(1)

# BUGS
Report bugs to https://github.com/AllStarLink/asl3-menu/issues

# COPYRIGHT
Copyright (C) 2024 AllStarLink Inc. under the terms of the GPL v3.

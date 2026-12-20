% asl-menu(1) asl3-menu
% AllStarLink
% December 2026

# NAME
asl-menu - Text-based menu for configuring an AllStarLink node

# SYNOPSIS
**/usr/bin/asl-menu** [ **\-\-debug** ]

Optional arguments :

**\-\-debug**
: log actions to /tmp/asl-menu.log, and pass **\-\-debug** on to
  **node-setup** and **asl-backup-menu**

# DESCRIPTION
asl-menu is the main text-based (whiptail) menu for configuring an
AllStarLink node. It must be run as root:

```
sudo asl-menu
```

The main menu offers:

**Node Settings**
: Set up nodes with **node-setup**(1)

**Enter a bash shell as root**
: Start a root shell; type "exit" to return to the menu

**Enter the Asterisk CLI**
: Start "asterisk -r"; type "exit" to return to the menu

**Show System Version Numbers**
: The output of **asl-show-version**(1)

**Diagnostics Menu**
: Ping a public DNS server, check the registration server, show the
  Asterisk version and AllStar registrations, start, stop or restart
  Asterisk, and check or restart the asl3-update-nodelist service

**Expert Configuration Menu**
: Edit rpt.conf, rpt\_http\_registrations.conf, iax.conf,
  extensions.conf, modules.conf, manager.conf, echolink.conf,
  usbradio.conf, simpleusb.conf, voter.conf or savenode.conf, and
  restart Asterisk. The editor is **sensible-editor**, or $EDITOR, or
  nano. Asterisk is marked as needing a restart after an Asterisk
  configuration file is changed

**Logout/Reboot/Shutdown**
: Shut down or reboot the server, restart Asterisk, or log out

**Enable/disable ASL Menu at login**
: Add "sudo /usr/bin/asl-menu" to, or remove it from, the
  ~/.bashrc of the user who ran sudo, so the menu starts at login

**Backup and Restore Menu**
: Run **asl-backup-menu**(1)

**Information and help text**
: Information about the menu

# FILES
/etc/asterisk/
: The configuration files that are set up and edited

/tmp/asl-menu.log
: Log written with **\-\-debug**

# SEE ALSO
**node-setup**(1), **asl-backup-menu**(1), **asl-show-version**(1)

# BUGS
Report bugs to https://github.com/AllStarLink/asl3-menu/issues

# COPYRIGHT
Copyright (C) AllStarLink and contributors under the terms of the AGPL v3.

% node-setup(1) asl3-menu
% AllStarLink
% December 2026

# NAME
node-setup - Text-based menu for setting up AllStarLink nodes

# SYNOPSIS
**/usr/bin/node-setup** [ **\-\-debug** ] [ **\-\-sub-menu** ]

Optional arguments :

**\-\-debug**
: log actions to /tmp/node-setup.log

**\-\-sub-menu**
: run as a "sub menu", normally invoked by **asl-menu**

# DESCRIPTION
node-setup is the text-based (whiptail) menu for setting up the
AllStarLink nodes on a server. It is normally run from the "Node
Settings" item of **asl-menu**(1), but can be run on its own as root:

```
sudo node-setup
```

The Node Setup Main Menu offers:

**AllStar Node Setup Menu**
: Select a node, or add or remove one, and set it up

**Restart Asterisk**
: Restart Asterisk so that changes take effect; marked "Needed" after
  a change

**Update Asterisk AMI password**
: Change the secret in manager.conf

**Update Asterisk IAX port**
: Change the IAX2 port in iax.conf

**Backup and Restore Menu**
: Run **asl-backup-menu**(1)

**Main Menu Instructions**
: Information about the menu

The AllStar Node Setup Menu for a node sets:

* the node number, node password and callsign
* the radio interface (for example SimpleUSB or USBRadio) and duplex type
* whether node status is posted to stats.allstarlink.org
* the node access list: limit connections to specific nodes (or calls),
  or block connections from them
* the interface tuning CLI (**simpleusb-tune-menu** or **radio-tune-menu**)
* customizations: optional settings from /etc/asterisk/custom, such as
  settings for a particular interface (for example SHARI or AIOC), a
  GPIO pin asserted when keyed, hotspot wait times or audio archiving.
  Customizations are available for nodes set up from the menu's
  templates

# FILES
/etc/asterisk/custom/
: Available customizations

/etc/asterisk/
: The configuration files that are changed, mainly rpt.conf,
  rpt\_http\_registrations.conf, iax.conf, manager.conf and the radio
  interface's .conf file

/tmp/node-setup.log
: Log written with **\-\-debug**

# SEE ALSO
**asl-menu**(1), **asl-backup-menu**(1)

# BUGS
Report bugs to https://github.com/AllStarLink/asl3-menu/issues

# COPYRIGHT
Copyright (C) AllStarLink and contributors under the terms of the AGPL v3.

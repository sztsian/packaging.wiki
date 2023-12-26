Packages in the same chapter can be built in parallel.
# Bootstrap
1. libfm-extra
1. menu-cache
1. Then build the full libfm
# 0
* lxqt-build-tools
# I
* libqtxdg
* menu-cache (only if you are bootstraping. It depends on libfm-extra)
* qps (not in Fedora)
* screengrab (not for Fedora)
* sddm-config-editor 	(not for Fedora)
* lxqt-wm-integration 	(not for Fedora)
# II
* libfm (full version, and possible rebuild menu-cache against the full libfm)
* liblxqt
* libsysstat
* lxqt-menu-data (since 1.4.0)
# III
* compton-conf  (not for Fedora)
* qtxdg-tools
* libfm-qt
* lxqt-themes
* obconf-qt
* pavucontrol-qt
* qtermwidget
# IV
* xdg-desktop-portal-lxqt
* lximage-qt
* lxqt-about
* lxqt-admin
* lxqt-archiver
* lxqt-config
* lxqt-connman-applet 	not release-ready
* lxqt-globalkeys
* lxqt-notificationd
* lxqt-openssh-askpass
* lxqt-policykit
* lxqt-qtplugin
* lxqt-session
* lxqt-sudo
* pcmanfm-qt
* qterminal
# V
* lxqt-powermanagement
* lxqt-panel
* lxqt-runner
# THIRD PARTY
* FeatherPad
* FeatherNotes
* qlipper
This page details common development errors when running particular scripts, and what can be done to resolve them.

## Host Launch
Issues that have occurred when running the host launch script.

**Error:**
```
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in ...
```
**Resolution:**
```bash
sudo apt-get install libxcb-xinerama0
```
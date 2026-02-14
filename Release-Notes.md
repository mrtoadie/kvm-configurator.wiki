### Version 1.0.9 - 1.0.9.5 Latest
#### What's new?
- add support for install via Arch User Repository [AUR](https://aur.archlinux.org/packages/kvm-configurator)
- moved configuration file to ~/.config/kvm-configurator
#### What's Changed
- fixed box width and long iso name word warp
### Version 1.0.8
#### What's Changed
- fixed bus type: removed ide & add sata and usb
- kvm-tools: undefine support / enhancement
### Version 1.0.7
#### What's Changed
- review feature env-expansion
- Add env‑variable expansion for all config structs
- add multi disk support
### Version 1.0.6 codename: kvm-tools
#### What's new?
**KVM-TOOLS**
- Lists available VMs
- start / restart / shutdown or force-shutdown VMs
#### What's Changed
- xml is now saved correctly in the selected path
- small check to see if the config yaml is available
- code optimizations
- add support vor graphic & sound
### Version 1.0.1
- ProgressSpinner extract to modul
### Version 1.0
- new select ISO menu
- Project divided into individual modules
- Some code documented
### Version 0.9.3
- Minor improvements
- Check whether `virt-install` is available / installed
### Version 0.9.2
[Changelog / Release notes](https://github.com/mrtoadie/kvm-configurator/releases/tag/v0.9.2)
### Version 0.9.1 - Service release
Some screen outputs are now color-coded.
### Version 0.9
Bug fixes related to the storage location for hard disk images
### Version 0.8.5 - Support for YAML
Operating systems are now read from a YAML file.
The YAML can be easily customized by anyone according to their personal preferences.
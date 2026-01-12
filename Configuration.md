# Overview
## YAML
### Default Values
You can define default values for some parameters in `oslist.yaml`.
#### Disk path & Disk size
| Value | Description |
| --- | --- |
| disk_path | default storage location for disk images (.qcow2) |
| disksize | default disk size |
```yaml
defaults: &default_vals               
  disk_path: "/srv/vm-images"
  disksize: 20
```
You also can define your default .iso location
```yaml
filepaths:
  input_dir: "/run/media/toadie/data/ISOs"
```
### Distro defaults
Using default values looks like this:
```yaml
- name: Arch Linux
    id: archlinux
    cpu: 2
    ram: 2048
    <<: *default_vals
```
You can overwrite the default values for your needs like this:
```yaml
- name: Debian 13
    id: debian13
    cpu: 2
    ram: 3072
    disksize: 20
    disk_path: "/home/<username>/Downloads"
```

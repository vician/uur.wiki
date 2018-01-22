

## General variables

- `type` - what type the installation is, see [Types](#types)
- `url` - url for downloading or clonning git repository
- `depends_apt` - this packages will be installed first via `apt`
- `depends_uur` - this uur packages will be installed first
- `insidedir` -  dir inside downloaded an unarchived files, default is '.'

## General functions

### do_build()

### do_install()

### do_uninstall()

## Types

- [git](./git)
- [zip](./zip)
- [tar](./tar)
- [bin](./bin)
- [appimage](/appimage)

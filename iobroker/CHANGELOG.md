## 0.3.0

- Based on new image version hassio-addons/debian-base:9.6.0 (Debian 13.8)
- Fix: reinstall iob wrapper when exec bit is missing

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.2.0...v0.3.0

## 0.2.0

- add option to keep nodejs update up to date within major version via apt

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.1.1...v0.2.0

## 0.1.1

- Based on new image version hassio-addons/debian-base:9.5.1 (Debian 13.7)

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.1.0...v0.1.1

## 0.1.0

- Node 24.x is now default
- Based on new image version hassio-addons/debian-base:9.5.0 (Debian 13.7)

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.33...v0.1.0

## 0.0.33

- Updated reverse proxy configuration
- Tested tab in sidebar with admin 8.0.11 (beta)

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.32...v0.0.33

## 0.0.32

- Fixed the WebSocket connection of ioBroker.admin 8.0.7+ behind the Home Assistant ingress (`window.socketPath` is now filled from `X-Ingress-Path`).
- Fixed deprecated bashio fields

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.31...v0.0.32

## 0.0.31

- Grant the iobroker user access to mapped serial devices.
- Based on new image version hassio-addons/debian-base:9.4.0

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.30...v0.0.31

## 0.0.30

- Another backup restore fix (hopefully)

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.29...v0.0.30

## 0.0.29

- Added debug message on startup

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.28...v0.0.29

## 0.0.28

- Always replace symlinks in /usr/bin/

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.27...v0.0.28

## 0.0.27

- Avoid npm scripts (e.g. `install`) after backup restore

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.26...v0.0.27

## 0.0.26

- Fixed backup restore issues

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.25...v0.0.26

## 0.0.25

- Use `npm ci` to recreate `node_modules` after backup restore

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.24...v0.0.25

## 0.0.24

- Don't backup node_modules dir
- Always apply default settings to new installation

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.23...v0.0.24

## 0.0.23

- Map Home Assistant language to ioBroker config

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.22...v0.0.23

## 0.0.22

- Fixed maintenance mode for backup creation and js-controller upgrade

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.21...v0.0.22

## 0.0.21

- Log free ressources on init
- Added option for admin port to avoid port conflicts (default 8081)

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.20...v0.0.21

## 0.0.20

- Added option to copy ha settings on every start
- Wait for js-controller stop in backup_pre

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.19...v0.0.20

## 0.0.19

- Added option to autoconfigure mqtt adapter
- Enable maintenance mode before backups / disable after backups (to allow hot backups)
- Map share, ssl and add_config folders to container

**Full Changelog**: https://github.com/klein0r/ha-app-iobroker/compare/v0.0.18...v0.0.19

## 0.0.18

- Avoid installation of backitup in fresh installations

## 0.0.17

- Remove backitup instance in fresh_install

## 0.0.16

- Upgrade all adapters on fresh install
- Improved error handling

## 0.0.15

- Setting hostname to "this" on every start

## 0.0.14

- Added missing translations
- Fixed startup error in mqtt-client setup

## 0.0.13

- Added option to install and configure mqtt-client instance
- Map country codes correctly

## 0.0.12

- Fix: Allow iobroker user to use s6 commands (for upgrade)
- Updated maintenance script

## 0.0.11

- Implemented docker healthcheck
- Fixed: Fake official docker image version (> 8.1.0) to support ui upgrades via maintenance.sh

## 0.0.10

- Implemented js-controller upgrade via UI

## 0.0.9

- Fixed: hass instance is not created
- Optimized s6-scripts

## 0.0.8

- SUPERVISOR_TOKEN was missing in setup scripts
- Transfer system config from home assistant to ioBroker

## 0.0.7

- Transfer system config from home assistant to ioBroker
- Configure hass instance automatically

## 0.0.6

- Added support for installing extra packages via apt
- Added translations for add-on options
- Added automatic changelog update via GitHub workflow
- Fixed: removed nginx subfilter workaround for ioBroker Admin (reverted)

## 0.0.5

- Added option to install and configure hass adapter automatically
- Added translations for add-on options
- Added support for installing extra packages via apt
- Fixed: removed nginx subfilter workaround for ioBroker Admin (reverted)

## 0.0.4

- Added automatic first-start preparation of ioBroker data directory
- Added USB device access support
- Added option to install and auto-configure the hass adapter

## 0.0.3

- Fixed image naming for multi-architecture builds

## 0.0.2

- Separated container images per platform (amd64 / aarch64)

## 0.0.1

- Initial release
- Added nginx reverse proxy for ioBroker Admin ingress
- Added Node.js 22.x support
- Added GitHub release workflow

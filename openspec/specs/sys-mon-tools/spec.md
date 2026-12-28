# sys-mon-tools

## Purpose
sys_mon_tools provides a set of small command-line utilities for RDK devices. They simulate remote-control key input, query manufacturer data, query and set the device power state, broadcast system events on the IARM Bus, and track power-state transitions through flag files.

## Overview
The package builds six executables: `keySimulator`, `mfr_util`, `QueryPowerState`, `SetPowerState`, `IARM_event_sender` and `pwr-state-monitor`. It also installs the `RDKIrKeyCodes.h` header. Each tool is a standalone, single-purpose process meant to be called from scripts, test harnesses or system services.

## Description
Two communication back ends are used:

- **IARM Bus** (`libIARMBus`): used by `keySimulator`, `mfr_util` and `IARM_event_sender`.
- **Thunder PowerManager plugin** (`libWPEFrameworkPowerController`, header `power_controller.h`): used by `QueryPowerState`, `SetPowerState` and `pwr-state-monitor`.

`keySimulator` also uses the Linux `/dev/uinput` interface to inject input events. The tools are built with autotools (`configure.ac`, `Makefile.am`) as part of the RDK build. L1 unit tests are run by `tests/run_l1_tests.sh` against stubs and mocks in `stubs/` and `tests/mocks/`.

## Requirements

### Requirement: Build outputs
The build SHALL produce the executables `keySimulator`, `mfr_util`, `QueryPowerState`, `SetPowerState`, `IARM_event_sender` and `pwr-state-monitor`, and SHALL install the header `key_simulator/RDKIrKeyCodes.h`.

#### Scenario: Standard build
- **WHEN** the project is built with autotools
- **THEN** all six executables are produced as `bin_PROGRAMS`
- **AND** `RDKIrKeyCodes.h` is installed as a public header

### Requirement: keySimulator key lookup and options
`keySimulator` SHALL accept options of the form `-h`, `-r<N>`, `-i<N>`, `-k<command>` and `-p<seconds>` (upper-case variants are also accepted), with each value attached directly to the option letter. The `-k` value SHALL be looked up by exact string match in the key-command table (`lookUpTable table[]` in `UIEventSimulator.h`).

#### Scenario: Known key command
- **WHEN** invoked as `keySimulator -kexit`
- **THEN** the key code mapped to `exit` is selected and a key-press is sent

#### Scenario: Unknown key command
- **WHEN** the `-k` value is not in the key-command table
- **THEN** it prints "Key code not found" and exits without sending any key

#### Scenario: Help
- **WHEN** invoked with `-h`
- **THEN** it prints usage text listing the options and every key command in the table

#### Scenario: Defaults
- **WHEN** `-r`, `-i` and `-p` are not given
- **THEN** repeat is 1 and interval is 1 second
- **AND** press-and-hold is off, with a hold duration of 5 seconds once `-p` enables it

### Requirement: keySimulator key dispatch
`keySimulator` SHALL initialize the IARM Bus (`IARM_Bus_Init` with `IARM_BUS_UIEVENTSIMULATOR_NAME`, then `IARM_Bus_Connect`) and a uinput virtual device before processing options, and SHALL release both on exit. When a key code was selected it SHALL wait one second before the first key event and a further 50 ms before sending, and SHALL then send the key `repeat` times, sleeping `interval` seconds after each repetition.

#### Scenario: Simple key press
- **WHEN** a key is selected without `-p`
- **THEN** each repetition sends `KET_KEYDOWN` followed by `KET_KEYUP`

#### Scenario: Press and hold
- **WHEN** `-p<seconds>` is given
- **THEN** each repetition sends `KET_KEYDOWN`, then `duration * 20` `KET_KEYREPEAT` events 50 ms apart, then `KET_KEYUP`

#### Scenario: No uinput dispatcher
- **WHEN** `/dev/uinput` cannot be opened or configured
- **THEN** each send attempt prints "UINPUT dispatcher not available" and no event is written

### Requirement: uinput virtual keyboard
The uinput layer SHALL create a virtual input device named `key-simulator` (USB bus, vendor `0xbeef`, product `0xfedc`, version 1) that advertises `EV_KEY` and `EV_SYN` and every Linux key code (and modifier) present in `kcodesMap_IARM2Linux`. It SHALL use `UI_DEV_SETUP` when `UINPUT_VERSION >= 5` and the legacy `uinput_user_dev` write otherwise.

#### Scenario: Key event translation
- **WHEN** the dispatcher receives an IARM key code, key type and source
- **THEN** the key type is mapped to value 1 (`KET_KEYDOWN`), 0 (`KET_KEYUP`) or 2 (`KET_KEYREPEAT`)
- **AND** an `EV_KEY` event followed by an `EV_SYN`/`SYN_REPORT` event is written to `/dev/uinput`

#### Scenario: Modifier handling
- **WHEN** the mapped key has a modifier
- **THEN** the modifier is sent on key-down before the key, and on key-up after the key
- **AND** the modifier is not sent on key-repeat

#### Scenario: Unrecognized IARM key code
- **WHEN** the key code is not in `kcodesMap_IARM2Linux`
- **THEN** "UNrecognized Key code" is logged and the key is mapped to `KED_UNDEFINEDKEY`

#### Scenario: Write failure
- **WHEN** writing to `/dev/uinput` fails
- **THEN** the error is reported and the device is torn down (`UINPUT_term`)

### Requirement: mfr_util argument handling
`mfr_util` SHALL take exactly one argument, one of `--CurrentImageFilename`, `--FlashedFilename`, `--Modelname`, `--HardwareId`, `--Manufacturer`, `--MfgSerialnumber`, and (only when built with `YOCTO_BUILD`) `--PDRIVersion`. Any other invocation SHALL print the help text and return -1.

#### Scenario: Wrong number of arguments
- **WHEN** `mfr_util` is run with no argument or with more than one
- **THEN** the help text is printed and the exit code is -1

#### Scenario: Unknown parameter
- **WHEN** the argument is not a supported parameter
- **THEN** the help text is printed and the exit code is -1

### Requirement: mfr_util data retrieval
`mfr_util` SHALL fetch the requested value through `IARM_Bus_Call` on `IARM_BUS_MFRLIB_NAME` with `IARM_BUS_MFRLIB_API_GetSerializedData`, using these serialized types: `--CurrentImageFilename` and `--FlashedFilename` -> `mfrSERIALIZED_TYPE_IMAGENAME`; `--Modelname` -> `MODELNAME`; `--HardwareId` -> `HWID`; `--Manufacturer` -> `MANUFACTURER`; `--MfgSerialnumber` -> `MANUFACTURING_SERIALNUMBER`; `--PDRIVersion` -> `PDRIVERSION`. It SHALL suppress IARM Bus debug output on stdout during the call and restore stdout before printing the result.

#### Scenario: Successful query
- **WHEN** the IARM call returns `IARM_RESULT_SUCCESS`
- **THEN** the returned buffer is printed to stdout followed by a newline

#### Scenario: Failed query
- **WHEN** the IARM call does not succeed or no buffer could be allocated
- **THEN** it prints "Call failed for <serialized type name>: error code:<code>"

#### Scenario: Stdout redirection fails
- **WHEN** duplicating or redirecting stdout fails
- **THEN** an error message is printed and the exit code is -1

### Requirement: QueryPowerState via PowerManager
`QueryPowerState -c` SHALL initialize the PowerController, call `PowerController_GetPowerState`, print the state, and terminate the PowerController. The printed state SHALL be `OFF`, `STANDBY`, `ON`, `LIGHTSLEEP` or `DEEPSLEEP`, or `Unknown` for any other value.

#### Scenario: Active box
- **WHEN** the plugin reports `POWER_STATE_ON`
- **THEN** `ON` is printed on its own line

#### Scenario: Plugin unavailable
- **WHEN** `PowerController_GetPowerState` returns `POWER_CONTROLLER_ERROR_UNAVAILABLE`
- **THEN** "Error :: PowerManager plugin unavailable" is printed

#### Scenario: Other error
- **WHEN** `PowerController_GetPowerState` returns any other error
- **THEN** "Error :: Unknown" is printed

### Requirement: QueryPowerState from persisted settings
When run without arguments, `QueryPowerState` SHALL read the persisted power settings from `/opt/uimgr_settings.bin` (a `PWRMgr_Settings_t` record, excluding its trailing padding) and print the stored state as `OFF`, `STANDBY`, `ON`, `LIGHTSLEEP`, `DEEPSLEEP` or `Unknown Power state`.

#### Scenario: Settings file readable
- **WHEN** the file can be read
- **THEN** the stored power state name is printed followed by a newline

#### Scenario: Settings file missing or unreadable
- **WHEN** the file cannot be opened or read
- **THEN** "Error in reading PWRMgr settings File" is printed

### Requirement: QueryPowerState help
`QueryPowerState -h` SHALL print usage text describing the `-c` option, the no-argument behavior and the possible output states.

#### Scenario: Help option
- **WHEN** invoked with `-h`
- **THEN** the usage text is printed

### Requirement: SetPowerState command line
`SetPowerState` SHALL require a power-state argument, one of `ON`, `STANDBY`, `LIGHTSLEEP`, `DEEPSLEEP`, `OFF` or `NOP`, and SHALL accept the options `--client <name>`, `--ack <seconds>`, `--delay <d1,d2,...>` and `--await <seconds>`. State names (except `NOP`) are matched case-insensitively against the start of the argument. The `--delay` list SHALL hold at most 10 values.

#### Scenario: Missing state
- **WHEN** no positional state argument is given
- **THEN** "Error: POWER_STATE is mandatory." is written to stderr, usage is printed, and the exit code is `EXIT_FAILURE`

#### Scenario: Invalid state or option
- **WHEN** the state is not recognized or an unknown option is given
- **THEN** usage is printed and the exit code is `EXIT_FAILURE`

#### Scenario: Defaults
- **WHEN** `--ack` and `--await` are not given
- **THEN** the ack mode is -1 (no acknowledgement) and the await time is 0

### Requirement: SetPowerState power change
After parsing, `SetPowerState` SHALL initialize the PowerController, retrying `PowerController_Connect` every 100 ms until the controller is operational, register a pre-change callback, and register the named pre-change client when `--client` is given. It SHALL wait 100 ms, then, unless the state is `NOP`, call `PowerController_SetPowerState` with key code 0 and the reason string `sys_mon_tool[SetPowerState]`, and print `SetPowerState :: Success`, `SetPowerState :: Failed :: PowerManager plugin unavailable` or `SetPowerState :: Failed`.

#### Scenario: Successful change
- **WHEN** `PowerController_SetPowerState` returns `POWER_CONTROLLER_ERROR_NONE`
- **THEN** "SetPowerState :: Success" is printed

#### Scenario: NOP
- **WHEN** the state is `NOP`
- **THEN** no power state is set, but registration, delay handling, await and cleanup still run

#### Scenario: Connect retries
- **WHEN** the PowerController is not operational
- **THEN** it keeps retrying `PowerController_Connect` every 100 ms and logs the reason (Thunder or PowerManager unavailable)

### Requirement: SetPowerState pre-change acknowledgement and delay
On `onPowerModePreChangeEvent` the tool SHALL record the transaction id and acknowledge according to `--ack`: -1 never acknowledges; 0 calls `PowerController_PowerModePreChangeComplete` immediately; N > 0 calls it from a worker thread after about N seconds minus 50 ms. For each positive value in `--delay` it SHALL call `PowerController_DelayPowerModeChangeBy` with the recorded transaction id and wait that time less 50 ms. It SHALL wait up to about 500 ms for the transaction id to be received before applying delays.

#### Scenario: Immediate ack
- **WHEN** `--ack 0` is given and a pre-change event arrives
- **THEN** the change is acknowledged immediately

#### Scenario: Delayed change
- **WHEN** `--delay 2,3` is given and a transaction id was received
- **THEN** `DelayPowerModeChangeBy` is called with 2 and then with 3, each followed by a wait

### Requirement: SetPowerState shutdown
Before exiting, `SetPowerState` SHALL sleep for `--await` seconds when positive, join any ack thread, remove the registered client, unregister the pre-change callback and call `PowerController_Term`.

#### Scenario: Await
- **WHEN** `--await 5` is given
- **THEN** the process stays alive at least 5 seconds before cleanup

### Requirement: IARM_event_sender invocation forms
`IARM_event_sender` SHALL select its behavior from the argument count and event name:

| Args after the program name | Form |
|---|---|
| 2 | `<event name> <status>`: numeric status event |
| 3 | `<event name> <payload>`: string payload event; for `PeripheralUpgradeEvent` the payload is `<arg2>:<arg3>` |
| 4 | `CustomEvent <stateId> <state> <error>`, or `USBMountChangedEvent <mounted> <device> <dir>` |
| 5 | `usbdetected <action> <vendor> <productid> <devicename>`, or `EISSAppIdEvent` with four numeric ids |

Any other combination, or no arguments, SHALL log the usage text and return 1.

#### Scenario: Missing arguments
- **WHEN** fewer than one argument is given
- **THEN** usage is logged and the exit code is 1

#### Scenario: Numeric status event
- **WHEN** invoked as `IARM_event_sender <name> <status>` with two arguments
- **THEN** the status is converted with `atoi` to an unsigned char and `sendIARMEvent` is called, returning 0

### Requirement: IARM_event_sender system-state events
For numeric events, event names (case-insensitive) in the built-in list SHALL be broadcast on `IARM_BUS_SYSMGR_NAME` as `IARM_BUS_SYSMGR_EVENT_SYSTEMSTATE` with the mapped state id, the given status as state, and error 0. The list is: `ImageDwldEvent`, `GatewayConnEvent`, `TuneReadyEvent`, `MocaStatusEvent`, `ChannelMapEvent`, `NTPReceivedEvent`, `PartnerIdEvent`, `FirmwareStateEvent`, `IpmodeEvent`, `usbdetected`, `LogUploadEvent`, `RedStateEvent`. `EISSFilterEvent` SHALL instead be broadcast as `IARM_BUS_SYSMGR_EVENT_EISS_FILTER_STATUS`. `CustomEvent` SHALL broadcast `IARM_BUS_SYSMGR_EVENT_SYSTEMSTATE` with the given state id, state and error.

#### Scenario: Known system state event
- **WHEN** the event name is `TuneReadyEvent` with status 1
- **THEN** a `SYSTEMSTATE` event with `IARM_BUS_SYSMGR_SYSSTATE_TUNEREADY`, state 1, error 0 is broadcast

#### Scenario: Unknown event name
- **WHEN** the event name is not in the list and not otherwise handled
- **THEN** "There are no matching IARM sys events" is logged and nothing is broadcast

### Requirement: IARM_event_sender specialized events
The tool SHALL broadcast the following events with the described payload handling:

- `IntrusionEvent` (payload): `IARM_BUS_SYSMGR_EVENT_INTRUSION` with the payload copied into `intrusionData`.
- `EISSAppIdEvent` (four numeric ids): `IARM_BUS_SYSMGR_EVENT_EISS_APP_ID_UPDATE` with a count of 4.
- `USBMountChangedEvent` (payload `mounted:device:dir`): `IARM_BUS_SYSMGR_EVENT_USB_MOUNT_CHANGED`.
- `IpmodeEvent` (payload): `SYSTEMSTATE` for `IARM_BUS_SYSMGR_SYSSTATE_IP_MODE`, state 1, with the payload in `payload`.
- `usbdetected` (payload `action:vendor:productid:devicename`): `add` sets `inserted = 0` and `remove` sets `inserted = 1`.
- `PeripheralUpgradeEvent` (when `CTRLM_ENABLED`): an `IARM_Bus_Call` to `CTRLM_DEVICE_UPDATE_IARM_CALL_UPDATE_AVAILABLE` with firmware location and names.
- `MaintenanceMGR` (when `HAS_MAINTENANCE_MANAGER`): a module-status event for numeric input, or a start-time update for payload input.
- `AppDownloadEvent` (numeric) and `RDMAppStatusEvent` (newline-separated `key:value` payload), when `PLATFORM_SUPPORTS_RDMMGR`: RDM manager events.
- `WiFiInterfaceStateEvent` (numeric, when `HAS_WIFI_SUPPORT`): a Wi-Fi interface enabled/disabled event.

Event names SHALL be matched case-insensitively. The tool SHALL connect to the IARM Bus before broadcasting and disconnect and terminate afterwards.

#### Scenario: Intrusion event
- **WHEN** invoked as `IARM_event_sender IntrusionEvent <json>`
- **THEN** the payload is broadcast as an `IARM_BUS_SYSMGR_EVENT_INTRUSION` event

#### Scenario: USB mount change
- **WHEN** invoked as `IARM_event_sender USBMountChangedEvent 1 /dev/sda1 /mnt/usb`
- **THEN** an event with `mounted=1`, `device=/dev/sda1`, `dir=/mnt/usb` is broadcast

#### Scenario: Optional integrations compiled out
- **WHEN** an event requires a feature macro that was not defined at build time
- **THEN** that event is not handled and falls through to the "no matching IARM events" path

### Requirement: IARM_event_sender payload size limit
When a 3-argument payload event exceeds `IARM_BUS_SYSMGR_Intrusion_MaxLen`, the tool SHALL truncate the payload, mark truncation with a `+` character and terminate it with the JSON suffix `"}]}` so the truncated payload remains valid JSON, then send the abbreviated payload.

#### Scenario: Oversized payload
- **WHEN** the payload is longer than the maximum
- **THEN** an abbreviated payload ending in `+"}]}` is broadcast

### Requirement: pwr-state-monitor startup state
At startup `pwr-state-monitor` SHALL initialize the PowerController, retry `PowerController_Connect` every 100 ms until operational, read the current power state with `PowerController_GetPowerState`, and set the mode flags: state `ON` selects Power ON mode, and `OFF`, `STANDBY`, `LIGHTSLEEP` and `DEEPSLEEP` select Standby mode. If the state cannot be read or is unknown it SHALL log the problem and leave the flag files unchanged.

#### Scenario: Boot in ON
- **WHEN** the current state is `POWER_STATE_ON`
- **THEN** `/tmp/.power_on` is created and `/tmp/.standby` is removed

#### Scenario: Boot in a standby state
- **WHEN** the current state is `OFF`, `STANDBY`, `LIGHTSLEEP` or `DEEPSLEEP`
- **THEN** `/tmp/.standby` is created, `/tmp/.power_on` is removed, and the light-sleep monitor thread is started

### Requirement: pwr-state-monitor change tracking
`pwr-state-monitor` SHALL register a power-mode-changed callback and stay alive indefinitely by blocking on a GLib async queue. On each change it SHALL apply Power ON mode when the new state is `POWER_STATE_ON`, and Standby mode for every other state.

#### Scenario: Transition to ON
- **WHEN** a change to `POWER_STATE_ON` is reported
- **THEN** `/tmp/.power_on` is created and `/tmp/.standby` is removed

#### Scenario: Transition to any non-ON state
- **WHEN** a change to any other state is reported
- **THEN** `/tmp/.standby` is created, `/tmp/.power_on` is removed, and the light-sleep monitor thread is started

#### Scenario: Queue creation fails
- **WHEN** the GLib async queue cannot be created
- **THEN** the process prints an error and returns 1

### Requirement: pwr-state-monitor light-sleep logging
On entering Standby mode the monitor SHALL start a detached thread that, unless `/tmp/.lightsleep_on` already exists, creates `/tmp/.lightsleep_on` and appends timestamped lines (`%Y-%m-%d %H:%M:%S`) to `/tmp/lightsleep.log`. If `/tmp/.power_on` already exists, it SHALL log "Box is in Power ON mode, journalctl will sync the logs..!", remove `/tmp/.lightsleep_on` and exit. Otherwise it SHALL log "Starting the lightsleep monitoring..!" and poll every 60 seconds until `/tmp/.power_on` appears, then log that the box has returned to Power ON, remove `/tmp/.lightsleep_on` and exit.

#### Scenario: Single monitor instance
- **WHEN** `/tmp/.lightsleep_on` already exists on entering Standby mode
- **THEN** the new thread exits immediately

#### Scenario: Return to ON
- **WHEN** `/tmp/.power_on` appears while monitoring
- **THEN** a log line is appended, `/tmp/.lightsleep_on` is removed, and the thread exits within 60 seconds

## Architecture / Design

The package is organised as six independent components (one per executable) over three layers: command-line front end, communication back end (IARM Bus or PowerController), and the system resource touched (uinput device, settings file, flag files).

```
 keySimulator ----+--> IARM Bus (UIEVENTSIMULATOR)
 (+ uinput.c)     +--> /dev/uinput  ("key-simulator" virtual device)

 mfr_util ----------> IARM Bus (MFRLIB)

 IARM_event_sender --> IARM Bus (SYSMGR, MaintMGR, RDMMGR, NetSrvMgr, ctrlm)

 QueryPowerState ---+
 SetPowerState -----+--> PowerController --> Thunder PowerManager plugin
 pwr-state-monitor -+

 QueryPowerState (no args) --> reads /opt/uimgr_settings.bin
 pwr-state-monitor ----------> writes /tmp/.power_on, /tmp/.standby,
                               /tmp/.lightsleep_on, /tmp/lightsleep.log
```

| Component | Source module |
|---|---|
| keySimulator | `key_simulator/IARM_BUS_UIEventSimulator.c`, `key_simulator/uinput.c`, `key_simulator/UIEventSimulator.h` |
| mfr_util | `mfr-utils/sys_mfr_utils.c` |
| QueryPowerState | `iarm_query_powerstate/IARM_Bus_CheckPowerStatus.c` |
| SetPowerState | `iarm_set_powerstate/IARM_BUS_SetPowerStatus.c` |
| IARM_event_sender | `iarm-event-sender/IARM_event_sender.c` |
| pwr-state-monitor | `power-state-monitor/powerStateMonitorMain.c` |

- Each tool is a single C translation unit (`keySimulator` also links `uinput.c`). Processes share no state other than the buses and the flag files.
- The legacy `key_simulator/IARM_UIEventSimulator.c` and the top-level `Makefile` are for older non-autotools builds and are not part of the autotools targets.
- For L1 tests, `stubs/` and `tests/mocks/` provide test doubles of the IARM Bus, the PowerController API (`stubs/power_controller.h`, `stubs/powerctrl_stubs.cpp`), the safec string functions (`stubs/safec_lib.h`) and the legacy CMAF library (`tests/mocks/libCMAF.h`).

## External Interfaces
- **Command lines**: see the requirements above. Each tool takes its input as arguments, prints results to stdout, and returns an exit code (see each requirement for the values).
- **IARM Bus**: `IARM_BUS_UIEVENTSIMULATOR_NAME`, `IARM_BUS_MFRLIB_NAME`, `IARM_BUS_SYSMGR_NAME`, `IARM_BUS_MAINTENANCE_MGR_NAME`, `IARM_BUS_RDMMGR_NAME`, `IARM_BUS_NM_SRV_MGR_NAME`, `CTRLM_MAIN_IARM_BUS_NAME`.
- **Thunder PowerManager**: `PowerController_*` C API declared in `power_controller.h` (`Init`, `Connect`, `IsOperational`, `GetPowerState`, `SetPowerState`, `RegisterPowerModePreChangeCallback`, `RegisterPowerModeChangedCallback`, `AddPowerModePreChangeClient`, `PowerModePreChangeComplete`, `DelayPowerModeChangeBy`, `Term`). The functions return `POWER_CONTROLLER_ERROR_NONE`, `POWER_CONTROLLER_ERROR_UNAVAILABLE` or another error code, and power states are `POWER_STATE_*` values.
- **Files**: `/dev/uinput`, `/opt/uimgr_settings.bin`, `/tmp/.power_on`, `/tmp/.standby`, `/tmp/.lightsleep_on`, `/tmp/lightsleep.log`.
- **Conditional build macros**: `YOCTO_BUILD`, `HAS_MAINTENANCE_MANAGER`, `PLATFORM_SUPPORTS_RDMMGR`, `HAS_WIFI_SUPPORT`, `CTRLM_ENABLED`, `UINPUT_VERSION`.

Usage examples (from the tool usage text and tests):

```
keySimulator -r3 -i2 -kmenu            # press "menu" 3 times, 2 s apart
keySimulator -kexit -p3                # hold "exit" for 3 s
mfr_util --Modelname                   # print the model name
QueryPowerState -c                     # state from the PowerManager plugin
QueryPowerState                        # state from /opt/uimgr_settings.bin
SetPowerState --client C1 --ack 0 STANDBY
IARM_event_sender TuneReadyEvent 1
IARM_event_sender CustomEvent 5 1 0
IARM_event_sender USBMountChangedEvent 1 /dev/sda1 /mnt/usb
```

## Performance
Timing behaviour is fixed in code. These values are the performance targets that the L1 tests and any measurement should check:

- `PowerController_Connect` retry interval: 100 ms (`SetPowerState`, `pwr-state-monitor`).
- `SetPowerState`: 100 ms wait before setting the state; up to 5 x 100 ms (about 500 ms) waiting for a transaction id; ack and delay waits are the requested seconds less 50 ms.
- `keySimulator`: 1 s before the first key, 50 ms before sending, and 50 ms between hold-repeat events. A key-up follows a key-down after about 100 microseconds when not holding.
- `pwr-state-monitor` light-sleep monitor: polls every 60 seconds and has no other background load; the main thread blocks on a GLib async queue.
- Memory: no dynamic growth beyond a single IARM parameter buffer (`mfr_util`) and fixed-size event structures (`IARM_event_sender`).

Performance results are not measured separately. The L1 tests replace `usleep`/`sleep` with counting mocks (for example in `tests/test_set_power_state.c` and `tests/test_key_simulator.c`), so they verify that the waits happen without taking real time; they do not measure latency.

## Security
- `keySimulator` needs write access to `/dev/uinput`, which allows injecting arbitrary key input. It should be run only by privileged or test contexts.
- Event payloads from the command line are copied into fixed-size IARM structures; copies SHALL be bounded and NUL-terminated (the existing code uses `strncpy` with explicit termination).
- Threat model: the trust boundary is the process command line and the local files and buses the tools use. Main risks are (1) an untrusted caller supplying oversized or malformed arguments, which is mitigated by bounded copies and by the payload truncation rule; (2) an unauthorised local user injecting key input or IARM events, which relies on device node and IARM Bus permissions; and (3) tampering with the flag files in `/tmp` or the settings file in `/opt`, which relies on filesystem permissions. The tools do no authentication of their own.
- Validation: the L1 tests exercise argument validation, truncation and error paths, and Coverity builds (`cov_build.sh`) are used for static analysis.

## Versioning & Compatibility
- Releases use a major.minor.patch numbering (for example version 1.0.13, tracked in `CHANGELOG.md`); `configure.ac` declares `AC_INIT([key_simulator], [1.0], ...)`.
- `mfr_util --PDRIVersion` exists only in `YOCTO_BUILD` builds.
- `--CurrentImageFilename` and `--FlashedFilename` intentionally share the same serialized type to avoid breaking callers.
- Backward compatibility: command-line options and output text are consumed by scripts, so they should not change without updating callers. The legacy non-autotools `Makefile` and `IARM_UIEventSimulator.c` are retained for older builds.
- Migration: `QueryPowerState` offers both the PowerManager plugin query (`-c`) and the older read of the persisted settings file (no argument); both remain available.

## Conformance Testing & Validation
- `tests/run_l1_tests.sh` builds and runs one L1 test binary per tool: `test_uinput`, `test_set_power_state`, `test_query_power_state`, `test_mfr_utils`, `test_key_simulator`, `test_iarm_event_sender`, `test_power_state_monitor` and `test_legacy_key_simulator`, compiled with `--coverage` against the stubs in `stubs/` and mocks in `tests/mocks/`.
- `cov_build.sh` supports Coverity builds.

## Covered Code
- key_simulator/IARM_BUS_UIEventSimulator.c:
    - main
    - UIEventSimulator_Start
    - findKeyCode
    - sendCommand
    - sendKeyEventToIARM
    - usage
    - UIEventSimulator_Stop
- key_simulator/uinput.c:
    - getKeyCode
    - getKeyValue
    - udispatcher_internal
    - udispatcher
    - UINPUT_init
    - UINPUT_GetDispatcher
    - UINPUT_term
- key_simulator/UIEventSimulator.h:
    - table (key command lookup)
- key_simulator/IrInputRemoteKeyCodes.h:
    - kcodesMap_IARM2Linux
- key_simulator/RDKIrKeyCodes.h:
- key_simulator/uInputInternal.h:
    - UINPUT_init
    - UINPUT_GetDispatcher
    - UINPUT_term
- mfr-utils/sys_mfr_utils.c:
    - main
    - displayHelp
    - validateParams
- iarm_query_powerstate/IARM_Bus_CheckPowerStatus.c:
    - main
    - usage
- iarm_set_powerstate/IARM_BUS_SetPowerStatus.c:
    - main
    - usage
    - parseCSV
    - asyncThreadMain
    - onPowerModePreChangeEvent
    - initController
    - terminateController
    - runDelay
- iarm-event-sender/IARM_event_sender.c:
    - main
    - sendIARMEvent
    - sendIARMEventPayload
    - sendCustomIARMEvent
- power-state-monitor/powerStateMonitorMain.c:
    - main
    - power_monitor_init
    - _lightsleepEventHandler
    - setModeSettings
    - lightsleep_monitor
    - file_exists
    - get_timestamp
- key_simulator/IARM_UIEventSimulator.c:
    - main
    - initCMAF
    - findKeyCode
    - sendCommand
    - sendKeyEventToCMAF
    - usage
- Makefile.am:
- Makefile:
- configure.ac:
- tests/run_l1_tests.sh:
- tests/test_key_simulator.c:
    - test_key_code_lookup
    - test_repeated_key_down_up_sequence
    - test_press_and_hold_repeats_then_releases
    - test_dispatcher_absence_is_handled
    - test_start_and_stop_lifecycle
    - test_cli_lifecycle_and_options
- tests/test_legacy_key_simulator.c:
    - test_key_code_lookup
    - test_cli_help_and_no_command
    - test_cli_key_repeat_and_option_handling
    - test_cli_invalid_key_and_cmaf_init_failure
- tests/test_uinput.c:
- tests/test_uinput_main.c:
    - run_uinput_tests
- tests/test_mfr_utils.c:
    - test_parameter_validation
    - test_cli_queries_matching_type_and_prints_result
    - test_invalid_cli_arguments_do_not_call_bus
- tests/test_query_power_state.c:
    - test_power_controller_states
    - test_power_controller_errors
    - test_help_does_not_connect_to_power_controller
    - test_settings_file_state_and_failures
    - __wrap_open
    - __wrap_close
    - __wrap_read
    - __wrap_lseek
    - close
- tests/test_set_power_state.c:
    - test_power_state_arguments
    - test_invalid_and_missing_state_skip_controller
    - test_nop_skips_power_state_call
    - set_power_state_main
- tests/test_iarm_event_sender.c:
    - test_system_state_event_payload
    - test_custom_state_and_intrusion_payloads
    - test_broadcast_error_is_propagated
    - test_cli_usage_and_invalid_arguments
    - test_cli_routes_system_and_custom_events
    - test_cli_intrusion_payload_and_truncation
    - test_cli_usb_mount_and_detection_events
    - test_eiss_app_id_payload_dispatch
    - test_cli_peripheral_payload_route
- tests/test_power_state_monitor.c:
    - test_on_and_standby_flag_updates
    - test_power_mode_callback_updates_state_flags
    - test_initial_state_sets_power_flags
    - test_power_controller_connection_retries
    - test_monitor_thread_file_and_exit_paths
    - test_flag_file_and_thread_failures
    - test_main_registers_callback_and_handles_queue
    - __wrap_stat
    - __wrap_fclose
    - __wrap_fprintf
    - __wrap_remove
    - __wrap_pthread_detach
    - __wrap_g_async_queue_pop
- stubs/iarm_stubs.cpp:
- stubs/powerctrl_stubs.cpp:
- stubs/power_controller.h:
    - PowerController_Init
    - PowerController_Term
    - PowerController_Connect
    - PowerController_IsOperational
    - PowerController_GetPowerState
    - PowerController_SetPowerState
    - PowerController_RegisterPowerModePreChangeCallback
    - PowerController_UnRegisterPowerModePreChangeCallback
    - PowerController_RegisterPowerModeChangedCallback
    - PowerController_UnRegisterPowerModeChangedCallback
    - PowerController_AddPowerModePreChangeClient
    - PowerController_RemovePowerModePreChangeClient
    - PowerController_PowerModePreChangeComplete
    - PowerController_DelayPowerModeChangeBy
    - PowerController_Reboot
    - PowerController_RegisterRebootBeginCallback
    - PowerController_UnRegisterRebootBeginCallback
    - PowerController_GetPowerStateBeforeReboot
    - PowerController_SetDeepSleepTimer
    - PowerController_RegisterDeepSleepTimeoutCallback
    - PowerController_UnRegisterDeepSleepTimeoutCallback
    - PowerController_GetLastWakeupReason
    - PowerController_GetLastWakeupKeyCode
    - PowerController_SetWakeupSrcConfig
    - PowerController_GetWakeupSrcConfig
    - PowerController_SetNetworkStandbyMode
    - PowerController_GetNetworkStandbyMode
    - PowerController_RegisterNetworkStandbyModeChangedCallback
    - PowerController_UnRegisterNetworkStandbyModeChangedCallback
    - PowerController_SetTemperatureThresholds
    - PowerController_GetTemperatureThresholds
    - PowerController_SetOvertempGraceInterval
    - PowerController_GetOvertempGraceInterval
    - PowerController_GetThermalState
    - PowerController_RegisterThermalModeChangedCallback
    - PowerController_UnRegisterThermalModeChangedCallback
    - PowerController_RegisterOperationalStateChangeCallback
    - PowerController_UnRegisterOperationalStateChangeCallback
    - PowerController_SetSystemMode
- stubs/safec_lib.h:
    - strcmp_s
    - strcasecmp_s
    - memcmp_s
- tests/mocks/libCMAF.h:
    - CMAF_Init
    - CMAF_Malloc
    - CMAF_NotifyEvent
- tests/mocks/uidev.h:

---

## Open Queries
_No open queries._

## References
- `CHANGELOG.md`, `CONTRIBUTING.md`
- `tests/run_l1_tests.sh`
- https://github.com/rdkcentral/sys_mon_tools

## Change History
- 2026-12-28 - openspec-explore - Initial spec generated from the current code.
- 2026-12-28 - openspec-templater - Restructured to match spec template.

## Communication bus
The main controller board communicates with its peers by means of the CAN protocol. The CAN is serial protocol with framing, check sums and conflicts resolutions readily available. It makes it very convenient as common communication bus connecting several parts of the system. The downside is small maximum message size of only 8 bytes for legacy protocol version. So the larger blocks of information should be split onto multiple small pieces. Every message has numeric ID uniquely identifying its sender and format. The message IDs are typically chosen in advance so that the sets of ID used by different parts of the system don't overlap. Only one device may transmit to the bus at the same time while all devices are able to listen to the message simultaneously. There are no means of message reception confirmation built in to the protocol itself. So the communicating devices have to implement such confirmation themselves or rely on the fully asynchronous messaging.

## Communication model
The typical Smart Scan system has only two devices connected to the CAN bus - the main controller (MC) and user interface controller (UIC) providing interface to the user and optionally connected to other devices by means of separate communication channels. Those two devices use completely asynchronous communication model. The MC is sending events of several types representing its state with fixed intervals or in case the relevant part of its state changed. The UIC may send a command message to MC to change its operation mode. No response is expected to either message. The UIC may detect reception of the command by observing MC state changes delivered in the relevant event messages sent by MC. All communications over CAN bus take place at bit rate of 100kBPS (100000 bits per second).

## Message types
Currently the following message IDs are in use:

| Symbolic name        | Value | Direction | Description                                       |
|----------------------|-------|-----------|---------------------------------------------------|
| CAN_ID_SCANER_CMD    | 0x311 | UIC -> MC | scanner command sent to controller                |
| CAN_ID_SCANER_INFO   | 0x321 | MC -> UIC | scanner version and status info sent periodically |
| CAN_ID_SCANER_CFG    | 0x322 | MC -> UIC | scanner configuration message sent periodically   |
| CAN_ID_SCANER_STATUS | 0x325 | MC -> UIC | scanner status message sent periodically          |
| CAN_ID_SCANER_MON    | 0x326 | MC -> UIC | scanner monitoring message sent periodically      |

The first message type represents the command sent to the MC to change its operation mode. Other message types represent events sent by MC with fixed intervals or in case the relevant part of its state changed. Note that changes in operation mode are not persistent. The MC will fall back to default operation mode on restart or after power loss. Typically the UIC uses the following algorithm to control MC operation mode:
1. UIC saves operation mode selected by user in non-volatile memory
2. UIC monitors events sent by MC to observe its operation mode
3. UIC sends commands in order to change operation mode if it detects that current mode does not match the one selected by user

## Message format
Messages are listed per message ID (see above).
### CAN_ID_SCANER_INFO
| Offset | Symbolic name   | Description               |
|--------|-----------------|---------------------------|
| 0      | model           | the model id              |
| 1      | revision        | MC board revision         |
| 2      | ver_maj         | main MCU version major    |
| 3      | ver_min         | main MCU version minor    |
| 4      | co_ver_maj      | co-proc MCU version major |
| 5      | co_ver_min      | co-proc MCU version minor |
| 6      | hw_status       | hardware status code      |
| 7      | hw_status_flags | hardware status flags     |

The following hardware status codes may be set in hw_status (in the order of increasing severity):
| Value | Symbolic name   | Description               |
|-------|-----------------|---------------------------|
| 0     | sta_ok          | Healthy status            |

Transient statuses:
| Value | Symbolic name   | Description                                |
|-------|------------------|-------------------------------------------|
| 1     | sta_initializing | MC initializing                           |
| 4     | sta_bad_power    | low input power voltage                   |
| 5     | sta_rx_overload  | receiver overloaded                       |
| 6     | sta_bad_rx_coil  | bad coil wiring                           |
| 8     | sta_pa_overcurr  | power amplifier overload                  |
| 9     | sta_pa_overheat  | power amplifier overheat                  |
| 16    | sta_bad_data     | bad data received from co-processor       |
| 17    | sta_no_data      | no data from co-processor withing timeout |

Fatal statuses:
| Value | Symbolic name            | Description                                  |
|-------|--------------------------|----------------------------------------------|
| 32    | sta_fatal_               | the first fatal status                       |
| 36    | sta_bad_counter          | bad passage counter                          |
| 40    | sta_bad_command          | bad command received                         |
| 48    | sta_bad_config           | bad configuration received from co-processor |
| 60    | sta_revision_mismatch_co | co-processor revision mismatch               |
| 61    | sta_revision_mismatch    | main MCU revision mismatch                   |

The following hardware status flags may be set in hw_status_flags:
| Value | Symbolic name   | Description                                  |
|-------|-----------------|----------------------------------------------|
| 1     | stafl_has_cnt0  | first pass counter present                   |
| 2     | stafl_has_cnt1  | second pass counter present                  |

### CAN_ID_SCANER_CFG
| Offset | Symbolic name   | Value range | Default | Description                                                   |
|--------|-----------------|-------------|---------|---------------------------------------------------------------|
| 0      | freq_band       | 0..5        | 0       | frequency band                                                |
| 1      | sens_lvl        | 0..4        | 2       | sensitivity level (0-lowest, 4-highest sensitivity)           |
| 2      | flags           | see below   | 0       | configuration flags                                           |
| 3      | sens_tune       | -128..127   | 0       | sensitivity tuning (-128 - lowest, 127 - highest sensitivity) |
| 4      | fe_sel          | -128..127   | 0       | ferromagnetic selectivity (negative values suppress ferromagnetic materials detection, positive - suppress non-ferromagnetic materials detection) |
| 5      | tx_lvl          | 1..255      | 100     | tx amplitude (% to normal)                                    |
| 6      | noise_thr       | 0..255      | 200     | noise level above detection threshold that blocks detector    |
| 7      | reserved        |             |         | currently unused                                              |

The following configuration flags may be set:
| Value | Symbolic name   | Description                                           |
|-------|-----------------|-------------------------------------------------------|
| 1     | scan_cfg_narrow_zone_display  | show only alert zones by led strings    |
| 2     | scan_cfg_suppress_idle_alerts | suppress alerts if counters not crossed |

### CAN_ID_SCANER_STATUS
| Offset | Symbolic name   | Description                                               |
|--------|-----------------|-----------------------------------------------------------|
| 0      | status          | scaner status code                                        |
| 1      | signal_lvl      | signal level in 0..255 scale                              |
| 2      | noise_lvl       | noise  level in 0..255 scale                              |
| 3      | pass_count      | two 4 bit counters for front and back pass count combined |   
| 4..5   | alert_zones     | alerting zones bitmap                                     |
| 6..7   | active_zones    | active zones bitmap                                       |

The following status codes may be set in status field:
| Value | Symbolic name           | Description                             |
|-------|-------------------------|-----------------------------------------|
| 0     | scan_status_not_started | not yet started                         |
| 1     | scan_status_ready       | ready for detection                     |
| 2     | scan_status_alerting    | alerting                                |
| 3     | scan_status_occupied    | passage counter beam is blocked         |
| 4     | scan_status_noisy       | too much noise                          |
| 5     | scan_status_suspended   | detection suspended (currently unused)  |
| 14    | scan_status_err         | error (code in hw_status)               |
| 15    | scan_status_err_fatal   | fatal error (code in hw_status)         |

The pass_count field consists of two 4 bit fields representing passage counts in two directions. If UIC needs to maintain full passage count it have to monitor scaner status messages in order to detect 4 bit counters overflow and advance its own counter accordingly. Note that MC does not save passage counters in non-volatile memory. So they are reset to 0 on power up. On the other hand UIC may save ts own counter in non-volatile memory if necessary.

The alert_zones and active_zones 16 bit fields represent bitmaps of detection zones where the signal exceeding noise threshold was detected. There are 10 zones in total. The first zone represented by the least significant bit of bitmap corresponds to the physically topmost detection zone. The active_zones bitmap represents all zones where the signal was detected. The alert_zones bitmap contains only the most important active zones selected by heuristic algorithm considering relative signal strength of the active zones.

### CAN_ID_SCANER_MON
| Offset | Symbolic name   | Description                      |
|--------|-----------------|----------------------------------|
| 0..1   | inp_volt        | power input voltage (mV)         |
| 2..3   | inp_curr        | power input current (mA)         |
| 4..5   | mcu_volt        | MCU voltage (mV)                 |
| 6      | mcu_temp        | MCU temperature (C)              |
| 7      | amp_temp        | power amplifier temperature (C)  |

### CAN_ID_SCANER_CMD
| Offset | Symbolic name   | Description                      |
|--------|-----------------|----------------------------------|
| 0      | cmd             | command code                     |
| 1..7   | payload         | command payload                  |

Currently the only command code implemented is scan_cmd_setup = 1. It is used to change scaner configuration. The corresponding payload contains the same 7 bytes as CAN_ID_SCANER_CFG message except the reserved field. The MC does not confirm new config acceptance. It just starts to report new configuration in its CAN_ID_SCANER_CFG messages.

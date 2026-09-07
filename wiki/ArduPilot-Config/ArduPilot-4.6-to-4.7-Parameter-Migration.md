# ArduPilot Copter 4.6 → 4.7 Parameter Migration

Reference for migrating a Copter parameter set from ArduPilot 4.6.x to 4.7.x.

**Audience:** humans *and* AI agents. If you are an AI applying this to another drone
project, read [Method](#method-how-to-do-this-reliably) first — the single most important
point is that **the official ArduPilot documentation page is incomplete and in one case
wrong**, so a doc-driven migration will silently miss parameters.

Derived from a real migration of `FPVDroneV2` (MicoAir743v2, Copter 4.6.3 → 4.7.1),
verified against before/after parameter dumps from the physical flight controller.

---

## TL;DR — the three ways to get this wrong

1. **Renaming without converting the value.** Most 4.7 renames are unit changes
   (cm → m, cm/s → m/s, centidegrees → degrees). A pure find-and-replace leaves a
   `WP_SPD` of `450` — that is 450 m/s, not 4.5 m/s.
2. **Carrying `ARMING_CHECK` across as-is.** `ARMING_CHECK` (checks to *perform*) became
   `ARMING_SKIPCHK` (checks to *skip*). `ARMING_CHECK,1` → `ARMING_SKIPCHK,0`.
   Writing `ARMING_SKIPCHK,1` **disables every arming check**.
3. **Trusting the docs page for completeness.** It omits the `LOIT_*`, `RNGFND1_*`,
   `SYSID_THISMAV`, `PSC_ACCZ_*` suffix and `WPNAV_{JERK,RFND_USE,TER_MARGIN}` renames,
   and it lists `AVOID_ANGLE_MAX → AVOID_ANG_MAX` when the parameter was in fact removed.

---

## Method — how to do this reliably

Do **not** drive the migration from
<https://ardupilot.org/copter/docs/common-param-name-changes.html> alone. Use the
firmware itself as the source of truth:

1. **Get a 4.7 parameter dump.** Either connect the FC and let Ardupilot Methodic
   Configurator (AMC) regenerate `00_default.param` / `complete.param`, or use AMC's
   `empty_4.7.x/00_default.param` template. This is the authoritative 4.7 namespace.
2. **Diff your working files against that namespace.** Any parameter name in your
   config that is absent from the 4.7 dump is renamed, removed, or belongs to a
   disabled driver:
   ```sh
   grep -oE '^[A-Z][A-Z0-9_]*' 00_default.param | sort -u > fc47.txt
   for f in *.param; do
     grep -oE '^[A-Z][A-Z0-9_]*' "$f" | sort -u | comm -23 - fc47.txt
   done
   ```
3. **Derive each scale factor from before/after pairs, not from intuition.** If you have
   FC dumps from both firmware versions (AMC keeps `autobackup_NN.param` snapshots),
   the ratio of old value to new value *is* the conversion factor. Cross-check against
   the 4.6 vs 4.7 **default** values for the same parameter.
4. **Check bitmask parameters that survived the rename.** Some parameters keep their name
   but have individual *bits* deprecated — a namespace diff will not find these, because
   the name still exists. In 4.7 this affects `SERIALn_OPTIONS` bits 10 and 12, which moved
   to `MAVn_OPTIONS` bits 1 and 2. Scan for them explicitly:
   ```sh
   grep -h '^SERIAL[0-9]*_OPTIONS,' *.param | awk -F, \
     '{v=$2+0; if (and(v,1024) || and(v,4096)) print "  affected: " $0}'
   ```
   See [The `MAVn` index is **not** the `SERIALn` index](#the-mavn-index-is-not-the-serialn-index).
5. **Beware "absent" ≠ "renamed".** A parameter missing from a dump may simply belong to
   a driver that is disabled on that board (`RNGFND1_*` when `RNGFND1_TYPE=0`,
   `INS_TCAL*`, `BARO1_WCF_*`, `*_TYPE` driver stubs), or to a Lua script rather than
   firmware (e.g. `MAGH_*`). Confirm against a dump where the feature is enabled.
6. **Validate after converting.** Re-run step 2; it should return nothing but known
   feature-disabled and script parameters.

### Why default-to-default beats tuned-to-tuned

When deriving a factor, compare the **4.6 default** to the **4.7 default**. Comparing a
*tuned* 4.6 value to its 4.7 counterpart can mislead, because the firmware upgrade does
not always migrate tuned values — see [Known upgrade hazards](#known-upgrade-hazards).

---

## Change-type legend

| Type | Meaning |
|---|---|
| **Rename** | Name changed, value carries over unchanged. |
| **Rename + convert** | Name *and* units changed; the value must be scaled. |
| **Semantic change** | Meaning of the value changed; a scale factor is not enough. |
| **Removed** | No longer exists in 4.7. Delete the line. |

---

## Complete rename table

`Doc?` = listed on the official ArduPilot parameter-name-changes page.
`✗` entries were found only by diffing real firmware.

### GCS / MAVLink

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `SR0_*` | `MAV1_*` | Rename | ×1 | ✓ |
| `SR1_*` | `MAV2_*` | Rename | ×1 | ✓ |
| `SR2_*` | `MAV3_*` | Rename | ×1 | ✓ |
| `SR3_*` | `MAV4_*` | Rename | ×1 | ✓ |
| `SR4_*`, `SR5_*`, `SR6_*` | — | **Removed** | — | ✗ |
| `SYSID_MYGCS` | `MAV_GCS_SYSID` | Rename | ×1 | ✓ |
| `SYSID_THISMAV` | `MAV_SYSID` | Rename | ×1 | **✗** |
| `TELEM_DELAY` | `MAV_TELEM_DELAY` | Rename | ×1 | ✓ |
| `SYSID_ENFORCE` | `MAV_OPTIONS` bit 0 | Semantic change | — | ✓ |
| `SERIALn_OPTIONS` bit 10 | `MAVn_OPTIONS` bit 1 | Semantic change | — | ✓ |
| `SERIALn_OPTIONS` bit 12 | `MAVn_OPTIONS` bit 2 | Semantic change | — | ✓ |

The `SR*` suffixes are `RAW_SENS`, `EXT_STAT`, `RC_CHAN`, `RAW_CTRL`, `POSITION`,
`EXTRA1`, `EXTRA2`, `EXTRA3`, `PARAMS`, `ADSB`. 4.7 adds `OPTIONS` to each `MAVn_`.

> **`SR4_`–`SR6_` have no 4.7 equivalent.** 4.6 exposed seven static stream-rate groups;
> 4.7 exposes one group per MAVLink channel, and a typical board has four. Renaming
> `SR4_*` to `MAV5_*` produces parameters that do not exist. Delete them.

#### The `MAVn` index is **not** the `SERIALn` index

This is the single easiest thing to get wrong, and nothing warns you when you do.

The rename table above writes both as `n` (`SERIALn_OPTIONS` bit 10 → `MAVn_OPTIONS`
bit 1), which reads as though the numbers match. **They do not.** Per
[MAVLink Advanced Configuration](https://ardupilot.org/copter/docs/common-mavlink-configuration.html):

> "The first serial port to have the protocol uses the `MAV1_` parameters (often the USB
> port on `SERIAL0`), the second port will be `MAV2_`."

Channels are allocated **sequentially over only those serial ports whose `SERIALn_PROTOCOL`
is 1 (MAVLink1) or 2 (MAVLink2)**, in ascending serial order. Non-MAVLink ports (GPS,
RCIN, SmartAudio, ESC telemetry) and disabled ports (`-1`) are skipped entirely and consume
no channel number.

Worked example from `FPVDroneV2`:

| Serial | `SERIALn_PROTOCOL` | Role | Channel |
|---|---|---|---|
| `SERIAL0` | 2 | USB | `MAV1_` |
| `SERIAL1` | 2 | telemetry | `MAV2_` |
| `SERIAL2` | 37 | SmartAudio | *skipped* |
| `SERIAL3` | 5 | GPS | *skipped* |
| `SERIAL4` | 1 | Lidar + optical flow | `MAV3_` |
| `SERIAL5` | −1 | disabled | *skipped* |
| `SERIAL6` | 23 | RCIN | *skipped* |
| `SERIAL7` | −1 | disabled | *skipped* |
| `SERIAL8` | 2 | spare | `MAV4_` |

**How to confirm the mapping on any board** — list the MAVLink-protocol ports in ascending
order and number them from 1. Sanity-check it against the dump: the `MAVn_` groups that
exist should be exactly `MAV1_`…`MAVN_` where `N` is the count of MAVLink ports. If your
config has MAVLink on, say, `SERIAL0`/`SERIAL1`/`SERIAL4`/`SERIAL8` but the dump contains
no `MAV0_` and no `MAV8_`, index-matching is provably impossible.

```sh
# print SERIALn -> MAVn for the current config
i=1; for n in 0 1 2 3 4 5 6 7 8; do
  p=$(grep -E "^SERIAL${n}_PROTOCOL," complete.param | cut -d, -f2 | tr -d '\r')
  case "$p" in 1|2) echo "SERIAL$n -> MAV$i"; i=$((i+1));; esac
done
```

**Symptom of getting it wrong:** none at boot. The prearm error clears as soon as
`SERIALn_OPTIONS` bit 10 is cleared, regardless of which `MAVn_OPTIONS` you set — so a
wrong channel number applies the option to the wrong port and fails silently.

**Prearm message this produces if you migrate the name but not the bit:**

```
PreArm: SERIAL4_OPTIONS bit 10 ('no forward mavlink') must not be set;
        use MAVn_OPTIONS bit 1 instead
```

Fix: clear the bit from `SERIALn_OPTIONS` **and** set the corresponding bit in the correct
`MAVn_OPTIONS` (bit 1 = value `2`, bit 2 = value `4`).

### Attitude control

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `ATC_ACCEL_R_MAX` | `ATC_ACC_R_MAX` | Rename + convert | ÷100 (cdeg/s² → deg/s²) | ✓ |
| `ATC_ACCEL_P_MAX` | `ATC_ACC_P_MAX` | Rename + convert | ÷100 | ✓ |
| `ATC_ACCEL_Y_MAX` | `ATC_ACC_Y_MAX` | Rename + convert | ÷100 | ✓ |
| `ATC_SLEW_YAW` | `ATC_RATE_WPY_MAX` | Rename + convert | ÷100 (cdeg/s → deg/s) | ✓ |
| `ANGLE_MAX` | `ATC_ANGLE_MAX` | Rename + convert | ÷100 (cdeg → deg) | ✓ |

Plane/VTOL equivalents per the docs page (not verified here): `Q_A_ACCEL_{R,P,Y}_MAX` →
`Q_A_ACC_{R,P,Y}_MAX`, `Q_A_SLEW_YAW` → `Q_A_RATE_WPY_MAX`, `ANGLE_MAX` → `Q_A_ANGLE_MAX`.

### Position control

4.7 renames the axis notation: `Z` → `D` (Down), `XY` → `NE` (North/East).

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `PSC_POSZ_P` | `PSC_D_POS_P` | Rename | ×1 | ✓ |
| `PSC_VELZ_{P,I,D,FF,FLTE,FLTD}` | `PSC_D_VEL_*` | Rename | ×1 | ✓ |
| `PSC_VELZ_IMAX` | `PSC_D_VEL_IMAX` | Rename + convert | ÷100 | ✓ |
| `PSC_ACCZ_P` | `PSC_D_ACC_P` | Rename + convert | **÷10** | ✓ |
| `PSC_ACCZ_I` | `PSC_D_ACC_I` | Rename + convert | **÷10** | ✓ |
| `PSC_ACCZ_IMAX` | `PSC_D_ACC_IMAX` | Rename + convert | **÷1000** | ✗ |
| `PSC_ACCZ_{D,FF,FLTT,FLTE,FLTD,SMAX,PDMX,D_FF,NTF,NEF}` | `PSC_D_ACC_*` | Rename | ×1 | ✗ |
| `PSC_POSXY_P` | `PSC_NE_POS_P` | Rename | ×1 | ✓ |
| `PSC_VELXY_{P,I,D,FF,FLTE,FLTD}` | `PSC_NE_VEL_*` | Rename | ×1 | ✓ |
| `PSC_VELXY_IMAX` | `PSC_NE_VEL_IMAX` | Rename + convert | ÷100 | ✓ |
| `PSC_JERK_XY` | `PSC_NE_JERK` | Rename | ×1 | ✓ |
| `PSC_JERK_Z` | `PSC_D_JERK` | Rename | ×1 | ✓ |

> **The `PSC_ACCZ_` gains are ÷10, not ÷100.** The docs page lists the family as a rename
> and gives no factor. Derivation: the controller input changed cm/s² → m/s² (÷100) while
> its output changed from a 0–1000 range to 0–1 (÷1000); gain = output/input, so ÷10.
> Confirmed by AMC's own template formula, which changed from
> `PSC_ACCZ_P = 1.0 × MOT_THST_HOVER` to `PSC_D_ACC_P = 0.1 × MOT_THST_HOVER`
> (and `I` from `2 ×` to `0.2 ×`). `IMAX` is an output-side limit, hence ÷1000.

### Waypoint navigation

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `WPNAV_SPEED` | `WP_SPD` | Rename + convert | ÷100 (cm/s → m/s) | ✓ |
| `WPNAV_SPEED_UP` | `WP_SPD_UP` | Rename + convert | ÷100 | ✓ |
| `WPNAV_SPEED_DN` | `WP_SPD_DN` | Rename + convert | ÷100 | ✓ |
| `WPNAV_ACCEL` | `WP_ACC` | Rename + convert | ÷100 (cm/s² → m/s²) | ✓ |
| `WPNAV_ACCEL_Z` | `WP_ACC_Z` | Rename + convert | ÷100 | ✓ |
| `WPNAV_ACCEL_C` | `WP_ACC_CNR` | Rename + convert | ÷100 | ✓ |
| `WPNAV_RADIUS` | `WP_RADIUS_M` | Rename + convert | ÷100 (cm → m) | ✓ |
| `WPNAV_JERK` | `WP_JERK` | Rename | ×1 | **✗** |
| `WPNAV_RFND_USE` | `WP_RFND_USE` | Rename | ×1 | **✗** |
| `WPNAV_TER_MARGIN` | `WP_TER_MARGIN` | Rename | ×1 | **✗** |

`WP_YAW_BEHAVIOR` and `WP_NAVALT_MIN` already used the `WP_` prefix in 4.6 — unchanged.

### Loiter — entirely undocumented

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `LOIT_ACC_MAX` | `LOIT_ACC_MAX_M` | Rename + convert | ÷100 (cm/s² → m/s²) | **✗** |
| `LOIT_BRK_ACCEL` | `LOIT_BRK_ACC_M` | Rename + convert | ÷100 | **✗** |
| `LOIT_BRK_JERK` | `LOIT_BRK_JRK_M` | Rename + convert | ÷100 | **✗** |
| `LOIT_SPEED` | `LOIT_SPEED_MS` | Rename + convert | ÷100 (cm/s → m/s) | **✗** |

`LOIT_ANG_MAX` and `LOIT_BRK_DELAY` are unchanged. `LOIT_OPTIONS` is new in 4.7.
Note `JERK` → `JRK`: an abbreviation change that defeats prefix-based searching.

### Land mode

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `LAND_SPEED` | `LAND_SPD_MS` | Rename + convert | ÷100 (cm/s → m/s) | ✓ |
| `LAND_SPEED_HIGH` | `LAND_SPD_HIGH_MS` | Rename + convert | ÷100 | ✓ |
| `LAND_ALT_LOW` | `LAND_ALT_LOW_M` | Rename + convert | ÷100 (cm → m) | ✓ |

### RTL mode

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `RTL_ALT` | `RTL_ALT_M` | Rename + convert | ÷100 (cm → m) | ✓ |
| `RTL_SPEED` | `RTL_SPEED_MS` | Rename + convert | ÷100 (cm/s → m/s) | ✓ |
| `RTL_ALT_FINAL` | `RTL_ALT_FINAL_M` | Rename + convert | ÷100 | ✓ |
| `RTL_CLIMB_MIN` | `RTL_CLIMB_MIN_M` | Rename + convert | ÷100 | ✓ |

`RTL_ALT_TYPE`, `RTL_CONE_SLOPE`, `RTL_LOIT_TIME`, `RTL_OPTIONS` are unchanged.

### PosHold mode

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `PHLD_BRAKE_RATE` | `PHLD_BRK_RATE` | Rename | ×1 (already deg/s) | ✓ |
| `PHLD_BRAKE_ANGLE` | `PHLD_BRK_ANGLE` | Rename + convert | ÷100 (cdeg → deg) | ✓ |

> Same family, different treatment. `RATE` was already in deg/s; `ANGLE` was in
> centidegrees. Never assume a factor applies uniformly across a prefix.

### Pilot input

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `PILOT_TKOFF_ALT` | `PILOT_TKO_ALT_M` | Rename + convert | ÷100 (cm → m) | ✓ |
| `PILOT_SPEED_UP` | `PILOT_SPD_UP` | Rename + convert | ÷100 (cm/s → m/s) | ✓ |
| `PILOT_SPEED_DN` | `PILOT_SPD_DN` | Rename + convert | ÷100 | ✓ |
| `PILOT_ACCEL_Z` | `PILOT_ACC_Z` | Rename + convert | ÷100 (cm/s² → m/s²) | ✓ |

`PILOT_THR_BHV`, `PILOT_THR_FILT`, `PILOT_Y_RATE`, `PILOT_Y_EXPO`, `PILOT_Y_RATE_TC`
are unchanged.

### Rangefinder — undocumented, and the suffix moves the *other* way

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `RNGFND1_GNDCLEAR` | `RNGFND1_GNDCLR` | Rename + convert | ÷100 (cm → m) | **✗** |
| `RNGFND1_MAX_CM` | `RNGFND1_MAX` | Rename + convert | ÷100 | **✗** |
| `RNGFND1_MIN_CM` | `RNGFND1_MIN` | Rename + convert | ÷100 | **✗** |

Applies to all instances (`RNGFND2_*`, `RNGFND3_*`, …). Note that most 4.7 renames *add*
a unit suffix (`_M`, `_MS`), but here the `_CM` suffix is *removed* — so no single naming
heuristic finds every rename.

### Circle mode / EKF3 / Arming

| 4.6 | 4.7 | Type | Factor | Doc? |
|---|---|---|---|---|
| `CIRCLE_RADIUS` | `CIRCLE_RADIUS_M` | Rename + convert | ÷100 (cm → m) | ✓ |
| `EK3_MAX_FLOW` | `EK3_FLOW_MAX` | Rename | ×1 | ✓ |
| `ARMING_CHECK` | `ARMING_SKIPCHK` | **Semantic change** | see below | ✓ |

#### `ARMING_CHECK` → `ARMING_SKIPCHK`

The bitmask meaning is **inverted**:

- 4.6 `ARMING_CHECK` — bitmask of checks to **perform**. `1` = bit 0 = "All".
- 4.7 `ARMING_SKIPCHK` — bitmask of checks to **skip**. `0` = skip nothing.

So `ARMING_CHECK,1` → `ARMING_SKIPCHK,0`. Both mean "perform all arming checks".

> Copying the value across unchanged (`ARMING_SKIPCHK,1`) sets the "All" skip bit and
> **silently disables every arming check**. This is the highest-severity trap in the
> whole migration.

For partial bitmasks the mapping is not a simple `1 → 0`: invert the bit selection
against the full check set rather than the numeric value.

### Removed in 4.7

| 4.6 | Status | Doc? |
|---|---|---|
| `AVOID_ANGLE_MAX` | **Removed.** Docs claim `AVOID_ANG_MAX`; no such parameter exists in 4.7.1. | ✓ (incorrectly) |
| `SR4_*`, `SR5_*`, `SR6_*` | **Removed.** 4.7 has one `MAVn_` group per MAVLink channel. | ✗ |

### New in 4.7 (not renames — no action required)

`MAV_GCS_SYSID_HI`, `MAV_OPTIONS`, `MAVn_OPTIONS`, `LOIT_OPTIONS`.

### 4.7 → master (pre-4.8), from the docs page — not verified here

`H_SW_H3_PHANG` → `H_SW_PHANG`, `H_SW2_H3_PHANG` → `H_SW2_PHANG`,
`SIM_ACC_TRIM` → `SIM_BRD_TRIM`.

---

## Known upgrade hazards

### The firmware does not migrate every tuned value

Flashing 4.7 over 4.6 converts most parameters in place, but **not all**. On the
`FPVDroneV2` upgrade, the altitude-controller gains were reset to 4.7 stock defaults
rather than converted:

| Parameter | 4.6 value | Expected after ÷10 | Actually on FC after upgrade |
|---|---|---|---|
| `PSC_ACCZ_P` → `PSC_D_ACC_P` | `0.15273` | `0.015273` | `0.05` (stock default) |
| `PSC_ACCZ_I` → `PSC_D_ACC_I` | `0.30546` | `0.030546` | `0.1` (stock default) |

By contrast `WPNAV_*`, `LOIT_*`, `RTL_*`, `LAND_*`, `PILOT_*`, `RNGFND1_*` and
`ATC_ACCEL_*` were all converted correctly.

**Action after any 4.6 → 4.7 upgrade:** re-derive `PSC_D_ACC_P` = `0.1 × MOT_THST_HOVER`
and `PSC_D_ACC_I` = `0.2 × MOT_THST_HOVER` from the *current* learned hover throttle, and
re-upload. Leaving stock defaults on a low-hover-throttle vehicle leaves the altitude
controller several times too aggressive — the usual cause of altitude oscillation in
AltHold and Loiter.

### `MOT_THST_HOVER` is often re-learned

The upgrade may reset hover learning. Check `MOT_THST_HOVER` before recomputing any
gain derived from it.

### Comments and documentation go stale silently

Inline comments and wiki tables that state units (`Value is in centimeters`,
`speed in cm/s`) or embed derived numbers (`Set to 100 to climb to 1m`) are not
touched by any tooling. Rewrite them with the values. Likewise any formula that
embeds a unit-dependent coefficient — e.g. a `PILOT_Y_RATE` heuristic of
`0.005 × ATC_ACCEL_Y_MAX` becomes `0.5 × ATC_ACC_Y_MAX`.

### Comments may cross-reference renamed parameters

`# ... if this is zero then WPNAV_SPEED_DN is used` needs updating too. Search comment
text, not just line starts.

---

## Machine-readable mapping

`OLD,NEW,FACTOR` — `FACTOR` is the multiplier to apply to the 4.6 value.
`REMOVED` means delete the line. `SEMANTIC` means the value needs reasoning, not scaling.

```csv
SR0_,MAV1_,1
SR1_,MAV2_,1
SR2_,MAV3_,1
SR3_,MAV4_,1
SR4_,REMOVED,
SR5_,REMOVED,
SR6_,REMOVED,
SYSID_MYGCS,MAV_GCS_SYSID,1
SYSID_THISMAV,MAV_SYSID,1
TELEM_DELAY,MAV_TELEM_DELAY,1
SYSID_ENFORCE,MAV_OPTIONS,SEMANTIC
ATC_ACCEL_R_MAX,ATC_ACC_R_MAX,0.01
ATC_ACCEL_P_MAX,ATC_ACC_P_MAX,0.01
ATC_ACCEL_Y_MAX,ATC_ACC_Y_MAX,0.01
ATC_SLEW_YAW,ATC_RATE_WPY_MAX,0.01
ANGLE_MAX,ATC_ANGLE_MAX,0.01
PSC_POSZ_P,PSC_D_POS_P,1
PSC_VELZ_P,PSC_D_VEL_P,1
PSC_VELZ_I,PSC_D_VEL_I,1
PSC_VELZ_D,PSC_D_VEL_D,1
PSC_VELZ_FF,PSC_D_VEL_FF,1
PSC_VELZ_FLTE,PSC_D_VEL_FLTE,1
PSC_VELZ_FLTD,PSC_D_VEL_FLTD,1
PSC_VELZ_IMAX,PSC_D_VEL_IMAX,0.01
PSC_ACCZ_P,PSC_D_ACC_P,0.1
PSC_ACCZ_I,PSC_D_ACC_I,0.1
PSC_ACCZ_IMAX,PSC_D_ACC_IMAX,0.001
PSC_ACCZ_D,PSC_D_ACC_D,1
PSC_ACCZ_FF,PSC_D_ACC_FF,1
PSC_ACCZ_FLTT,PSC_D_ACC_FLTT,1
PSC_ACCZ_FLTE,PSC_D_ACC_FLTE,1
PSC_ACCZ_FLTD,PSC_D_ACC_FLTD,1
PSC_ACCZ_SMAX,PSC_D_ACC_SMAX,1
PSC_ACCZ_PDMX,PSC_D_ACC_PDMX,1
PSC_ACCZ_D_FF,PSC_D_ACC_D_FF,1
PSC_ACCZ_NTF,PSC_D_ACC_NTF,1
PSC_ACCZ_NEF,PSC_D_ACC_NEF,1
PSC_POSXY_P,PSC_NE_POS_P,1
PSC_VELXY_P,PSC_NE_VEL_P,1
PSC_VELXY_I,PSC_NE_VEL_I,1
PSC_VELXY_D,PSC_NE_VEL_D,1
PSC_VELXY_FF,PSC_NE_VEL_FF,1
PSC_VELXY_FLTE,PSC_NE_VEL_FLTE,1
PSC_VELXY_FLTD,PSC_NE_VEL_FLTD,1
PSC_VELXY_IMAX,PSC_NE_VEL_IMAX,0.01
PSC_JERK_XY,PSC_NE_JERK,1
PSC_JERK_Z,PSC_D_JERK,1
WPNAV_SPEED,WP_SPD,0.01
WPNAV_SPEED_UP,WP_SPD_UP,0.01
WPNAV_SPEED_DN,WP_SPD_DN,0.01
WPNAV_ACCEL,WP_ACC,0.01
WPNAV_ACCEL_Z,WP_ACC_Z,0.01
WPNAV_ACCEL_C,WP_ACC_CNR,0.01
WPNAV_RADIUS,WP_RADIUS_M,0.01
WPNAV_JERK,WP_JERK,1
WPNAV_RFND_USE,WP_RFND_USE,1
WPNAV_TER_MARGIN,WP_TER_MARGIN,1
LOIT_ACC_MAX,LOIT_ACC_MAX_M,0.01
LOIT_BRK_ACCEL,LOIT_BRK_ACC_M,0.01
LOIT_BRK_JERK,LOIT_BRK_JRK_M,0.01
LOIT_SPEED,LOIT_SPEED_MS,0.01
LAND_SPEED,LAND_SPD_MS,0.01
LAND_SPEED_HIGH,LAND_SPD_HIGH_MS,0.01
LAND_ALT_LOW,LAND_ALT_LOW_M,0.01
RTL_ALT,RTL_ALT_M,0.01
RTL_SPEED,RTL_SPEED_MS,0.01
RTL_ALT_FINAL,RTL_ALT_FINAL_M,0.01
RTL_CLIMB_MIN,RTL_CLIMB_MIN_M,0.01
PHLD_BRAKE_RATE,PHLD_BRK_RATE,1
PHLD_BRAKE_ANGLE,PHLD_BRK_ANGLE,0.01
PILOT_TKOFF_ALT,PILOT_TKO_ALT_M,0.01
PILOT_SPEED_UP,PILOT_SPD_UP,0.01
PILOT_SPEED_DN,PILOT_SPD_DN,0.01
PILOT_ACCEL_Z,PILOT_ACC_Z,0.01
RNGFND1_GNDCLEAR,RNGFND1_GNDCLR,0.01
RNGFND1_MAX_CM,RNGFND1_MAX,0.01
RNGFND1_MIN_CM,RNGFND1_MIN,0.01
CIRCLE_RADIUS,CIRCLE_RADIUS_M,0.01
EK3_MAX_FLOW,EK3_FLOW_MAX,1
ARMING_CHECK,ARMING_SKIPCHK,SEMANTIC
AVOID_ANGLE_MAX,REMOVED,
SERIALn_OPTIONS_bit10,MAVn_OPTIONS_bit1,SEMANTIC
SERIALn_OPTIONS_bit12,MAVn_OPTIONS_bit2,SEMANTIC
```

---

## Applying this to another project

1. Back up the parameter files (or commit first).
2. Obtain a 4.7 dump for the target board; build the namespace file (`fc47.txt`).
3. Apply the mapping above, scaling values by `FACTOR`. Handle `SEMANTIC` and `REMOVED`
   entries manually.
4. Scan `SERIALn_OPTIONS` for bits 10 and 12 and move them to the correct
   `MAVn_OPTIONS`. Work out `n` from the MAVLink-port ordering, not the serial number.
5. Rewrite inline comments that state units, embed derived numbers, or name a renamed
   parameter.
6. Re-run the namespace diff. Anything still unmatched is either a rename this document
   misses (report it) or a feature-disabled / Lua-script parameter.
7. Round converted values to **6 decimal places** — this matches what ArduPilot and AMC
   write back, and avoids spurious diffs on the next dump.
8. If the config lives in AMC, note that `.param` files are sorted with `_` ranking
   *below* every other character (`ATC_ANG_LIM_TC` precedes `ATC_ANGLE_BOOST`). Re-sort
   after renaming or the files will not round-trip cleanly.
9. Re-upload the affected files to the flight controller — converting the files on disk
   does not change what the aircraft is flying.

---

*Verified against ArduPilot Copter 4.6.3 → 4.7.1 on a MicoAir743v2, September 2026.*

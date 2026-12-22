# LineageOS 23.2 with VoLTE for Galaxy M21 (SM-M215F)

Unofficial LineageOS 23.2 build for the Samsung Galaxy M21 (`m21`, Exynos 9611)
with working VoLTE, using the open-source IMS stack by krazey (ImsStack,
ImsMedia, CarrierSettings) instead of Samsung's proprietary IMS.

Tested on Vodafone RO (MCC/MNC 226-01), stock firmware base M215FXXS3CWK1.

> 🛑 **Builds up to 20261215 silently drop emergency alerts** (RO-Alert, cell
> broadcast). Update to the latest build. No real alert has confirmed the fix yet, so do
> not rely on this ROM for alerts.

## Status

| Feature | State |
|---|---|
| IMS registration (VoLTE) | works |
| Calls over IMS, outgoing and incoming (AMR-WB) | work |
| Emergency alerts (RO-Alert, cell broadcast) | **broken up to 20261215**; fixed in 20261216, not yet confirmed by a real alert |
| Two active SIMs | calls work on both since 20261217; call tuning with two SIMs fixed in 20261222, not tested (see below) |
| SMS over IMS, send and receive | works |
| VoWiFi (Wi-Fi calling) | works |
| Call audio on earpiece and loudspeaker | Samsung's own call tuning since 20261217-2 (see below); earlier builds distort the voice at high volume |
| VoLTE stays on 4G with 2G allowed | works since 20261215 through ImsModemBridge (see below); calls of 2 to 3 minutes measured, longer use not yet |
| Moving from 4G to 2G during a call (SRVCC) | new in 20261215, **not seen on an M21 yet**: testers wanted |
| USSD codes | work; the phone goes to 2G for the code and comes back by itself |
| Touch haptics | fixed (were too weak) |
| NFC | starts in about 2 s since 20261217 (see below); cards are detected, payments not tested |
| Wi-Fi | works; a crash of the Wi-Fi service during large transfers on the local network is fixed in 20261220 (see below) |
| Offline charging | works, shows battery percentage |
| Screen brightness | manual only: the M21 has no light sensor (stock estimated light with the camera) |
| GPS | works outdoors (first fix ~1 min, no A-GPS); weak indoors, same as stock |
| Main camera | 12 MP (4000x3000, HAL3 LIMITED); 48 MP mode not available |

### Emergency alerts (since 20261216)

The Samsung RIL puts a 4 byte header before every page of an alert. Android did
not know it and dropped the message (`Unsupported message type 88` in the log).
Two real RO-Alert messages were lost this way on this phone on 2026-12-15. The
header is now removed. The same change decoded a made-up alert correctly on a
Galaxy S21; the M21 logged the same errors and its RIL has the same code. Details are in
[emergency-alerts.md](https://github.com/selvent12/s21-lineage24/blob/main/docs/emergency-alerts.md).

### ImsModemBridge (since 20261215)

The Samsung RIL on this device has no `IRadioIms`, so the modem was never told
that IMS is registered or that a VoLTE call is running. It then thought LTE had
no voice service and dropped to 2G, even mid-call, and the call went silent.

ImsModemBridge, ported from the
[Galaxy S21 build](https://github.com/selvent12/s21-lineage24), tells the modem
through Samsung's own radio interface about the IMS registration and the
running calls. The modem can then keep VoLTE on LTE and is expected to hand a
call over to 2G when LTE gets too weak. The handover works on the S21; on the
M21 it has not been seen yet. The protocol is described in
[modem-protocol.md](https://github.com/selvent12/s21-lineage24/blob/main/docs/modem-protocol.md).
Check it with `adb logcat -s ImsModemBridge`.

### ImsLteGuard (now off by default)

Builds up to 20261110 worked around the problem with ImsLteGuard, a small app
that disallowed 2G while IMS voice was registered over LTE. With the bridge it
should no longer be needed, and it would prevent the handover to 2G, so it is
off. On the first start after an update it also removes the 2G block left by
the older builds.

If your calls go silent or drop to 2G, please send a log first, then turn it
back on:

```bash
adb shell settings put global ims_lte_guard 1   # 0 turns it off again
adb reboot
```

When it is on, it allows 2G again if LTE is lost for 10 s, if IMS stays
unregistered for 20 s, on every start, for USSD codes and as soon as an
emergency call is dialed. It will be removed once the handover is confirmed.

### Two SIMs (since 20261217)

With two SIMs, slot 2 could register with the network while Android was never
told. Calls from that SIM then went over 2G. The cause is a race when the IMS
service of a slot restarts quickly. On 20261217 both SIMs registered over Wi-Fi
and over 4G, and calls worked on both. The race itself was not caught again in
the tests, so please report a SIM that stays without VoLTE.

**Call tuning with two SIMs (20261222):** the audio HAL has one setting for the
band (narrowband or wideband) for both SIMs. A call ringing on one SIM during a
conversation on the other set the band of the ringing call, and the band was not
set back when that call ended. The band now comes from the active call on either
SIM, and from a ringing call only when no call is active. Checked in a code
review, **not tested on a phone**.

### NFC (since 20261217)

Earlier builds rewrote the firmware of the NFC chip at every NFC start. The start
then often hung for 90 seconds and the NFC service was restarted, up to 4 times
per boot. The HAL now gets the answer of the chip that it needs to see the right
firmware version.

### Wi-Fi (since 20261220)

The Wi-Fi service (`android.hardware.wifi-service`) could crash during large
transfers to another device on the same network. The phone then opens a direct
link to that device (TDLS), and the Wi-Fi HAL read the statistics of the second
link wrong: the HAL of LineageOS reads each peer of the Samsung driver as 20
bytes, but the driver sends 28. The service then copied up to 2 MB and crashed.
It also read every radio statistic 8 bytes off, so the radio on time was always
0. The HAL now reads the driver's layout and checks the length of every part.
In a test with two direct links during a transfer the service did not crash.

### Kernel security (since 20261222)

The kernel is Linux 4.14 (`4.14.364-openela`). The OpenELA project, which kept
4.14 alive after its end of life, has published nothing since March 2026. We
compared the main kernel CVEs of 2026 and those used in attacks on Android with
the source and the options of the kernel we build:

| | CVE |
|---|---|
| Fixed in 20261222 | CVE-2026-43499 "GhostLock" (PI futexes: any app could take over the phone; upstream `3bfdc63936dd` with its follow-up `40a25d59e85b`), CVE-2025-38352 (CPU timers, used in attacks on Android; upstream `f90fff1e152d`) |
| Already fixed | CVE-2024-53104 (USB cameras, not built), CVE-2024-50302 (HID), CVE-2024-53150 and CVE-2024-53197 (USB sound), CVE-2024-36971 (network routes) |
| Open | CVE-2026-99288 "NoisyTCP": someone on the network can make the phone restart |
| Not reachable | Copy Fail, Dirty Wrap, Fragnesia, Bad Epoll, nf_tables bugs: the parts they need are not built (crypto sockets, kernel TLS, user namespaces, nf_tables), or came with later kernels; 4.14 has no io_uring |
| Not checked | Dirty Frag (IPsec), the GPU (Mali) and Samsung drivers, and all other CVEs of 4.14 |

### Not tested

These have **not** been tested on this build. Do not rely on them without
checking yourself:

- **Emergency calls (112).** No real emergency call was made (test calls to 112
  are not allowed).
- Moving from 4G to 2G during a call, in an area with weak LTE.
- A real emergency alert.
- **20261222 was not tested at all**: it was installed on one M21 over 20261220
  and started, with SELinux enforcing, VoLTE (Wi-Fi calling) registered and
  Wi-Fi working; no call was made. 20261220 was tested with a large transfer on
  the local network. On 20261217-2 only two incoming HD calls over Wi-Fi were
  checked. Outgoing calls, 4G and 2G calls and two SIMs were tested on 20261217,
  SMS on earlier builds, USSD last on 20261215.
- A 2G call right after an HD call, calls in apps such as WhatsApp.
- Calls on both SIMs at the same time, NFC payments.
- Calls through a Bluetooth headset.
- A clean install of 20261222 (it was installed over an earlier build).
- Operators other than Vodafone RO (Orange, Digi, ...).
- Roaming.
- Microphone gain (3 dB): judged only by ear at the far end, not measured.

### USSD

Android sends USSD over the circuit-switched network, so the phone leaves LTE
for the code. Measured on 20261215 (Vodafone RO, `*100#`): first answer after
5.5 s, menus answered in 2 to 3 s, and VoLTE was registered again about 5 s
after the last menu. VoLTE is unavailable while a menu is open.

USSD over IMS was tested too, but Vodafone RO rejects it (`Unallocated number`,
then `480`).

### GPS

The M21's GPS receiver is weak indoors on stock firmware too. Compared at the
same spot, phone held out of a window:

| | Stock (CWK1) | This build |
|---|---|---|
| Time to first fix | 141 s | 54 s |
| Top-4 avg C/N0 | 34.8 dB-Hz | 40.0 dB-Hz |

A-GPS (SUPL) fails with `Cert NOT verified` on both, so the first fix takes
about a minute instead of seconds.

### Call audio

ImsMedia runs call audio on the application processor. Up to build 20261217
Samsung's voice processing (DiamondVoice) was off, because its tuning file was
missing, and plain digital gain replaced it: 6 dB for the earpiece and the
loudspeaker, 9 dB for the microphone. At full volume the voice was distorted on
the earpiece, and the other side could hear a clipped voice.

Since 20261217-2:

- `APDV_Params.bin` and `libsamsungDiamondVoice.so` come from the stock firmware
  of the M21. The library used before is from a Galaxy A51 and needs another
  format of the tuning file.
- ImsModemBridge tells the audio HAL about IMS calls and the bandwidth of the
  codec. The HAL then uses the tuning for operator calls (`VOWIFI_NB`/`VOWIFI_WB`)
  instead of the quieter one for VoIP apps. The same method is used on the
  [Galaxy S21](https://github.com/selvent12/s21-lineage24/blob/main/docs/call-volume.md).
- The digital gain is 3 dB in both directions, chosen by ear.
- When the loudspeaker is turned on or off, the voice goes on at once. Before, it
  was played up to half a second late for about 20 seconds.

Calls in apps such as WhatsApp now use Samsung's tuning for VoIP apps. This is
not tested.

Since 20261216-2 the jitter buffer adapts to connections that stop and start, and
to sudden changes of the delay. Before, the phone could drop much of the voice, or
all of it for about 2 seconds, although the network lost nothing. In a test call
with such a connection it dropped 64 of 4731 frames, about 40 of them in the first
seconds. Lost frames in
HD calls are now hidden instead of leaving a hard gap. Since 20261217 the buffer
also keeps to its maximum size: before, the delay could stay too long. At the end of each call
the log has a line `[Stop] concealed frames[..], underruns[..]`.

## What changed versus upstream

All changes are on branch `volte` of these forks, or `volte-202612` where the
link says so (rebased on the December sources; the old `volte` branch there
belongs to the builds up to 20261110):

- [android_device_samsung_universal9611-common](https://github.com/selvent12/android_device_samsung_universal9611-common/commits/volte)
  - IMS integration: switch to ImsStack, telephony config and audio policy
    (cherry-picked from betelqeyza)
  - CarrierSettings as standalone package, as the ImsStack README describes
  - Removed an invisible U+200E character from a directory name
  - sepolicy: defined the missing `proc_irq` type
  - Default ImsMedia call gain (`persist.radio.imsmedia.{rx,tx}_gain_db`, 3/3 dB)
  - ImsModemBridge: tell the modem about the IMS registration and calls, and the
    audio HAL about the calls; keep the band of the active call with two SIMs
  - ImsLteGuard: keep VoLTE on LTE, fall back to 2G where needed (off by default)
  - 8 call volume steps, as on stock
  - tinymix on userdebug builds
- [android_vendor_samsung_universal9611-common](https://github.com/selvent12/android_vendor_samsung_universal9611-common/commits/volte)
  - `libsec-ril.so` without the SMSC nulling patch. With that patch,
    `GET_SMSC_ADDRESS` returns an empty string and SMS over IMS fails.
  - `libsamsungDiamondVoice.so` from the M21 firmware M215FXXS3CWK1
- [android_device_samsung_m21](https://github.com/selvent12/android_device_samsung_m21/commits/volte)
  and [android_vendor_samsung_m21](https://github.com/selvent12/android_vendor_samsung_m21/commits/volte)
  - Import the `hardware/samsung` Soong namespace (libteecl)
  - `APDV_Params.bin`, the tuning of the voice processing, from M215FXXS3CWK1
  - m21: earpiece gain for VoIP/IMS calls at CP-call level
  - m21: pass the answer of the NFC chip to the HAL, so it doesn't write the
    firmware again at every start
  - m21: device overlays now override the common ones. Five m21 values were
    silently shadowed: automatic brightness (shown but useless without a light
    sensor), minimum and doze brightness, and the rounded corner radii
- [android_hardware_samsung_slsi_scsc_wifibt_wifi_hal](https://github.com/selvent12/android_hardware_samsung_slsi_scsc_wifibt_wifi_hal/commits/volte)
  - Read the link layer statistics of the driver with the right layout (crash
    of the Wi-Fi service during large transfers)
- [android_hardware_samsung](https://github.com/selvent12/android_hardware_samsung/commits/volte-202612)
  - Radio AIDL: the arguments of `setImsCallList`
  - Vibrator: don't shorten short pulses on ERM motors (weak touch haptics)
- [android_frameworks_opt_telephony](https://github.com/selvent12/android_frameworks_opt_telephony/commits/volte-202612)
  - Ask the modem for the current calls after a handover to 2G
  - Remove the Samsung header from cell broadcast messages, with tests
  - Announce circuit-switched USSD requests to ImsLteGuard and wait for 2G
- [android_packages_services_Telecomm](https://github.com/selvent12/android_packages_services_Telecomm/commits/volte-202612)
  - Drop a stale audio route message
- [ImsStack](https://github.com/selvent12/ImsStack/commits/volte)
  - Ask for one audio frame per packet by default
  - Fix the lost registration state after a quick service restart (two SIMs)
  - (A temporary privapp entry for ImsLteGuard was added and reverted)
- [ImsMedia](https://github.com/selvent12/ImsMedia/commits/volte)
  - Optional per-direction digital gain for call audio, set through
    `persist.radio.imsmedia.rx_gain_db` / `tx_gain_db` (0 to 24 dB)
  - Stop the playback before the microphone at the end of a call, let the
    jitter buffer hold a 240 ms packet, keep the player when a stream starts slowly
  - Adapt the delay to the connection instead of dropping the voice, hide lost frames,
    keep the jitter buffer within its limits
  - Skip the voice that piled up while the output device changed
  - Limits for unusual network data in the jitter buffer and the voice decoder
- [android_kernel_samsung_universal9611](https://github.com/selvent12/android_kernel_samsung_universal9611/commits/volte)
  (copy of the Exynos9611Development kernel)
  - Fixes for CVE-2026-43499 (GhostLock) and CVE-2025-38352, from upstream Linux

## Build

```bash
mkdir lineage && cd lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
mkdir -p .repo/local_manifests
curl -L -o .repo/local_manifests/m21-volte.xml \
  https://raw.githubusercontent.com/selvent12/m21-lineage-volte/main/m21-volte.xml
repo sync -c --no-clone-bundle --no-tags
source build/envsetup.sh
lunch lineage_m21-bp4a-userdebug
m bacon
```

The output is `out/target/product/m21/lineage-23.2-*-UNOFFICIAL-m21.zip`.

### Reproducible build (pinned)

`m21-volte.xml` follows the branches, so it changes over time. To rebuild
exactly `lineage-23.2-20261222`, use the full manifest, which fixes every
project of the tree to a commit SHA:

```bash
repo init -u https://github.com/selvent12/m21-lineage-volte.git \
  -m m21-full-20261222.xml --git-lfs
repo sync -c --no-clone-bundle --no-tags
```

`m21-volte-pinned.xml` fixes only the device-side projects; the rest then comes
from the current `lineage-23.2` branch. The manifests of older builds are in
this repository's history.

## Install

1. **Back up EFS first** (`efs`, `sec_efs`, `cpefs`, `persistent`), for
   example with `dd` from a recovery with adb root. If you lose these
   partitions, you lose IMEI and modem calibration.
2. Unlock the bootloader. This wipes the phone.
3. Flash `recovery.img` (Odin or heimdall), then `vbmeta.img`.
4. In recovery: Factory reset → Format data, then
   `adb sideload lineage-23.2-*-UNOFFICIAL-m21.zip`.

## Tuning call volume without rebuilding

ImsMedia reads the gains when a call's audio starts:

```bash
adb shell setprop persist.radio.imsmedia.rx_gain_db 3   # what you hear (default 3; 6 distorts)
adb shell setprop persist.radio.imsmedia.tx_gain_db 3   # what the other side hears (default 3)
```

## Credits

- [Exynos9611Development](https://github.com/Exynos9611Development) for the device, vendor and kernel trees
- [krazey](https://github.com/krazey) for ImsStack, ImsMedia and CarrierSettings
- betelqeyza for the ImsStack device integration
- [Macktherealonereally/galaxy-s21-exynos-lineageos-fixes](https://github.com/Macktherealonereally/galaxy-s21-exynos-lineageos-fixes) as a reference for VoLTE on Exynos

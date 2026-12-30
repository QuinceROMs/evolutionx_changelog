Evolution X - device tree changelog
===================================

2026.12.29
----------
- USB: devices powered by the phone work again, such as USB-C headphones and flash drives - the port kept cutting their power as soon as they were plugged in
- USB: raised the output current limit from 1 A to 1.5 A, as on 4.14
- kernel: the USB controller is switched off when no cable is connected - this lowers power use while the phone is awake, by about 0.12 W with the screen on
- kernel: moving the alert slider back and forth soon after boot no longer restarts the phone into fastboot
- kernel: after a crash the phone restarts normally instead of waiting in fastboot, as on 4.14
- camera: the camera and flashlight no longer stop working when the phone goes to sleep while the camera is in use - the front camera could stay unavailable until a restart
- calls: the microphone no longer goes silent after switching a call to the speaker
- charging: the status no longer flips between charging and not charging when the battery is almost full
- fingerprint: unlocking works again while Extra dim is on
- camera: fixed a crash after taking a photo of a dark scene with bright spots
- calls: fixed a sound service crash when a call started right after "Hey Google"
- calls: the volume of calls in messaging apps is set by the audio DSP again, as on 4.14 - this stops two errors logged every 20 ms during such calls
- audio: the digital loopback meant for wireless display sound passes audio now - not tested with a TV yet
- kernel: fixed a crash when the wake word stream of the audio DSP was opened
- updated Umbra to v0.99.38.


2026.12.27
----------
- kernel: the phone reaches its deepest sleep state again with the screen off - the modem crash fix in the second build of 2026.12.24 kept it from doing so, which could drain the battery faster
- kernel: the power rails of the Wi-Fi and Bluetooth chip run in low power mode, as on 4.14
- charging: a charger or computer connected while the phone is asleep is detected right away - previously it could stay unnoticed until the cable was plugged in again
- charging: fixed the charging current jumping between 3 A and 0.5 A every few seconds with long cables and USB ports
- charging: fixed a cable that was sometimes not detected when it was plugged back in quickly
- audio: fixed robotic sound on the low-latency path used by games
- audio: fixed memory errors in the primary audio HAL
- sensors: the proximity sensor no longer goes silent until the sensor service restarts
- display: adaptive brightness reacts right away when the screen turns on in a brighter place, and reaches full brightness within 2 seconds
- touchscreen: replaced the generic driver of the S3706 controller (OnePlus 7 and 7T) with one based on the OnePlus 4.14 driver, because the fix for aftermarket screens in the previous build was not enough - please report if yours still does not respond to touch
- hardware/oplus: added the framework methods that OHealth and other OnePlus and OPPO apps expect - OHealth no longer crashes on start, and scrolling works in apps built with the OPPO interface library.


2026.12.24
----------
- kernel: moved from Qualcomm's Linux 4.14 to Linux 7.3.11 - based on Neptune by 0wnerDied, with the OnePlus drivers and features of our 4.14 kernel ported to it
  - camera: ported the Qualcomm Spectra camera stack, so OnePlus Camera keeps working with its original HAL
  - display: ported the hardware color blocks and the display rotator - HDR10 video and landscape playback stay off the GPU, as on 4.14
  - audio: ported call calibration, Bluetooth calls, ultrasonic proximity sensing and "Hey Google" detection on the voice DSP
  - charging: ported Dash Charge with the current and temperature limits of the 4.14 kernel, and Warp Charge for the 7T series
  - memory: enabled multi-gen LRU, which chooses better which pages to free when memory runs low
  - security: carried over the GrapheneOS hardening and the Baseband-guard LSM, and turned on more kernel hardening options
  - carried over KernelSU Next v3.4.2, SuSFS v2.4.0, the GPU overclock and the 6 GB zram
- adapted init, power hints and sepolicy to the 7.3 kernel
- the kernel log now survives a hang - hold the power key until the phone restarts, then run `adb exec-out cat /sys/fs/pstore/dmesg-ramoops-0 > log.txt` before restarting again (no root needed)
- updated Umbra to v0.99.35
- Bluetooth audio: rebuilt the A2DP offload libraries for Android 17 - they use its Bluetooth audio interface directly, recover from failed encoder setup and handle late replies and disconnects
- Bluetooth audio: SBC can now use 48 kHz and Dual Channel with receivers that support them
- audio: moved the primary audio HAL to /vendor/lib/hw, where the volume listener effect looks for it
- audio: removed policy and platform entries the HAL does not recognize
- SoundTrigger: a voice DSP that fails to start no longer blocks loading the hotword model until the audio HAL restarts
- SoundTrigger: hotword capture has its own audio policy settings and also works with Bluetooth A2DP offload turned off
- video recording: sound is now recorded at 192 kbps instead of 156 kbps in 720p, 4K and front camera videos, the same as in rear 1080p
- OnePlus Camera: its background services start after the first unlock instead of failing before it, and no longer open an unused JPEG channel
- added the missing touchscreen and charger firmware for the 7T (project 19863) and 7T Pro 5G (project 19861)
- fixed in the second build of the day:
  - modem: fixed restarts caused by a modem crash when the phone goes to sleep
  - charging: fixed slow charging with Dash chargers and the wrong charging current shown on screen
  - display: fixed red and blue being swapped for a moment when switching between apps
  - display: removed the flash of full brightness when the screen turns on and when unlocking with a fingerprint
  - display: adaptive brightness no longer goes down to the minimum in a dim room and changes more smoothly
  - touchscreen: added support for aftermarket OnePlus 7 screens with a copy of the S3706 touch controller, which did not respond to touch - please report if yours still does not
  - vibration: made all vibrations stronger by driving the motor at its resonant frequency
  - flashlight: the brightness control works again
  - screen recording: fixed empty recordings
  - performance: CPU and memory clocks are raised again on touch and app launch, as on 4.14.


2026.12.18
----------
- updated Umbra to v0.99.15 and allowed the adaptive equalizer to detect track changes through Android media sessions
- audio HAL: moved from HIDL 6.0 to Core 7.1 and Effects 7.0, keeping the reconstructed OnePlus primary HAL and audio service on ARM32
  - fixed false PCM underrun reports in the Qualcomm playback code and a race that could free a SoundTrigger session while the audio HAL was still reading from it
  - fixed OnePlus speaker routing after voice chat and corrected left/right channel order at 270° on the low-latency speaker path
  - reduced the real-time playback buffer from 512 to 16 ms to limit queued audio when toggling the microphone in games
- SoundTrigger: replaced HIDL 2.0 with AIDL V4 and ported the OnePlus changes reconstructed from OxygenOS 12.1 H.41 to the newer Qualcomm code in LineageOS 24.0
  - fixed lost hotword detections in the Qualcomm GCS backend and stopped buffered capture before restarting recognition
  - fixed automatic DSP selection in the OnePlus playback and charging policy so models tied to one DSP no longer block other models from switching
- sensors: ported the reconstructed OnePlus H.41 sensor extensions to Qualcomm's newer SSC base for Android 17, including both ARM64 sub-HALs and seven companion libraries
  - fixed direct channel cleanup after a sensor DSP reset in the Qualcomm HAL and rejected incomplete accelerometer, gyroscope and magnetometer samples
  - fixed lost or out-of-order OnePlus proximity events when the screen or audio route changes, kept the previous source active until its replacement starts and fixed wake lock retries
- audio: corrected microphone, USB capture and earpiece mixer settings and removed unsupported A2DP input and Dolby call listener entries
- started the sensor RPC service with the other HALs and fixed false errors when closing audio and sensor DSP modules
- Wi-Fi Display: removed an invalid native library requirement from WfdService
- hardware/oplus: synced shared sensor plugins, accessory support and translations with LineageOS
- kernel: handled missing coordinates on the first tap after resume, which could prevent double tap to wake on the OnePlus 7
- kernel: corrected audio proxy and loopback routing, waited for DSP confirmation of channel mixer changes and skipped speaker calibration during ultrasonic proximity sensing
- kernel: fixed UFS resume handling when the controller is still asleep and handled unavailable battery charge termination current
- kernel: backported FUSE-BPF and enabled BTF for Android tracing, including DMA-BUF, GPU activity and memory accounting
- kernel: backported fixes for eight networking CVEs
  - TCP: fixed queue cleanup after a failed listen() and bounded retransmission timers (CVE-2026-146043, CVE-2026-146219, CVE-2026-146220)
  - IPsec: fixed policy matching for IPv6 atomic fragments and state handling during migration and rollback (CVE-2026-146029, CVE-2026-146151, CVE-2026-146152)
  - sockets: enforced filter locks when detaching reuseport BPF programs and fixed lock initialization in cloned sockets (CVE-2026-146204, CVE-2026-146208)
- kernel: stopped counting idle time toward the mobile data transmit timeout.


2026.12.14
----------
- updated Umbra to v0.99.10
- audio: fixed HAL crashes during phone call routing and ultrasound startup, restoring call audio and proximity detection
- audio: bounds checked ultrasound calibration and monitoring buffers
- enabled kernel messages in logd for bug reports
- kernel: ultrasound DSP requests share the AFE transaction lock and clear stale error status before sending
- kernel: speaker amplifier calibration sends the actual payload length and reports DSP errors instead of always returning success.


2026.12.13
----------
- updated Umbra to v0.99.8-spr10
- guacamoleb: replaced the stock primary audio HAL with a build from reconstructed OnePlus sources ported to the current LineageOS audio base, keeping the OnePlus audio and ultrasound features
- audio: fixed karaoke stream tracking and cleanup, USB route updates, ultrasound error handling, car-call muting and scene matching in the OnePlus extensions
- audio: speaker channel orientation is reapplied after call routing changes, so left and right do not stay reversed after voice chat in a game
- Bluetooth audio: a ready Android A2DP session is used without first waiting for the QTI service
- kernel: backported more applicable CVE fixes from 2019–2026 - ext4, f2fs, exFAT, USB audio and HID, networking, binder, KGSL, Wi-Fi, memory management and locking
- kernel: added the Kryo 485 TLBI workaround and extended BHB mitigation to classic BPF JIT programs
- kernel: fixed locking around ashmem size, protection and mapping changes
- kernel: lost storage runtime-resume requests are retried, including pending UFS I/O after system resume - lost requests could leave the storage queue suspended with I/O blocked, a likely cause of the black-screen hangs
- kernel: a rejected speaker channel swap on one DSP path no longer prevents it from being applied to the remaining paths
- kernel: backported fixes for timer interrupt starvation, timekeeping, GLINK, filesystem handling, routing, WireGuard, DMA fences and copy-on-write TLB invalidation
- kernel: tightened USB audio descriptor and mixer validation, and fixed NCM tethering packet parsing and TX timer restart
- kernel (KernelSU builds): updated KernelSU Next with the upstream policy permission fix - changing SELinux policy now requires load_policy permission instead of only root uid
- kernel (KernelSU builds): updated SuSFS path filtering so isolated app processes cannot see hidden paths.


2026.12.06
----------
- updated Umbra to v0.99.1
- synced with LineageOS - the sensors HAL is now sensors.udfps, and the fallback calibration of the pop-up camera hall sensor is fixed
- kernel: fixed 11 more CVEs - BPF, ext4, networking (UDP, IGMP, netfilter, routing, zerocopy), AIO, POSIX CPU timers, the OSQ lock and the USB MIDI gadget
- kernel: 5 security fixes from Qualcomm's msm-4.14 branch for the GPU driver (KGSL) and QRTR
- kernel: dropped the Pixel UFS power tweaks (hibern8, clock gating and scaling, UniPro mode, PHY power tracking) - UFS power management follows the Qualcomm driver again.


2026.12.03
----------
- updated Umbra to v0.98.27
- thermal: the Pixel thermal HAL sets trip points on 20 thermal zones and is woken when one is crossed, instead of polling them every 2 s
- the pick-up gesture sensor is reported as one-shot, the reporting mode the framework expects for it
- kernel: synced with LineageOS - new CSIPHY settings for the cameras, of_node leak fixes in the fuel gauge driver and the upstream cgroup freezer fixes, which replace our own fix
- hardware/oplus: updated translations from LineageOS.


2026.11.26
----------
- face unlock:
  - enrollment keeps the good frames already collected when a later frame is rejected, instead of starting over and running into the 60 s timeout
  - a frame whose liveness check could not be run is no longer accepted
  - a front camera taken by another app is reported as unavailable hardware instead of a timeout, and a failed face removal is reported to the framework
  - a face is removed with the engine that enrolled it; camera frames, detector results and saved features are bounds checked
- fingerprint: the HAL wrapper restarts together with the OnePlus HAL, and no longer crashes on a missing client callback or hangs when the UDFPS sensor is torn down
- Dolby:
  - app profiles: no more missed app switches, and the profile you pick yourself is no longer reverted on the next app switch
  - device memory: USB audio has its own settings, separate from the headphone jack; moving media between outputs is followed; removing a device no longer overwrites the settings of the others; saved settings are restored even when Dolby was off
  - tile taps are no longer lost, the settings screens refresh after a device change, and the app no longer crash-loops while audioserver restarts
  - AutoEQ profile ids are validated before use as file names
- doze: turning ambient display or always-on display on or off in Settings takes effect right away instead of after a reboot, and a sensor event no longer suppresses the next one
- dropped the OplusDoze app - the pick-up gesture is already handled by SystemUI
- alert slider: slider changes are handled off the input thread
- touch: the HAL no longer aborts when the gesture mask cannot be read, and failed writes (gestures, glove mode, double tap to wake) are reported instead of treated as success
- OnePlus Camera:
  - portrait mode no longer needs a 4 KB guard after every allocation of the camera provider - a shim now pads only the ArcSoft bokeh allocations
  - a camera hang is reported once instead of every 3 s, and the app's permissions are no longer granted to every installed app
  - its SELinux rules now cover the platform app domain it has run in since it was signed with the platform key, so it can read the battery temperature and use the secure DSP again
- updated Umbra to v0.98.22 and added its own spatializer - with the multichannel switch on in the app, Umbra Spatial replaces the Dolby spatializer after a reboot; the post-process switch is now followed too
- auto-brightness: the light sensor keeps reporting when the screen capture used for its correction fails, and a slow capture no longer blocks it for up to a second
- anti-flicker: checking the state no longer costs two failed ioctls and two kernel errors each time
- the torch LED and ultrasound nodes are no longer world writable, and the alert slider node is read-only for system_server
- removed configuration that had no effect (duplicated vendor properties, init entries and power hints for absent nodes, unused overlays)
- kernel: double tap wakes the device from the always-on display again
- kernel: fixed 9 more CVEs (f2fs, HID, xHCI, TCP), a crash with Logitech receivers behind a KVM switch and a possible hang in the TLB flush on munmap
- kernel: alert slider driver - the calibration write is bounded and the state machine runs under the chip mutex
- kernel: updated SuSFS to v2.4.0 - chosen apps can be hidden from the process priority syscalls, and sus paths can be limited to chosen apps
- kernel: synced KernelSU Next with upstream.


2026.11.11
----------
- face unlock now uses the OnePlus face HAL with the OxygenOS engine (from LineageOS) instead of Paranoid Sense
  - the engine no longer fails to start on the 786 Adreno driver, which reports the GPU as "Adreno 650" - it now gets the real GPU model from the kernel
  - engine initialization can be retried after an error, and the license is loaded only once per process
  - fixed the camera preview during face enrollment
  - malformed records or an interrupted write no longer destroy the saved face data, and the communication with the TEE is validated more strictly
- the USB webcam mode is now enabled from the device tree instead of an Evolution X build flag, which is gone on Android 17
- vendor.oplus.hardware.commondcs@1.0 is now built from source instead of shipped as a blob (LineageOS)
- fixed several OnePlus HAL interface definitions - radio, IMS radio, MIDAS, pogo keyboard and performance (LineageOS)
- alert slider: the dialog now uses the Android 17 background blur
- updated Umbra to v0.97.11
- kernel: fixed 20 CVEs published in September-November 2026 - networking (socket timestamps, TUN, IPsec, IPv6 temporary addresses and flow labels, ICMP rate limiting), keyrings, coredump, inotify, ALSA (USB MIDI, PCM mmap), HID (Sony, Steam, Roccat), xHCI and crafted ext4, f2fs and exFAT drives connected over USB
- kernel: disabled the unused NTFS and eCryptfs drivers - NTFS drives are still mounted through ntfs-3g.


2026.11.05
----------
- kernel: ported GrapheneOS kernel hardening - maximum mmap ASLR entropy (33 bits, 16 bits for 32-bit apps), randomized lower bits of brk, the argument block and the stack, 48-bit address space, alloc_size attributes for kernel allocators, a ksize() sanity check, allocator and softirq data made read-only after init, SCTP and line discipline autoloading disabled
- kernel: fixed 30 CVEs published in October 2026 - networking (TCP, UDP, IPv4/IPv6, IPsec, netlink, packet sockets, conntrack), Wi-Fi, binder, ALSA, USB, HID and input, workqueue, fsnotify, pipes, memory management, perf and mount namespaces
- kernel: mobile data no longer stays stalled until reboot when the modem never sends the indication that releases a held bearer (e.g. after a RAT switch) - a 5 s watchdog now restores the uplink
- kernel: backported the upstream fdinfo access changes - system_server can read the DMA-BUF usage of apps again, so the recurring "Failed to read dmabuf fd references" errors are gone
- OnePlus Camera: granted the SYSTEM_CAMERA permission and signed the app with the platform key
- thumbnails are now decoded in software - the OxygenOS hardware decoders output a format the thumbnail generator cannot read, so every thumbnail waited 2 s before falling back
- updated the Adreno SQE microcode to v2.07 from linux-firmware, the newest one published for the Adreno 630 family
- fixed OTG detection
- guacamoleb: auto-brightness no longer drops to minimum when the screen turns back on after a call - the light sensor under the panel is still shadowed for the first readings
- updated Umbra to v0.94.2
- updated translations.


2026.10.23
----------
- OnePlus Camera:
  - rebased the whole camera port onto Android 17 as one clean series, with every camera blob pinned to OxygenOS 12.1 H.41
  - the app patches are now applied to the original, signed OnePlus Camera APK instead of a repacked one
  - cameraMDM: deleted watermark files no longer stay allocated - the camera never closed them, so they kept hundreds of MB of storage occupied until reboot
  - removed the world-writable permissions the stock camera service set on the watermark directory and CPU sets
  - dropped the unused slogan and engineering camera libraries
  - dropped a dead DSP file label and restored the LineageOS one
- moved charging control, the Dash charging indicator and the OTG switch to the new /sys/class/oplus_chg nodes (LineageOS kernel and device change)
- dolby: updated Lunaris Dolby - Material 3 Expressive redesign with new typography, fixed a crash at boot when the saved state could not be applied, fixed the master toggle and the Quick Settings tile getting out of sync, new and updated translations (Polish, Chinese, Persian, Vietnamese, Turkish, Indonesian, Russian)
- updated Umbra to v0.91.17
- alert slider: added a flashlight option
- fixed several sepolicy denials (charger and camera HALs, Widevine)
- kernel: fixed CVE-2026-43284 - ESP no longer decrypts in place over shared (spliced) packet data, plus related skbuff zerocopy fixes
- kernel: fixed cgroup freezer races that could wrongly unfreeze cached apps
- kernel: updated SuSFS to v2.3.0 (SUS_MOUNT, SUS_KSTAT and OPEN_REDIRECT fixes, including mount ID gap detection, a memory leak, a use-after-free and a deadlock) and fixed three more SuSFS bugs in inode matching and mount info output
- kernel: KernelSU Next no longer sleeps while holding the SELinux policy lock when a module with sepolicy rules (e.g. SuSFS) is loaded - this could lock up the phone during boot
- kernel: less charger log spam.


2026.10.19
----------
- dropped the persistent hwlog logging - it acted as a catalyst for the black screen hang, so removing it restores stability
- oplus-fwk: added the com.oplus.internal.reflect compatibility kit - fixes the telephony (IMS) service crashing during call handling
- fixed sensors staying dead until reboot after a sensors HAL crash - the HAL now declares its ISensors interface and init respawns it
- fixed several sepolicy rules
- updated Umbra to v.91.5
- kernel: tri_key: Guard hall IRQ enable against unbalanced enable_irq
- kernel: updated KernelSU Next to v3.4.2 (legacy + SuSFS v2), version reporting matched to the public manager.


2026.10.08
----------
- increased integer dose brightness
- dropped OplusDoze footer preference referencing undefined string.


2026.10.07
----------
- added Umbra, a completely new audio effect (sound tuning system) by ShadoV
- replaced legacy cgroup writepid directives with explicit task profiles for the audio and sensors HALs - same placement, no more init warnings
- hwlog now also captures the kernel log (kmsg.txt) alongside logcat, with per-device suspend progress logged before a freeze for post-mortem hang analysis
- dropped the two OplusDoze commits (sensor state restore on service restart, one-shot pickup sensor support) as suspects in the black screen investigation
- kernel: enabled PM sleep debug logging so suspend progress lands in kmsg
- kernel: restored the Qualcomm memory dump v2 driver (QCOM_MEMORY_DUMP_V2)
- kernel: dropped the two display resume/wake hardening commits as suspects in the black screen investigation
- kernel: imported the Baseband-guard LSM to block unauthorized baseband configuration changes
- kernel: backported per-buffer DMA-BUF sysfs statistics - dumpsys meminfo now reports real DMA-BUF usage and the libmeminfo log spam is gone.


2026.09.26
----------
- dolby: updated Lunaris Dolby - AutoEQ headphone correction profiles, per-band fine tuner in the equalizer, redesigned main card banner etc.
- dolby: switched the spatializer effect to Dolby swspatializer
- guacamoleb: lifted the Now Playing pill above the UDFPS
- powerhint: added DISPLAY_INACTIVE profile - caps the CPU clusters and GPU and shortens the GPU idle timer while the screen is off (including AOD)
- display: allowed idle fallback to GPU composition
- silenced wise_light sensor log spam
- fixed memory pinning of SystemUI (SystemUIGoogle)
- WebView is now pinned in memory
- Bluetooth: enabled auto-connect for profiles
- init: persistent rotating logs (50 MB) are captured from boot into /sdcard/hwlog - pull them with any file manager after a hang or crash
- kernel panic now reboots to recovery instead of bootloader
- removed duplicate time_daemon service definition
- kernel: Wi-Fi GTK offload is now bypassed for all authentication types
- kernel: Wi-Fi idle trigger monitor is now gated on firmware idle roaming
- kernel: updated KernelSU Next to v3.4.0.


2026.09.21
----------
- updated the Wi-Fi Display (screen casting) system components from the latest available dump
- dropped the manual fastbootd enablement - it is now on by default
- removed the leftover Mosey (Quick Share Extension) app
- added a minimal panel setup tool so the touchscreen works in recovery
- kernel: stopped the Wi-Fi driver from sending host-only operations to the firmware
- kernel: fixed suspend time accounting that could report absurd sleep durations after an aborted suspend.


2026.09.10
----------
- improved file write handling in the OnePlus Camera support service
- fixed communication between the fingerprint reader and Android
- prevented LiveDisplay crashes caused by invalid saved display modes
- fixed pickup and pocket detection after service restarts on devices using OplusDoze
- added support for one-shot pickup sensors in OplusDoze
- fixed permissions needed to update night-mode exposure information in OnePlus Camera
- removed outdated Wi-Fi settings that are no longer used
- fixed an audio driver race that could repeatedly crash the sound service
- made vendor file updates preserve existing camera dependencies, audio fixes and app settings
- corrected the boot animation size to match the OnePlus 7 screen
- removed obsolete display, lock screen, volume panel and webcam settings
- connected storage maintenance to the correct internal storage health information
- fixed the audio output path used by Android spatial audio
- added software fallback for Bluetooth audio formats such as LHDC v5 and restored support for ASHA hearing aids
- restored Android’s default database settings instead of forcing less reliable memory-only journaling
- added checks and time limits to screen sampling used by automatic brightness
- prevented stalled brightness sampling from blocking other sensor updates and added automatic reconnection after failures
- switched lift-to-wake and ambient display gestures to the implementation built into Evolution X
- restored Bluetooth codec preferences for the current Bluetooth system component
- stopped the OnePlus 7 from trying to load controls for a pop-up camera it does not have
- improved pop-up camera error handling and service cleanup on models that have a motorized camera
- added safer automatic brightness fallbacks when factory calibration is missing or invalid
- updated the power management configuration format while keeping the existing tuning
- simplified memory management settings while keeping the existing mode compatible with the device’s kernel
- disabled unsupported background tasks for moving compressed memory to storage
- fixed Wi-Fi calling service crashes caused by missing carrier usernames or passwords
- removed a duplicate temperature control service
- kept storage cleanup on the maintenance method supported by the device’s kernel
- kernel: restored native crash reports for apps and system services running without root
- kernel: improved kernel memory allocation and cleanup when reading or changing system settings
- kernel: fixed duplicate audio controls and broken internal audio connections
- kernel: removed audio connections for speaker hardware that is not present on the OnePlus 7
- kernel: fixed handling of process creation requests from newer software
- kernel: corrected power management when shutting down the serial controller
- kernel: restored recording of the hardware event that wakes the phone from sleep.


2026.08.24
----------
- killed a useless boot hack that wiped the package cache every boot
- debloat list synced with the new GMS
- kernel: crash dumps are back, debugging works again.


2026.08.13
----------
- pinned camera, mic and notification grants for OnePlus Camera
- synced with the crDroid kernel changes.


2026.08.03
----------
- OnePlus Camera:
  - extended camera DSP/sysfs sepolicy rules to priv_app_36
  - declared camera.debug.superlowlight properties in sepolicy
  - reimplemented cameraMDM@2.0 daemon from source and dropped prebuilt and .rc files
  - allowed priv_app_36 to read battery supply sysfs
- dropped dead debug.c2.use_dmabufheaps prop
- keeped DTS:X processing off the offload path (requires more testing)
- kernel: let root tracers read ptrace_message again
- synced with the crDroid kernel changes.


2026.07.27
----------
- fixed mounting of KernelSU Next modules.


2026.07.22
----------
- dropped the secure element
- sepolicy:
  - quiet isolated-app setattr on app data files
  - dropped obsolete vendor poweroffalarm rules
- disabled camera-compat orientation treatment
- updated ICharger to V11
- ramoops: record the kernel console
- synced with the crDroid kernel/device and LOS kernel/device changes.


2026.07.07
----------
- fixed the lack of downlink on SIM cards
- used legacy UDFPS enrollment UI in Setup Wizard
- defaulted long press power to the power menu
- bump SNS registry version on user's phone
- switched to the ShadoV's DTS:X Ultra app
- kernel:
  - guarded PKCS#11 ENGINE path for BoringSSL
  - msm: ADSPRPC: awake PM with a timeout
- synced with the crDroid kernel/device and LOS kernel/device changes.


2026.07.02
----------
Initial build of Android 17!🥳😎

- sudio and WFD blobs adjusted to A17
- fixed SELinux rules
- bumped kernel clang to r596125
- granted lcd-backlight access for the screen-flash relabel.


2026.06.27
----------
- Dolby Atmos and DTS:X Ultra can now run together on the music stream, so
  both effects are applied at once
- expanded DTS:X Ultra headphone support from the newest ZTE/RedMagic dumps:
  - refreshed the accessory tuning database with the RedMagic 11 Pro (NX809J)
    set, so more headphones get their dedicated tuning profile
  - refreshed the bundled headphone catalog from the RedMagic 11 Air (NX799J,
    DTS:X Ultra 16.0), 491 -> 513 models - now lists e.g. Sony WH-1000XM3,
    Bose Noise Cancelling 700, HyperX Cloud Alpha and the Asus ROG headsets
  - patched the DtsUltra offline-database integrity check so the newer catalog
    loads cleanly (one ZTE entry is mistyped as Standard in DTS's own data)
- synced with the crDroid kernel and device changes.


2026.06.26
----------
- imported the DTS:X Ultra from the ZTE A2020G Pro (P855A01), based on the module
  by Reiryuki, later modified by ShadoV
- keep spatial audio off the built-in speaker
- synced with the crDroid kernel/device and LOS kernel/device changes.


2026.06.19
----------
- fixed battery percentage slip
- booting is now another 2 seconds faster
- migrated to Sony Dolby Atmos (DAX 3.7) + WORKING spatial audio.


2026.06.10
----------
- re-enabled Bluetooth A2DP hardware offload
- sepolicy: allowed vendor_ims to access Diag device
- Lunaris Dolby: updated Polish translation
- drastically shortened system boot time by reducing the waiting time for sensors that do not exist in the OOS 12.1 firmware (2 seconds instead of 30).


2026.06.03
----------
- switched from Xiaomi Dolby to Lunaris Dolby
- synced with the crDroid kernel and LOS kernel changes.


2026.06.01
----------
- removed Quick Share Extension (Mosey) and related kernel changes. Currently,
  full implementation of iPhone communication support is impossible due to WCN3990
  firmware limitations (filtering foreign 802.11 frames [multicast 33:33:…] during
  RX in STA mode and blocking TX in monitor mode).


2026.05.24
----------
- Mosey/Quick Share Extension:
  - enabled runtime packet_capture_mode for Mosey monitor
  - created radiotap0 monitor iface for Mosey daemon
  - added monitor radiotap raw 802.11 TX
  - added mosey_radiotap domain for radiotap0 bring-up
  - exempted Mosey from cached app freezer
  - added monitor-mode management frame injection
  - added Mosey ART private commands
- synced with the crDroid kernel and LOS kernel changes.


2026.05.08
----------
- removed many pre-installed Google apps, available in the Play Store, hence...
  - ... OnePlus Gallery has been restored :)
- backported QCA_NL80211_VENDOR_SUBCMD_USABLE_CHANNELS (198) to the SM8150 Wi-Fi kernel stack
- changed EROFS compression from LZ4 to LZ4HC with level 12.


2026.05.06
----------
- sepolicy: fixed Wi-Fi tombstone access; allowed thermal HAL to report stats
- exempted OnePlus camera service from cached app freezer
- synced with the crDroid kernel and LOS kernel changes
- removed OnePlus Gallery - no space on system partition after May security patches.


2025.05.01
----------
- synced with the crDroid kernel
- added a backport of the CVE-2026-31431 (CopyFail) patch
- exposed pa-therm1 as POWER_AMPLIFIER in Thermal HAL
- added some sepolicy fixes.


2026.04.28
----------
- reapplied older version of commit "nl80211/cfg80211: advertise maximum number
  of AKM suites supported"
- reworked thermal_info_config.json for kernel compatibility
- [WIP] another attempt to fix battery level reading jumps.


2026.04.25
----------
- backported 19 kernel fixes, most of them from upstream Linux Kernel 7.0,
  covering mm/vmscan, epoll/file lifetime handling, PM runtime accounting,
  workqueue/rwsem fairness and USB gadget/configfs/functionfs stability
- hardened the legacy dwc3-msm wrapper so repeated ep_queue() attempts no longer
  reuse half-initialized requests or leak the wrapped completion callback
- sm8150-common: updated CarrierConfig to mustang 16.CP1A.260405.005.15001963


2026.04.22
----------
- KeyHandler: AlertSliderPlugin: Observe layout changes
- synced with crDroid kernel and KSU Next 3.2.0
- backported Linux Kernel 7.0 USB and FFS fixes.


2026.04.09
----------
- disabled FaceDownDetector by default to reduce battery consumption in idle
- fixed several sepolicy rules.


2026.04.04
----------
- reworked battery SOC smoothing again to follow stock OOS behavior more closely,
  eliminating visible catch-up jumps and keeping the status bar drop in cleaner 1% steps
- enabled BBRv2 with fq as the default TCP stack on SM8150
- backported the vmscan critical-process throttle bypass so direct reclaim
  no longer stalls system-critical tasks, including binder-spawned workers that inherit
  a critical `oom_score_adj`
- brought up the NXP eSE / NFC off-host stack, shipped the matching OOS eSE config
  and added the required HAL cross-lookup SELinux rules
- audio/Dolby: restored offload policy profiles, fixed profile-specific GEQ preset storage
  and restored session-scoped playback effects
- bumped vendor.oplus.hardware.subsys_interface.subsys_radio to V9
- enabled Quick Share / Mosey.


2026.03.17
----------
- synced the kernel with current crDroid changes and updated SusFS to v2.0.0
  with the latest upstream follow-up fixes
- fixed battery SOC jumps so the status bar drops smoothly in visible 1% steps
  instead of occasional 4% jumps
- overclocked the GPU to 757 MHz across SM8150 v2 DTS variants after stability testing
- backported the Qualcomm qseecom listener/app ioctl race fix
- restored reserve partition ueventd rules for current OOS blobs
- aligned OOSCam package lists with OOS 12.1 H.41, including the Telegram camera whitelist
- refreshed `camera_helper` with expressive styling, smaller resources and updated translations
- vendor: allowed `gettid` in `wfdhdcphalservice` seccomp policy to avoid Android 16
  seccomp filter failures
- hardware/oplus: refreshed translations, updated alert slider visuals, and added
  sepolicy fixes for fingerprint vendor data creation/ioctl access plus
  `ro.oplusupgrade.alpha.version` labeling.


2026.03.14
----------
- comprehensive display driver fix addressing complete system freezes
  (black screen, no touch response, only force reboot helped): hardened
  PHY resume error handling, fixed multiple deadlock paths in CMD mode
  (ppdone timeout, HBM with clocks off, VBIF halt stall), and enabled
  suspend-ULPS to avoid risky full PHY power-down on every suspend cycle
- added CVP and OmxVpp camera blobs (device and vendor, 32+64 bit).


2026.03.10
----------
- reverted unstable memory management optimizations (vmscan tuning, page_cluster)
- reverted Google Pixel 4 CPU frequency profile (capacity-dmips-mhz)
- fixed double-tap-to-wake by enabling IRQ wake support for Synaptics S3706 touch controller
- backported MADV_COLD and MADV_PAGEOUT reclaim logic for LMKD to actively reclaim
  memory from cold/idle processes (completes the process_madvise syscall backport)
- backported schedutil slower frequency ramp-down for improved battery efficiency
- added new sensor mappings for Thermal HAL and disabled excessive thermal logging
- sepolicy: silenced NNAPI HAL default_prop denial on user builds
- sepolicy: fixed sensor HAL and binder denials on user builds.


2026.03.08
----------
- reverted kgsl rw_semaphore conversion (caused priority inversion under GPU load)
- reverted zram writeback and idle page tracking (caused memory pressure spikes)
- reverted UFS BUG_ON to WARN_ON conversion (masked real hardware errors)
- capped schedutil iowait boost to thermal limit to prevent frequency overshoot
- reduced page_cluster from 3 to 0 for faster single-page swap-in
- tuned vmscan swappiness, watermark scale and dirty ratios for lower kswapd overhead
- backported NL80211_ATTR_MAX_NUM_AKM_SUITES for WPA3/SAE compatibility
- disabled carrier state during WLAN suspend to prevent phantom disconnect events
- cancelled pending WCD SPI clock work before suspend to avoid use-after-free
- sepolicy: allowed vendor_init to set exported_bluetooth_prop and vendor_system_prop
- sepolicy: allowed vendor_init to read proc_meminfo and proc_vmstat
- sepolicy: allowed hal_wifi_default diag_device and wlan firmware access
- sepolicy: added dontaudit for IMS and iorapd noise
- sepolicy: allowed system_server access to battery sysfs, CachedAppOptimizer
  cgroup, motor and ultrasound devices
- added Thermal HAL v3 (android.hardware.thermal-service.pixel) with progressive
  skin-therm throttling hints in powerhint.json
- fixed lockscreen charging info display units.


2026.03.06
----------
- backported binder oneway spamming detection with logging and backtrace dump
- backported BINDER_FREEZE and BINDER_GET_FROZEN_INFO ioctls with freeze race fix
- backported process_madvise() and process_mrelease() syscalls for improved memory
  reclaim by LMKD
- added MADV_COLD and MADV_PAGEOUT memory advice definitions
- renamed ION system heap to "system-uncached" for Android 16 libdmabufheap compatibility
- optimized CPU scheduler capacity values (261/871/1024) based on Google Pixel 4 DTS
  for accurate LITTLE/BIG/PRIME IPC ratios (multi-core performance improved by ~5%)
- fixed IOMMU device leak on DT parsing and context bank stale fault carryover
  from bootloader
- converted KGSL GPU memory lock from spinlock to rw_semaphore for better read
  concurrency under heavy GPU load
- fixed TSENS thermal sensor TOCTOU race condition during reinit
- capped schedutil iowait frequency boost to thermal limit to prevent thermal overshoot
- added named symlinks for thermal zones for reliable thermal-engine zone lookup
  (required by OnePlus Camera for skin temperature readings)
- added ro.opcamera.support and persist.sys.oem.region props to enable full OxygenOS
  camera functionality
- fixed OnePlusCameraHelper: added missing android:exported to BootCompletedReceiver
  so CameraMotorService and FallSensorService actually start (pop-up camera motor fix).


2026.03.04
----------
- added the latest backported kernel security patches from Qualcomm
- added ZRAM and UFS optimizations
- fixed strict length check for WMI_GTK_OFFLOAD_STATUS_EVENT to accept both legacy
  (106-byte, no BIGTK fields) and modern (146-byte, WPA3/802.11w) formats, preventing
  extraction failures on older SM8150 firmware after suspend/resume
- tuned VM and LMKD for improved memory management
- granted OnePlus Camera access to flashlight parameters
- another attempt to fix the battery readings skipping bug.


2026.03.03
----------
- fixed NCM tethering (FINALLY!)
- critical kernel and vendor security fixes, including several anti-exploit fixes
  (their list is on Google Drive in the ROM directory)
- fixed battery skipping bug in kernel (more testing needed)
- configured SQLite to operate in MEMORY mode
- BT.601 170M is now treated as sRGB in SurfaceFlinger (better colors in old apps)
- added stubs and used correct SM8150 OPFeatures values and flags to reduce Gallery logspam
- added two minor fixes related to SuSFS.


2026.02.26
----------
- shipped OnePlus Gallery
- patched Camera to fix slow-motion init error (SM8150 does not support 120Hz)
- reduced Camera thumbnail size to prevent Gallery crash
- fixed watermark
- fixed OnePlus Camera and Gallery logspam (both are quiet now)
- enabled Qualcomm's Assertive Display (AD4) (imported from OOS 11.0.9.1)
- redesigned auto-brightness curve
- added statsd daemon on zygote-start to prevent massive logspam.


2026.02.20
----------
- fixed 48MP mode
- reverted ultrasound and vi-feedback backend names.


2026.02.13
----------
- a fully functional 📷 OnePlus Camera 📷 has been added, along with, among other things:
  - stub classes for OnePlus framework dependencies
  - SELinux rules for OP Camera and VPP
  - Camera JNI and native libraries (product/lib64)
  - HIDL interface libraries for cameraMDM, engcamera, slogan,
    cammidasservice (system/lib, system/lib64, system_ext/lib64)
  - VPP and bokeh vendor blobs
  - default permissions and feature XMLs
- imported 32-bit QCom audio effects from OnePlus 9R
- added vi-feedback backend mapping for speaker protection.


2025.02.09
----------
- fixed Google Hotword a.k.a OK Google 🔥
- added missing 32-bit QCcom audio effect blobs
- patched volume_listener to use odm/lib/hw/audio.primary.msmnile.so path instead vendor/lib/hw/audio.primary.msmnile.so
- added missing audio backend names
- routed listen/preproc to LSM1 and isolate ultrasound
- added missing echo-reference speaker path.


2025.01.31
----------
- completed Dolby Atmos implementation. It is now FULLY OPERATIONAL.😊🥳🥰


2025.01.30
----------
- added missing TinyALSA library
- patched audio libs to load libaudioroute-v34.so
- set executable permissions and linked Dolby service against V33 libstagefright_foundation
- updated Bluetooth blobs from LA.UM.9.1.r1-13700-SMxxx0.QSSI13.0
- switched Bluetooth Audio HIDL revision to 2.1
- created standalone RRO for OplusDoze
- bumped vendor.oplus.hardware.charger to V10
- KeyHandler: Fixed alert slider scaling upon resolution changes
- many sepolicy fixes.


2025.01.22
----------
- updated kernel
- updated clang to r563880c
- added performance entries for low-latency H.264 decoder
- increased the Video Quality bpp tuning parameter value for H.264 decoder
- patched libdpps.so to load Qualcomm's libtinyxml2_1.so to prevent runtime crashes.


2025.01.19
----------
- first QPR2 build :)
- added missing audio configs from OxygenOS 12.1 H.41
- updated carrier list to LA.QSSI.16.0.r1-06700-qssi.0
- enabled smooth fade effect on edges of scrolling text
- match both UI and KeyHandler default values for alert slider
- misc vintf and sepolicy fixes.


2025.12.30
----------
- added misc vintf and sepolicy updates
- kernel compiled with Clang 21
- removed Dialer overlay (call recording is now enabled by default).


2025.12.19
----------
- overlay: fixed charging infos on keyguard
- CarrierConfigOverlay: enabled editable_enhanced_4g_lte_bool globally
- disabled AOD wallpaper.


2025.12.15
----------
- first QPR1 build :)
- KeyHandler and doze: applied Expressive theme and converted for M3E support
- fstab: enabled FBE2 and fixed up for EROFS
- updated CarrierConfig
- take a snapshot in 16-bit pixel format to save memory
- fixed screen recording lag
- disabled EGL image tracking to reduce overhead.


2025.11.17
----------
- fixed file transfer issue
- many VINTF and sepolicy updates.


2025.11.10
----------
- livedisplay: Use PWM pulse for IAntiFlicker if available
- sepolicy: Removed commonized ST NFC labels
- interfaces: Added AIDL and HIDL IDisplayPanelFeature
- many minor fixes.


2025.10.30
----------
- init: restored I/O performance by setting both the group_idle and slice_idle parameters to 0
- enabled Qualcomm TrueWireless Stereo.


2025.10.25
----------
- disabled frame pacing (due to frame drops)
- enabled ScrollOptimizer
- enabled ART speed-profile during build
- fixed more NFC denials
- minor sepolicy fixes.


2025.10.19
----------
- fixed USB tethering
- reverted several commits that caused frame drops during normal use and gameplay
- a few minor fixes.


2025.10.12
----------
- fixed crashing of android.hardware.nfc-service.nxp service
- maximum AOD refresh rate set to 60Hz
- bumped kernel BPF version override to 5.4.299
- enabled comprehensive ART optimizations including VDEX and ODEX generation for all system components to improve first-boot performance and reduce application startup latency.


2025.10.10
----------
- defined pickup sensor type
- enabled support for kernel idle timer
- tuned SurfaceFlinger timers for better power efficiency
- init: remove package cache on early boot
- compiled HWUI for performance
- enabled QTI vendor adaptations for AOSP compatibility
- improved real-time management of process priorities in the system
- disabled Qualcomm aggressive memory optimization (MemPlus)
- increased limit on the number of apps and services running in the background
- disabled the IOrapd service to free up memory and perform less intensive background I/O operations
- imported QCOM audio effects (bassboost, reverb, virt) from OnePlus 9R.

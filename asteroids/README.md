## Firmware Infos

- **Device:** Nothing Phone (3a)
- **Version:** `BOOT.MXF.2.1-01955-LANAI-1.88923.2`

## Patches/Fixes

### ButtonsDxe:

- **Reason:** To make the Power Button usable in UEFI.
- **Patch:** Map power button Key Code as ENTER instead of SUSPEND.
- **Patch Creator:** [Gustave Monce](https://github.com/gus33000)

### PmicDxe:

- **Reason:** To make UEFI not Crash during UEFI Boot.
- **Patch Nr. 1:** Skip charger init, which was calling a locked struct.
- **Patch Nr. 2:** Patched out a function at `EndofDxe`, which caused the UEFI to crash.
- **Patch Creator:** [pranshoe](https://github.com/pranshoe)

### UFSDxe:

- **Reason:** To make UEFI be able to use the Internal Storage.
- **Patch Nr. 1:** The UFS Test Started call has been Replaced with the UFS Wakeup Call.
- **Patch Creator:** [pranshoe](https://github.com/pranshoe)

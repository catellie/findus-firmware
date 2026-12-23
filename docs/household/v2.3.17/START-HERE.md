# Findus Household Starter Kit

This kit installs a new, household-owned Findus. It contains generic firmware
and no Wi-Fi passwords, Google keys, Spotify credentials, Slack configuration,
or information about another family.

## Prepare the household

1. Open [**Copy the Findus Household Sheet**](https://docs.google.com/spreadsheets/d/1lVdV5u5hUxVgkZZ4KlsHdFo0BH_kcI4B0WyUQ7ghX-8/copy).
2. Make a private copy in the Google account that will own the household.
3. In the copied Sheet, open **Findus > Set up Findus**.
4. Follow stages 1–3 to initialize the Sheet, store and test the household's
   Gemini API key, and deploy its bridge.
5. Open **Findus > Personal settings guide** for examples, then use
   **Findus > Check personal settings** after changing household or profile
   values.

### Mandarin-first family

After stage 1 creates the tabs, open **Profile - Test** and choose **Findus >
Rename current profile**. Enter the name that this Findus will use. This keeps
the profile and its later device assignment together.

In the renamed profile tab, set these values before you create the enrollment
bundle:

- `conversation_language`: `cmn-CN`
- `conversation_languages`: `cmn-CN,en-GB,sv-SE` (remove languages the family
  does not expect to use)
- `interface_locale`: `cmn-CN`

The first value controls Findus's replies, the second controls which input
languages it expects, and the third controls local phrases and screen text.
Adding Mandarin only to `conversation_languages` does not make Findus answer in
Mandarin. `Leda` is the currently reviewed Mandarin voice. A birth date and
interests are useful but optional for a first trial.

Do not independently edit a profile name in the **Devices** tab. Run **Findus
> Check personal settings** after the change. In stage 5, enter the same name
that appears in the renamed profile tab.

Do not create the enrollment bundle yet. It is deliberately short-lived and
should be created only after the Findus firmware is installed and ready.

The Gemini key is stored in private Apps Script properties, not in a Sheet
cell or in this firmware. Spotify is optional and can be configured later.

## Install the correct firmware

Choose by the device's physical appearance. Never try an image merely because
its screen has a similar size.

### Round 1.28-inch Findus

- Board ID: `sp-esp32-s3-1.28-box`
- Initial image: `firmware/round/findus-round-factory.bin`
- Manual OTA/recovery image: `firmware/round/findus-round-ota.bin`

### MUMA 1.54-inch Findus

- Board ID: `sp-esp32-s3-1.54-muma`
- Initial image: `firmware/muma-1.54/findus-muma-1.54-factory.bin`
- Manual OTA/recovery image: `firmware/muma-1.54/findus-muma-1.54-ota.bin`

### Waveshare 1.54-inch LCD Findus

- Board ID: `waveshare/esp32-s3-touch-lcd-1.54`
- Initial image:
  `firmware/waveshare-lcd-1.54/findus-waveshare-lcd-1.54-factory.bin`
- Manual OTA/recovery image:
  `firmware/waveshare-lcd-1.54/findus-waveshare-lcd-1.54-ota.bin`

### Adaptive Waveshare Portrait LCD or 2.16-inch AMOLED Findus

- Physical board IDs: `waveshare/esp32-s3-touch-lcd-1.83` and
  `waveshare/esp32-s3-touch-amoled-2.16`
- Initial image:
  `firmware/waveshare-adaptive/findus-waveshare-adaptive-factory.bin`
- Manual OTA/recovery image:
  `firmware/waveshare-adaptive/findus-waveshare-adaptive-ota.bin`

For a new or completely erased device, use the **factory** image at offset
`0x0`. The smaller **OTA** image is not a complete first installation.

Use the [Findus Household browser installer](https://catellie.github.io/findus-firmware/household/)
so that you do not need to choose offsets manually. The binaries in this
archive are the recovery and offline path.

The browser installer requires a desktop Chromium-based browser and an HTTPS
page. Disconnect unrelated ESP32 devices before pressing Install, then select
the USB device that was just connected.

## Enroll Findus

1. Restart the newly installed device and wait until the `Findus-XXXX` Wi-Fi
   network is visible. Stay on the normal internet connection for now.
2. Return to **Findus > Set up Findus**, enter the child or owner's name in
   stage 5, create the 30-minute enrollment bundle, and copy it.
3. Join `Findus-XXXX` from the phone or computer.
4. Select the household Wi-Fi network and enter its password.
5. Paste the complete enrollment bundle copied from the Sheet.
6. Submit the form and reconnect the phone or computer to its normal Wi-Fi.

Findus registers itself, downloads its profile and generated local language
pack, and then enters Standby. Later devices use the same household Sheet but
receive a newly generated one-time enrollment bundle.

## Verify the download

`starter-kit.json` records the exact source commit, firmware version, supported
boards, and SHA-256 digest of every image. `SHA256SUMS` contains the same image
digests in a form suitable for common checksum tools.

If Findus displays an upgrade warning, open the Sheet setup sidebar before
installing unrelated firmware. Firmware and bridge compatibility are checked
explicitly; do not work around that warning by copying another household's
credentials.

## Diagnose an unexpected restart

If Findus restarts after a software crash or watchdog timeout, the next healthy
startup records a `device_crash` event in the `History` tab. Its details include
the firmware/build identity and retained backtrace needed for diagnosis; Wi-Fi,
provider, and device secrets are never included.

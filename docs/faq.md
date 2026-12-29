# EasyBluetooth FAQ

## Why is my battery level missing?
Some devices do not expose battery data through standard Bluetooth services. In these cases, EasyBluetooth may require vendor-specific protocol support.

## Does EasyBluetooth support 2.4G receivers?
Yes, selected brands are supported through protocol adaptation. Coverage expands over time via community requests and validation.

## Do I need to keep OEM software installed?
It depends on the device. Some devices require a one-time initialization with official software, while others have specific coexistence requirements during battery detection. Open the relevant **Setup required** item in the [Supported Devices list](../supported-devices.html) for the current Razer, Misiom Alpha Pro, and Flydigi Octopus 4 instructions.

## Is there a free version?
Yes. Core monitoring stays free. In the Microsoft Store edition, one **EasyBluetooth Pro** purchase unlocks advanced features and multi-device 2.4G support. No subscription is required.

## Can I test a 2.4G device before upgrading?
Yes. Enable the matching brand plugin and choose **Refresh Devices**. Free limits the number of battery readings in some groups and may require you to re-enable plugins after restarting. Pro removes these limits for supported devices and remembers which plugins you enabled.

## What happens to purchases I made before Pro?
Your earlier Microsoft Store purchases remain valid. [Check what you own and how to restore it](https://easybluetooth.net/docs/tutorial.html#entitlements).

## How do I request support for a new device?
Open an issue in the community repository using the adaptation request template, then submit capture data by email: at least three files (two discharging files at different battery levels + one charging file). Rename files as BrandModel+VID+PID+BatteryLevel+Charging/Discharging.

## Is my data uploaded to cloud by default?
NO!EasyBluetooth is designed around local desktop monitoring workflows. Refer to the full privacy policy for exact details and scope.

## What should I include in a bug report?
- Device model and brand
- Connection mode (Bluetooth or 2.4G)
- Windows version
- EasyBluetooth version
- Steps to reproduce
- Screenshots/logs if available

## Where can I find official docs?
- User guide: ./user-guide.md
- Adaptation guide: ./device-adaptation-guide.md
- Data interface draft: ./data-interface-spec.md
  
## How can I contact you?
- Send an email to support@easybluetooth.net

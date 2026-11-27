# Dell Fans

Read fan speeds and temporarily set a manual fan level on supported Dell systems from Linux. The tool uses the `dell_smm` hwmon interface or a local PowerEdge iDRAC/BMC through `ipmitool`.

## Requirements

- Linux and Python 3
- Root access or `sudo` for fan control
- A `dell_smm` hwmon device, or a supported PowerEdge/iDRAC with `ipmitool` and working local BMC access

## Usage

Start with `status` to see which backend was detected and what RPM values it reports.

```sh
./fans status
./fans 50
./fans restore
```

The numeric argument sets a duty or speed command from `0` to `100`. The reported RPM depends on the fans and firmware. Manual control stays active after the command exits. Monitor temperatures while using it and run `./fans restore` to return control to the BIOS or iDRAC. A `0` setting can stop the fans.

On PowerEdge, the tool prefers local IPMI when available. To select an interface explicitly, use `FANS_BACKEND=dell-smm ./fans status` or `FANS_BACKEND=ipmi ./fans status`. Only force `ipmi` on a system you know supports the Dell fan commands. Availability varies by model, kernel driver, and iDRAC firmware.

## License

See the [Attribution and No-Sale License](LICENSE).

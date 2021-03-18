# Overview
Have you previously setup PGSparkLite on a device and wish to move or copy the stored presets to a new device? (For example the PGSparkLite Pedal project)

This can be done by copying the `pgsparklite.db` file in the PGSparkLite directory on your old device to the same directory on your new device.

# Linux
- If running on PGSparkLite on Raspbian you should execute the following command before copying;

```
sudo systemctl stop pgsparklite
```

- Once copied, start the service again with;

```
sudo systemctl start pgsparklite
```

# Windows
- Close the command window running PGSparkLite server before copying.

# Future

Development to support importing / exporting PGSparkLite presets via the Web interface is planned but not yet scheduled.
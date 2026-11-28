# Virtual Display Driver

These files are, unmodified, the x64 driver of [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver)
release [24.12.24](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases/tag/24.12.24)
(`Signed-Driver-v24.12.24-x64.zip`, driver version 11.30.4.434), signed by the SignPath Foundation.
MIT license: [LICENSE](LICENSE).

| File | SHA-256 |
|---|---|
| `Signed-Driver-v24.12.24-x64.zip` | `f93e7ce3d640c83c419b1b72d2c83b2d8e34d83e8b7ba11f3328a40d2da82fa4` |
| `MttVDD.dll` | `c9ca837f57a98fbd43bc416a7f535a95843626e7759eaf85cf0cd7ce334dbb05` |
| `MttVDD.inf` | `550d211fe481e74dfe3f9d724ed78be48b3a9113405965d683d9373e8d672f5d` |
| `mttvdd.cat` | `08a0093fc9b2e32b287a6f8a77ca4de0a31830d29fc33d2b13a918dc859468f6` |
| `vdd_settings.xml` | `edb2501d6d5da17f66d15d4b97a6f4a3f0d8963165ac4a6a6259d95118288020` |

To check them, or to update to a newer release:

```sh
gh release download 24.12.24 -R VirtualDrivers/Virtual-Display-Driver -p 'Signed-Driver-v24.12.24-x64.zip'
unzip Signed-Driver-v24.12.24-x64.zip -d upstream && sha256sum upstream/* driver/*
```

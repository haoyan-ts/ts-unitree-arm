# Unitree D2 ArmEcho startup

Unitree’s `v1.0.0` release packages ArmEcho as `armecho.zip`. The ZIP contains `armecho-compose.yml` and separate `x86_64/` and `aarch64/` directories, each with an image tar and its checksum. The release ZIP’s SHA-256 is `cdb445d48d91b437b21cb37ecd78828293f97bcc837290a4e7bd679124af3d93`. [Unitree release](https://github.com/unitreerobotics/D2-Arm/releases/tag/v1.0.0) · [Release assets and digest](https://github.com/unitreerobotics/D2-Arm/releases/expanded_assets/v1.0.0)

On a Linux host with Docker Engine and the Compose plugin, choose the directory that matches `uname -m`. In the extracted directory containing `armecho-compose.yml`, run the following for `x86_64`. On `aarch64`, use the `aarch64/` paths and filenames and export `ARMECHO_ARCH=aarch64` before starting Compose. [Unitree setup instructions](https://github.com/unitreerobotics/D2-Arm#armecho--上位机) · [Unitree Compose file](https://github.com/unitreerobotics/D2-Arm/blob/main/armecho/armecho-compose.yml)

```sh
(cd x86_64 && sha256sum -c d2arm-armecho-1.0.0-x86_64.tar.sha256)
docker load -i x86_64/d2arm-armecho-1.0.0-x86_64.tar
docker compose -f armecho-compose.yml up -d
docker compose -f armecho-compose.yml ps
```

Compose publishes port `8000` by default. Open `http://localhost:8000` on the host and check that Compose reports the service as `healthy`. ArmEcho’s connection target is configured in the web UI under **System Configuration → Connection Method** or **Network Configuration**. Ethernet over UDP is the default connection method. [Unitree setup instructions](https://github.com/unitreerobotics/D2-Arm#armecho--上位机) · [Unitree Compose file](https://github.com/unitreerobotics/D2-Arm/blob/main/armecho/armecho-compose.yml)

The Unitree support guide returned HTTP 567 during verification. The startup steps above were checked against Unitree’s GitHub release and Compose file. [Unitree support guide](https://support.unitree.com/home/zh/D2_Arm_Development_Guide/D2%20ArmEcho)

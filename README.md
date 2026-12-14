# ArmEcho on a new Ubuntu PC

Copy [setup-armecho.sh](setup-armecho.sh) to the new PC. The script is self-contained. On Ubuntu Desktop 24.04, open a terminal in the folder containing the script and run it as your normal user.

```bash
bash setup-armecho.sh
```

You'll need Internet access, a sudo-capable account and about 1 GB free. Keep Wi-Fi available if you use Ethernet for the arm. The wizard selects the x86-64 or ARM64 image, installs missing Ubuntu packages, verifies the [Unitree 1.0.0 release](https://github.com/unitreerobotics/D2-Arm/releases/tag/v1.0.0), and starts ArmEcho. You can cancel with Ctrl+C and rerun the script.

## Connect the arm

For a direct cable, connect the D2 to a dedicated Ethernet port. If the factory address doesn't answer, the wizard offers to create a persistent NetworkManager profile using `192.168.123.240/24` with no gateway. Pick the wired device connected to the arm. Activating this profile replaces the active connection on that port. To undo it, choose the previous wired profile in Ubuntu Settings or delete the new profile with `sudo nmcli connection delete id ArmEcho-enp1s0`, substituting your device name.

Skip that step if the arm is offline or has a custom address. For custom networks, use Ubuntu's wired IPv4 settings to put the PC on the arm's subnet with a distinct address.

Open [ArmEcho](http://127.0.0.1:8000) on the same PC. In **系统配置 → 连接方式 / 网络配置**, choose UDP and enter the arm's address and port. Factory defaults are `192.168.123.2` and `2000`. Close any other arm controller first. Verify the connection in the UI. The web health check only verifies the service. [Unitree connection instructions](https://github.com/unitreerobotics/D2-Arm)

## Manage ArmEcho

The wizard keeps the verified ZIP and Compose file in `~/.local/share/armecho`. Docker keeps the app configuration in its named volume. ArmEcho restarts with Docker unless you stop it.

```bash
cd ~/.local/share/armecho
sudo docker compose -f armecho-compose.yml ps
sudo docker compose -f armecho-compose.yml logs --tail 50
sudo docker compose -f armecho-compose.yml stop
sudo docker compose -f armecho-compose.yml up -d --wait
```

If startup reports a port conflict, use `sudo ss -ltnp 'sport = :8000'` to identify the existing listener. Free the port and rerun the wizard. For the vendor's manual installation steps see [ARMECHO.md](ARMECHO.md).

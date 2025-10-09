---
title: Auto run Bitcoin Core on Arch Linux boot
---
# Bitcoin Daemon Setup on Arch Linux (Omarchy)

In my current setup, I have:

- One SSD for Linux (Omarchy)  
- One SSD for Windows 11  
- One HDD primarily for the blockchain  

I need the Bitcoin daemon to start automatically on boot. The data directory is `/run/media/exd/hd1/Bitcoin`. This is where I mount my HDD at startup. You can see how to auto-mount drives [here](https://wiki.archlinux.org/title/Fstab#Example).

I build my own binaries from the latest source code (v29.1 at the moment). I prefer building from source because it allows me to update manually, but I also need to monitor for critical updates regularly.

After building from source, the following executables should be available:

```sh
ls ~/dev/bitcoin/build/bin

Permissions Size User Date Modified Name
.rwxr-xr-x   22M exd   7 Oct 03:06  bitcoin-cli
.rwxr-xr-x   51M exd   7 Oct 03:06  bitcoin-tx
.rwxr-xr-x   22M exd   7 Oct 03:06  bitcoin-util
.rwxr-xr-x  146M exd   7 Oct 03:06  bitcoin-wallet
.rwxr-xr-x  295M exd   7 Oct 03:06  bitcoind
.rwxr-xr-x  550M exd   7 Oct 03:08  test_bitcoin
````

Move the executables to `/usr/local/bin`:

```sh
sudo mv ~/dev/bitcoin/build/bin/* /usr/local/bin/
```

> [!note]  
> On Linux, manually compiled executables that should run system-wide are typically placed in `/usr/local/bin`.

---
## Catching up to the blockchain

To accelerate syncing with the blockchain, increase the `dbcache` to 16384 (16gb of RAM) for caching the UTXO set during the initial build:
```sh
bitcoind -daemon -datadir="/run/media/exd/hd1/bitcoin" -dbcache=16384
```

Now you can check the progress with the command:
```sh
bitcoin-cli -datadir="/run/media/exd/hd1/Bitcoin" getblockchaininfo
```

> [!note]  
> You can omit the command `-datadir` by adding it to your `bitcoin.conf`.

You can check field `"verificationprogress": 0.9883585341114849`. This indicates that my local copy is 98.8% in comparison to the blockchain.

---

## Creating a systemd service unit

Now you need to create a systemd service unit for starting the daemon after you have network access. If you have the blockchain in a separate disk like me, you will also have to make the service wait for the mount of that disk:
```sh
sudo nvim /etc/systemd/system/bitcoind.service
```
File content:
```sh
[Unit]
Description=Bitcoin Daemon
After=network.target run-media-exd-hd1.mount
Requires=run-media-exd-hd1.mount

[Service]
ExecStart=/usr/local/bin/bitcoind
User=exd
Restart=always
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

> [!note]  
> Check the name of your mount with `systemctl list-units --type=mount`
> Specify `-datadir` if not added to the bitcoin.conf

Reload systemd to recognize the service
```sh
sudo systemctl daemon-reload
sudo systemctl enable bitcoind
```

Reboot and now you're fine =)
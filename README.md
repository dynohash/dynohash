![DynoHash. Turn your GPU into crypto, at full speed.](.github/assets/banner.png)

**Earn real crypto with your GPU.** Plug and play. Built to be the fastest.

DynoHash mines Pearl (PRL) on your graphics cards and tunes them for more speed. It also mines NEB, Quantus and Tenrai,
and Zecnero on your processor while the cards work.

**[Download](#download)** · [Quick start](#quick-start) · [Verify your download](#verify-your-download) · [dynohash.com](https://dynohash.com)

## Why DynoHash

- **Dyno pull.** One button tunes your card. It keeps only settings that stay stable.
- **Time slips.** Every dyno pull ends with a slip: your speed before and after.
- **The Strip.** Real speeds from real rigs, card by card. [See The Strip](https://dynohash.com/the-strip/)
- **Plug and play.** Install it. Choose where to get paid. Press **Start mining**.
- **More than one coin.** Pearl in the app and on rigs, Zecnero on the processor at the same time, and NEB, Quantus and
  Tenrai from the command line. [How](#other-coins)

On our own R9700 it went from 106 TH/s at our first build to 142 TH/s tuned today. On an RTX 2080, from about 41 to about 69 TH/s.

<p align="center"><img src=".github/assets/time-slip.png" width="340" alt="Time slip for the AMD Radeon AI PRO R9700 on Pearl: 135 TH/s stock-tuned, up to 142 TH/s auto-tuned. Measured on our own R9700."></p>

## Download

Free · 0% dev fee until March 1, 2027, then 2% · [Details](#dev-fee)<br>
Speed stats and card checks on (card, speed, power - nothing private). [Details](#speed-stats-and-card-checks)

| For | Download |
|:---|:---|
| **Windows** installer | [DynoHash-windows-x64-setup.exe](https://github.com/dynohash/dynohash/releases/latest/download/DynoHash-windows-x64-setup.exe) |
| **Windows** command line | [dynohash-windows-x64.zip](https://github.com/dynohash/dynohash/releases/latest/download/dynohash-windows-x64.zip) |
| **Linux** .deb (Ubuntu) | [DynoHash-linux-amd64.deb](https://github.com/dynohash/dynohash/releases/latest/download/DynoHash-linux-amd64.deb) |
| **Linux** AppImage | [DynoHash-linux-x64.AppImage](https://github.com/dynohash/dynohash/releases/latest/download/DynoHash-linux-x64.AppImage) |
| **Linux** command line | [dynohash-linux-x64.tar.gz](https://github.com/dynohash/dynohash/releases/latest/download/dynohash-linux-x64.tar.gz) |
| **HiveOS** | [dynohash-hiveos.tar.gz](https://github.com/dynohash/dynohash/releases/latest/download/dynohash-hiveos.tar.gz) |
| **mmpOS** | [dynohash-mmpos.tgz](https://github.com/dynohash/dynohash/releases/latest/download/dynohash-mmpos.tgz) |
| Checksums | [SHA256SUMS](https://github.com/dynohash/dynohash/releases/latest/download/SHA256SUMS) |

Every file has a signature: the same link with `.minisig` on the end. All files are on the [latest release](https://github.com/dynohash/dynohash/releases/latest) page.

> [!IMPORTANT]
> Only download DynoHash from **dynohash.com** or **github.com/dynohash**. Anything else is not us.
> [How to spot a fake](https://dynohash.com/spot-a-fake/)

## Quick start

### Windows 11

1. Download `DynoHash-windows-x64-setup.exe`.
2. [Verify it](#verify-your-download).
3. Run it. It needs no admin rights.<br>
   Windows may warn you, because the file is not code-signed. If step 2 passed, click **More info**, then **Run anyway**.
4. Open DynoHash. Choose where to get paid. Press **Start mining**.<br>
   If Windows Defender removes it, see [If Windows Defender flags DynoHash](DEFENDER.md).
5. Open **Dyno** and press **Start the dyno pull**. It takes a few minutes.

**Command line instead?**

1. Unzip `dynohash-windows-x64.zip`.
2. Put your pool and wallet in `start-example.bat`.
3. Run it.

### Linux

AMD cards need the AMD ROCm HIP runtime. NVIDIA cards need the NVIDIA driver.

**.deb (Ubuntu)**

```sh
sudo apt install ./DynoHash-linux-amd64.deb
```

Then open DynoHash from your apps.

**AppImage**

```sh
chmod +x DynoHash-linux-x64.AppImage
./DynoHash-linux-x64.AppImage
```

Will not start? Install FUSE first (Ubuntu 24.04):

```sh
sudo apt install libfuse2t64
```

**Command line**

```sh
tar xzf dynohash-linux-x64.tar.gz
cd dynohash-*-linux-x64
./dynohash devices
./dynohash mine \
  --wallet YOUR_WALLET \
  --worker rig1 \
  --pool stratum+ssl://prl-us.kryptex.network:8048
```

### HiveOS

Make a flight sheet. Pick **Custom** as the miner, then **Setup Miner Config**:

- **Miner name:** `dynohash`
- **Installation URL:** `https://github.com/dynohash/dynohash/releases/latest/download/dynohash-hiveos.tar.gz`
- **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
- **Pool URL:** `stratum+ssl://prl-us.kryptex.network:8048`
- **Pass:** only if your pool wants one.
- **Extra config arguments:** optional, see [below](#extra-arguments-for-rigs).

Your wallet goes into a private file on the rig, never onto the command line.

Tested pools: Kryptex, F2Pool, HeroMiners, K1Pool, 2Miners, AlphaPool, PearlFortune, LuckyPool, JetskiPool, Minerlab, Rabid Pool, Linkrra, Skypool, Suprnova and Rellik Pool. Addresses and copy-ready settings: [dynohash.com/download/#pools](https://dynohash.com/download/#pools).

### mmpOS

Add a custom miner to a miner profile:

- **Download URL:** `https://github.com/dynohash/dynohash/releases/latest/download/dynohash-mmpos.tgz`
- **Coin:** Pearl
- **Pool:** `prl-us.kryptex.network:8048`, with TLS on
- **User:** `YOUR_WALLET.worker`
- **Extra arguments:** optional, see [below](#extra-arguments-for-rigs).

### F2Pool

F2Pool logs in with your F2Pool account name, not a wallet address. It pays to the PRL address set in your F2Pool account.

```sh
./dynohash mine \
  --pool stratum+tcp://pearl.f2pool.com:5500 \
  --wallet ACCOUNTNAME \
  --worker WORKERNAME
```

- DynoHash logs in as `ACCOUNTNAME.WORKERNAME`. Put only the account name in `--wallet`.
- **Windows command line:** the same options go in `start-example.bat`.
- **App:** choose **F2Pool** and type your F2Pool account name.
- **HiveOS:** Wallet = your F2Pool account name, template `%WAL%.%WORKER_NAME%`, Pool URL `stratum+tcp://pearl.f2pool.com:5500`, no password.

### Other coins

Pearl is the default. From 0.1.15 DynoHash mines four more.

**Zecnero (ZMR) on the processor, while the cards mine.** Off until you switch it on. No dev fee.

- **App:** open **Settings**, switch on **Mine on the CPU too** and paste your Zecnero address (it starts with `nu1`).
- **Command line and rigs:** add `--cpu --cpu-pool zecnero --cpu-wallet YOUR_ZMR_ADDRESS`. `--cpu-pool` takes a name
  (`zecnero`, `ariapool`, `suprnova` or `rabid`) or a pool address.
- It runs beside Pearl and Quantus. Beside NEB the processor does not mine in this version.

**NEB**, on NVIDIA cards (Windows and Linux) and on Radeon RX 9000 and AI PRO R9700 cards (Linux). From the command
line, HiveOS and mmpOS; not in the desktop app.

```
./dynohash mine --algo neb --pool stratum+tcp://NEB_POOL:PORT --wallet neb1... --worker NAME
```

- **The NEB data file** (16 MB) is inside every download. DynoHash checks it against the pool before it mines. You add nothing.
- **Pools:** copy-ready addresses of the NEB pools we tested: [dynohash.com/pools](https://dynohash.com/pools/).
- NEB's speed moves with the model the network uses. Judge it over an hour, not a minute.
- Mining Pearl and NEB on one card at the same time ("dual mining") ended with the NEB 1.1.0 fork and is gone from 0.1.15.

**Quantus (QUAN)**, on NVIDIA cards, from the command line. Tested on Kryptex, with your Kryptex account as the wallet;
a worker name there is letters and digits only.

```
./dynohash mine --algo quantus --pool stratum+ssl://qtc.kryptex.network:8049 --wallet YOUR_KRYPTEX_ACCOUNT --worker NAME
```

**Tenrai (TRAI)**, on NVIDIA RTX 30 series cards and newer, from the command line, with a `trai1...` address.

```
./dynohash mine --algo tenrai --pool stratum+ssl://trai.suprnova.cc:8686 --wallet trai1...
```

The payout guard covers every coin: a changed pool or address stops the run until you confirm it. Starting a coin for
the first time is not a change. [Why](#your-payout)

### Extra arguments for rigs

- `--autotune` lets DynoHash tune the cards. Rig packages do not tune without it.
- `--stats off` turns speed stats off.
- `--lan-dashboard` shows a read-only status page on your network, on port 13201.

## Verify your download

Do this before you run anything. It takes a minute.

**1. Check the checksum.** Download `SHA256SUMS` next to your file.

Windows (PowerShell):

```powershell
cd ~\Downloads
(Get-FileHash DynoHash-windows-x64-setup.exe).Hash
```

Find the same file name in `SHA256SUMS`. The two codes must match. Capital letters do not matter.

Linux:

```sh
cd ~/Downloads
sha256sum -c --ignore-missing SHA256SUMS
```

It must say "OK" after your file name.

**2. Check the signature.** Get [minisign](https://jedisct1.github.io/minisign/). Download the file's `.minisig` next to it. Then:

```sh
minisign -Vm <file> -P RWQKNwsiNKl9GGnY4LOinPmoCcLchlmduHDgROA2MmWJTXRUuPaZmPjv
```

It must say "Signature and comment signature verified".

> [!NOTE]
> minisign public key: `RWQKNwsiNKl9GGnY4LOinPmoCcLchlmduHDgROA2MmWJTXRUuPaZmPjv`<br>
> The same key is on [dynohash.com](https://dynohash.com/download/).

A check failed? Delete the file. Tell us: security@dynohash.com

## Supported cards

- **AMD Radeon AI PRO R9700** (gfx1201)
- **AMD Radeon RX 9000 series** (RDNA 4)
- **AMD Radeon RX 7000 series** (RDNA 3), including built-in Radeon 780M graphics
- **NVIDIA GeForce RTX 20 series** (tested on an RTX 2080)
- **NVIDIA GTX 10 series.** Works, but too slow to pay on Pearl.

More cards are being tested. Got another card? Try the [beta](https://dynohash.com/download/) and post your time slip.

Speed on our own R9700: 135 TH/s stock, up to 142 TH/s tuned at 300 W (DynoHash 0.1.2). Release 0.1.1 on Windows 11: 130 TH/s stock.
On our RTX 2080: about 69 TH/s at about 240 W.

Got a card that does not start, or a HiveOS or mmpOS rig? DynoHash checks every card the first time it runs
(see [card checks](#speed-stats-and-card-checks)). You can also [tell us how it runs](https://github.com/dynohash/dynohash/issues/new?template=card_test.yml).

## Details

### Dev fee

**Free at launch: 0% until March 1, 2027, then 2% by itself.** That is version 0.1.15 and newer; 0.1.14 and older take 2%.

- **The date is part of the program.** The free time ends at 2027-03-01 00:00 UTC. No server, pool or file can move the
  date or change either rate, and the change needs no update.
- **Until then nothing is taken**, and nothing is counted up for later.
- **From March 1, 2027: 2% of the work your pool accepts** on the card coins (Pearl, NEB, Quantus, Tenrai). For every
  98 shares' worth of work your pool accepts, the cards mine 2 shares' worth for DynoHash. Rejected or stale shares and
  time with your pool down add nothing. The count is saved, so a restart does not reset it.
- **Mining on the processor (Zecnero) has no dev fee.**
- **How it runs:** in short slices, usually a few seconds and never more than a minute, over a separate connection.
  The log marks each one when it opens and when it closes.
- **Where it goes:** always to DynoHash's own account or address, never yours. Pearl: the Kryptex pool
  (`prl-us.kryptex.network:8048`, TLS), whatever pool you use. Quantus: Kryptex (`qtc.kryptex.network:8049`, TLS).
  NEB and Tenrai: a pool of that coin, under DynoHash's own address with the worker name `fee`.
- **Fee pool down?** Your mining goes on. The fee work moves to later slices (10 minutes' worth at most).
- **No off switch.** No setting removes the fee or moves the date. A build that promises "no fee for ever" is a fake.
- **Nothing else.** The fee is the only thing we take.

These are normal connections that any network tool can see. `dynohash about` prints the fee and what DynoHash connects to.

Short version on our site: [Fee and privacy](https://dynohash.com/fee-and-privacy/)

### Speed stats and card checks

On by default. They help us make DynoHash faster for your card.

- **Sent:** card model, speed, power, temperature, fan, tune settings, and the DynoHash, driver and OS versions.
- **Never sent:** your wallet, pool login, worker name, computer name, user name, serial numbers or location.
- **Your IP address** is not stored or logged by our stats server.
- **How often:** at most once every 6 hours per rig, plus once after each dyno pull.
- **Kept:** 30 days after your rig last reports. Then deleted.
- **Shown in public:** only medians per card model on [The Strip](https://dynohash.com/the-strip/), once 5 rigs report that card.
  No single rig is shown.
- **Time slips are separate.** You choose to post each one.
  Your nickname is shown publicly with your time slip. Leave it blank to post as Anonymous.
- **Turn off:** in the app, Settings, then Speed stats and card checks. On the command line or a rig, add `--stats off`.
  The app's **View what's sent** button shows the last report.

**Card checks.** The first time DynoHash uses a card (per DynoHash version and driver), and whenever it cannot start a card,
it runs its own correctness check (the card's result against a CPU result) and a 60 second speed run. It then sends:

- DynoHash and OS version (numbers only), OS family (`windows`, `linux`, `hiveos`, `mmpos`).
- Card maker, model name, architecture, video memory and driver version.
- The result (`pass`, `fail` or `unsupported`), a short error code (for example `no_kernel`, `mismatch`, `oom`), and the speed and watts from the run.
- The same random install ID as speed stats.

Never sent: wallet, pool, worker name, IP address, computer name or paths. At most 20 checks per install per day.
Kept 90 days. It never slows mining. The app's **View what's sent** button shows the last check.
Off with the same switch: `--stats off`.

**Coin rate.** Whether speed stats are on or off, the app reads the current coin rate from api.dynohash.com about once an hour
and before each dyno pull, to show what your rig earns a day. That request sends nothing about you (no install ID, wallet, card
or settings); like any web request it shows our server your IP address, and it names the DynoHash version.

**Problem reports.** "Report a problem" builds a report on your PC, cleans out wallets, logins, names and addresses, and shows it
to you first. Only you send it. The exact format is
[the published schema](https://dynohash.com/stats-schema/cardcheck-v1.json).

<details>
<summary>Every field we send</summary>

- Report format version, DynoHash version, OS family and version.
- Driver or runtime version.
- For each card: maker, model name, architecture (for example `gfx1201`) and video memory in GB.
- The coin, and for each card: speed (10-minute average), watts, TH/W, hot spot and memory temperature, fan speed.
- Tune settings (power %, voltage offset, clocks, work size) and whether the dyno pull chose them.
- The share of rejected or stale shares, and error codes (codes only: no text, no file paths).
- A random install ID, made at install, to count each rig once. It is stored only as a one-way hash.
  It changes when you reinstall.

Sent over HTTPS to `api.dynohash.com` only. The server accepts only the fields in
[the published schema](https://dynohash.com/stats-schema/v1.json). If a report fails, mining carries on.

</details>

### Tuning (the dyno pull)

- The dyno pull is for AMD cards. NVIDIA cards are not tuned.
- It tests the card's power limit, voltage and work size.
- It keeps only settings where every share passes a check on your CPU.
- It saves the result for that card and that driver. A new driver needs a new dyno pull.
- It searches the core voltage until a step fails or gains under 0.5%, then backs off two notches.
- While you mine, it backs off at the first error. After 24 clean hours it tries one small step deeper, never past what the dyno pull proved.
- When DynoHash stops, your card goes back to stock.
- **Levels:** Street (quiet, fan up to 65%), Track (the default: the most profit, no fan limit; your temperature limit still protects the card), Nitrous (the most stable power after tuning, no fan cap).
- On Linux, card tuning needs root rights. Without them DynoHash mines at stock settings.

Stop DynoHash with **Stop mining**, Ctrl+C or `dynohash stop`. If it was force-closed, the next start puts the card back first.

### Your payout

- DynoHash pays the pool and wallet you choose. It never holds your coins.
- The first run remembers your pool and wallet. If they change later, DynoHash stops and asks.
  In the app, you confirm the new address on screen. On the command line, run once with `--confirm-payout`.

### Updates

- **The app** finds new versions and installs signed updates.
- **The command line** checks once a day and says so in the log. It never replaces itself.
  The check sends nothing about you. Add `--no-update-check` to turn it off.
- **Rigs** do not update themselves. Point the flight sheet (HiveOS) or profile (mmpOS) at the new package and apply it.

### Command line

- `dynohash devices` lists your cards and their numbers.
- `dynohash mine --help` shows every mining option.
- `dynohash tune --quick` runs the dyno pull, in about 5 minutes.
- `dynohash stop` stops a running miner. The cards go back to stock.
- `dynohash restore` puts any tuned card back to stock.
- `dynohash about` shows the version, the fee and what DynoHash connects to.

## Security

- Official downloads only: **dynohash.com** and **github.com/dynohash**.
- Every file has a SHA-256 checksum in `SHA256SUMS` and a minisign signature.
- We never ask for your seed phrase, private keys, passwords, remote access or money.
- Found a problem? Email security@dynohash.com. See [SECURITY.md](SECURITY.md).
- [How to spot a fake](https://dynohash.com/spot-a-fake/) · [Security](https://dynohash.com/security/)

## Help

- Windows Defender flagged DynoHash? [What to do](DEFENDER.md).
- Something broke? [Report a bug](https://github.com/dynohash/dynohash/issues/new?template=bug_report.yml).
- Tested a card? [Share your numbers](https://github.com/dynohash/dynohash/issues/new?template=card_test.yml).
- Anything else: support@dynohash.com

[dynohash.com](https://dynohash.com) · [The Strip](https://dynohash.com/the-strip/) · [Spot a fake](https://dynohash.com/spot-a-fake/) · [Fee and privacy](https://dynohash.com/fee-and-privacy/) · [Changelog](CHANGELOG.md)

<sub>This repo holds releases, docs and issues. The miner's source code is not public.</sub>

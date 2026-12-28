![DynoHash. Turn your GPU into crypto, at full speed.](.github/assets/banner.png)

**Earn real crypto with your GPU.** Plug and play. Built to be the fastest.

DynoHash mines Pearl (PRL) on your graphics cards and tunes them for more speed. It also mines Quantus, NEB, Tenrai,
PowMachina and TCASH, and Zecnero on your processor while the cards work.

**[Download](#download)** · [Quick start](#quick-start) · [Verify your download](#verify-your-download) · [dynohash.com](https://dynohash.com)

## Why DynoHash

- **Dyno pull.** One button tunes your card. It keeps only settings that stay stable.
- **Time slips.** Every dyno pull ends with a slip: your speed before and after.
- **The Strip.** Real speeds from real rigs, card by card. [See The Strip](https://dynohash.com/the-strip/)
- **Plug and play.** Install it. Choose where to get paid. Press **Start mining**.
- **More than one coin.** Pearl, Quantus, NEB, Tenrai and PowMachina in the app, TCASH from the command line, and
  Zecnero on the processor at the same time. [How](#other-coins)

On our own R9700 it went from 106 TH/s at our first build to 142 TH/s tuned today, on Linux. On an RTX 2080, from about 41 to about 69 TH/s.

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
3. Run it. Windows asks for administrator rights: DynoHash installs in Program Files.<br>
   Windows may warn you, because the file is not code-signed. If step 2 passed, click **More info**, then **Run anyway**.
4. Open DynoHash. Pick a coin, paste your wallet and press **Start mining**. With the field empty, your cards mine for DynoHash until you enter one.<br>
   Once a wallet is in, DynoHash opens at sign-in and starts mining (two switches in Settings).<br>
   If Windows Defender removes it, see [If Windows Defender flags DynoHash](DEFENDER.md).
5. Open **Dyno** and press **Start the dyno pull**. It takes a few minutes.

**Command line instead?**

1. Unzip `dynohash-windows-x64.zip`.
2. Open the start file of your coin in an editor, for example `start-pearl.bat`. Put your wallet in place of `YOUR_WALLET`.
3. Run it.

### Linux

AMD cards need the AMD ROCm HIP runtime. NVIDIA cards need the NVIDIA driver 525 or newer (RTX 50 cards: 570).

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
- **Installation URL:** `https://github.com/dynohash/dynohash/releases/download/v0.1.16/dynohash-0.1.16.tar.gz`<br>
  Use the link with the version in it: HiveOS does not download the same link twice.
- **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
- **Pool URL:** `stratum+ssl://prl-us.kryptex.network:8048`
- **Pass:** only if your pool wants one.
- **Extra config arguments:** optional, see [below](#extra-arguments-for-rigs).

Your wallet goes into a private file on the rig, never onto the command line.

The 13 tested Pearl pools, with addresses and copy-ready settings: [dynohash.com/pools](https://dynohash.com/pools/).

### mmpOS

Add a custom miner to a miner profile:

- **Download URL:** `https://github.com/dynohash/dynohash/releases/download/v0.1.16/dynohash-mmpos-0.1.16.tgz`
- **Coin:** Pearl
- **Pool:** `prl-us.kryptex.network:8048`, with TLS on
- **User:** `YOUR_WALLET.worker`
- **Extra arguments:** optional, see [below](#extra-arguments-for-rigs).

### F2Pool

F2Pool logs in with your F2Pool account name, not a wallet address. It pays to the PRL address set in your F2Pool account.
Put only the account name where the wallet goes: DynoHash logs in as `ACCOUNTNAME.WORKERNAME`.

```sh
./dynohash mine --pool stratum+tcp://pearl.f2pool.com:5500 --wallet ACCOUNTNAME --worker WORKERNAME
```

In the app, choose **F2Pool**. On HiveOS the account name is the Wallet, with the template `%WAL%.%WORKER_NAME%` and no password.

### Other coins

Pearl is the default. DynoHash mines six more.

**Zecnero (ZMR) on the processor, while the cards mine.** Off until you switch it on. No dev fee.

- **App:** open **Settings**, switch on **Mine on the CPU too** and paste your Zecnero address (it starts with `nu1`).
- **Command line:** add `--cpu --cpu-pool zecnero --cpu-wallet YOUR_ZMR_ADDRESS`. `--cpu-pool` takes a name
  (`zecnero`, `ariapool`, `suprnova` or `rabid`) or a pool address.
- **Rigs:** put the address in a private file on the rig (mode `0600`) and use `--cpu-wallet-file FILE` in its place.
- It runs beside every coin of the cards.

**NEB**, on NVIDIA cards (Windows and Linux) and on Radeon RX 9000 and AI PRO R9700 cards (Linux). In the app, on the
command line, HiveOS and mmpOS.

```
./dynohash mine --algo neb --pool stratum+tcp://NEB_POOL:PORT --wallet neb1... --worker NAME
```

- **The NEB data file** (16 MB) is inside every download. DynoHash checks it against the pool before it mines. You add nothing.
- **Pools:** copy-ready addresses of the NEB pools we tested: [dynohash.com/pools](https://dynohash.com/pools/).
- NEB's speed moves with the model the network uses. Judge it over an hour, not a minute.

**Quantus (QTC)**, on NVIDIA cards and on Radeon RX 9000 and AI PRO R9700 cards, in the app and on the command line.
Tested on Kryptex, with your Quantus wallet (`qz...`) or Kryptex username; a worker name there is letters and digits only.

```
./dynohash mine --algo quantus --pool stratum+ssl://qtc.kryptex.network:8049 --wallet YOUR_KRYPTEX_ACCOUNT --worker NAME
```

**Tenrai (TRAI)**, on NVIDIA RTX 30 series cards and newer, Radeon RX 6600 and newer and the AI PRO R9700, in the app and on
the command line, with a `trai1...` address.

```
./dynohash mine --algo tenrai --pool stratum+ssl://trai.suprnova.cc:8686 --wallet trai1...
```

**PowMachina (POWM)**, on NVIDIA RTX 30 series cards and newer, in the app and on the command line: `--algo powmachina`, a
`powm1...` address and the coin's own server, `stratum+tcp://stratum-1.powmachina.com:7699`.

**TCASH (TCSH)**, on the same NVIDIA cards and on Radeon RX 7900, RX 9070 and AI PRO R9700, from the command line only:
`--algo tcash`, a `tcu1...` address and the coin's own pool, `stratum+tcp://pool.tcash.one:3334`.

The [payout guard](#your-payout) covers every coin. Starting a coin for the first time is not a change.

### Extra arguments for rigs

- `--autotune` lets DynoHash tune the cards. Rig packages run no dyno pull without it.
- `--mem-clock stock` leaves the memory clock alone. Without it RTX 30, 40 and 50 cards mine Pearl and Quantus with the memory
  at 810 MHz, unless DynoHash's check finds the card more than 10% slower there; a memory clock set in the rig OS stays.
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

- **AMD Radeon AI PRO R9700** and **RX 9000 series** (RDNA 4)
- **AMD Radeon RX 7000 series** (RDNA 3), including built-in Radeon 780M and 760M graphics
- **AMD Radeon RX 6000 series** (RX 6600 to 6900). Much slower.
- **NVIDIA GeForce RTX 20, 30, 40 and 50 series**
- **NVIDIA GTX 16 series, CMP 30HX, T400 to T2000 and Tesla V100.** Much slower.
- **NVIDIA GTX 10 series.** Works, but too slow to pay on Pearl.

Speeds by card: [dynohash.com/cards](https://dynohash.com/cards/). DynoHash [checks every card](#speed-stats-and-card-checks) the first time it runs.

## Details

### Dev fee

**Free at launch: 0% until March 1, 2027, then 2% by itself.** That is version 0.1.15 and newer; 0.1.14 and older take 2%.

- **The date is part of the program.** The free time ends at 2027-03-01 00:00 UTC. No server, pool or file can move the
  date or change either rate, and the change needs no update.
- **Until then nothing is taken**, and nothing is counted up for later.
- **From March 1, 2027: 2% of the work your pool accepts** on the card coins (Pearl, NEB, Quantus, Tenrai, PowMachina, TCASH). For every
  98 shares' worth of work your pool accepts, the cards mine 2 shares' worth for DynoHash. Rejected or stale shares and
  time with your pool down add nothing. The count is saved, so a restart does not reset it.
- **Mining on the processor (Zecnero) has no dev fee.**
- **How it runs:** in short slices, usually a few seconds and never more than a minute.
  The log marks each one when it opens and when it closes.
- **Where it goes:** always to DynoHash's own account or address, never yours. Pearl: a separate TLS connection to Kryptex
  (`prl-us.kryptex.network:8048`, then five more of its servers, then three of HeroMiners), whatever pool you use.
  Quantus: Kryptex (`qtc.kryptex.network:8049`, TLS). NEB: with SSL pools only, a second login on your own connection; with a
  plain pool among yours, a TLS connection to 2Miners or Rellik Pool. Tenrai, TCASH and PowMachina: your own pool or server.
- **Fee pool down?** Your mining goes on. The fee work moves to later slices (10 minutes' worth at most).
- **No off switch.** No setting removes the fee or moves the date. A build that promises "no fee for ever" is a fake.
- **No wallet yet?** With none (an empty field in the app, `--to-fee` on the command line) your cards mine for DynoHash
  until you enter yours. After 12 hours the app pauses and asks.
- **Nothing else.** With your wallet in, the fee is the only thing we take.

These are normal connections that any network tool can see. `dynohash about` prints the fee and what DynoHash connects to.

Short version on our site: [Fee and privacy](https://dynohash.com/fee-and-privacy/)

### Speed stats and card checks

On by default. They help us make DynoHash faster for your card.

- **Sent:** the coin, the card's maker, model, chip type and video memory, speed, power, temperature, fan, the share of
  rejected or stale shares, the level, tune settings and limits, the newest dyno pull, your pool's host name (no port, no
  login), PCIe link, throttle reason, driver error codes, how DynoHash controls the card, whether another program computes on
  it, and the DynoHash, driver and OS versions. Speed reports cover Pearl for now; a run of another coin sends none.
- **Never sent:** your wallet, pool login, worker name, computer name, user name, serial numbers or location.
- **Your IP address** is not stored or logged by our stats server.
- **How often:** after the first 10 minutes of mining, then at most once an hour per rig, plus once when a new tune has
  mined 10 minutes and once after a "Test my card" run.
- **Kept:** 30 days after your rig last reports, its results lose the install ID, any nickname and the pool's name. The card
  result itself stays: card model, coin, speed, power, temperature, tune settings, driver, OS and DynoHash version.
- **Shown in public:** only medians per card model on [The Strip](https://dynohash.com/the-strip/), once 5 rigs report that card.
  No single rig is shown.
- **Time slips are separate.** You choose to post each one.
  Your nickname is shown publicly with your time slip. Leave it blank to post as Anonymous.
- **Turn off:** in the app, Settings, then Speed stats and card checks. On the command line or a rig, add `--stats off`.
  The app's **View what's sent** button shows the last report.

**Card checks.** The first time DynoHash uses a card (per DynoHash version and driver), and whenever it cannot start a card,
it runs its own correctness check (the card's result against a CPU result) and a 60 second speed run. It then sends the
DynoHash and OS version and the OS family, the card's maker, model name, architecture, video memory and driver version,
the result (`pass`, `fail` or `unsupported`), a short error code (for example `no_kernel`), for a failed card the driver's
own error name (never its message), the speed and watts from the run, and the same random install ID as speed stats
([exact format](https://dynohash.com/stats-schema/cardcheck-v2.json)).

Never in it: wallet, pool, worker name, IP address, computer name or paths. At most 20 checks per install per day.
After 90 days a check loses its install ID; the card's result stays. A NEB run sends none. Off with the same switch: `--stats off`.

**Coin rates.** With speed stats on or off, the app reads the coin rate from api.dynohash.com about once an hour and before each
dyno pull, to show what your rig earns a day, and The Strip when it offers to post a time slip. With **Mine what pays most** on (app
Settings; on from the start) and a wallet saved for at least two of Pearl, Quantus and NEB, the coin you chose among them, DynoHash
also reads their pay rates every 10 minutes, and The Strip for a coin your rig has not measured yet. It can move to the coin that
pays more after power, and first tries a coin whose speed is not known yet for 10 minutes. These requests name at most a coin and
the DynoHash version, nothing about you; like any web request they show our server your IP address.

**Starting settings.** With speed stats on, an NVIDIA card on the built-in Track level asks api.dynohash.com at the start for
newer settings, naming its maker, model and chip type, the coin and the DynoHash version.

**Problem reports.** "Report a problem" builds a text on your PC, takes out wallets, logins, names and addresses, and shows it
to you. The app never sends it: you copy it or e-mail it yourself.

**Crash logs.** "Send crash logs to help fix problems" in Settings (`--diag-send on`) is off until you turn it on. After a graphics
card error DynoHash then sends us its logs and the facts about your cards and system, with wallets, logins, names and
addresses taken out: at most 3 a day, deleted after 30 days, shared with no one.

**Every field we send** is in [the published schema](https://dynohash.com/stats-schema/v1.json), and `dynohash stats` prints your
last report. Error codes are codes only: no text, no file paths. The random install ID is made at the first run, to count each
rig once; our server stores it only as a one-way hash. It stays after an update or a reinstall; `dynohash stats --new-id` makes
a new one. Reports go over HTTPS to `api.dynohash.com` only. If one fails, mining carries on.

### Tuning (the dyno pull)

- The dyno pull is for AMD and NVIDIA cards.
- It tests the card's power limit and, depending on the card, its core voltage, core clock and work size.
- It keeps only settings where every share passes a check on your CPU.
- It saves the result for that card, driver and DynoHash version. After a driver or DynoHash update, run it again: the
  saved result is not used any more.
- While you mine, it backs off at the first error. It never goes deeper by itself.
- When DynoHash stops, your card goes back to stock, or to your own power limit and offset if it had one.
- **Levels:** Street (the least power, best TH/W), Track (the default: the most profit), Nitrous (the most stable power after tuning). No level limits the fan; your temperature limit still protects the card.
- A NEB run uses no dyno pull, no level and no memory clock setting. The power, fan and temperature limits you set hold there too.
- On Linux, card tuning needs root rights. For the R9700 the group `dynohash` is enough: the .deb makes it, you add yourself
  with `sudo usermod -aG dynohash $USER`, then log out and in. Without either, DynoHash mines at stock settings.

Stop DynoHash with **Stop mining**, Ctrl+C or `dynohash stop`. If it was force-closed, the app puts the card back at its next start; on the command line run `dynohash restore`.

### Your payout

- DynoHash pays the pool and wallet you choose. It never holds your coins.
- The first run remembers your pool and wallet. If they change later, DynoHash stops and asks.
  In the app, you confirm the new address on screen. On the command line, run once with `--confirm-payout`.

### Updates

- **The app** finds new versions and installs signed updates.
- **The command line** checks once a day and says so in the log. It never replaces itself.
  The check sends nothing about you. Add `--no-update-check` to turn it off. A NEB run does not check yet.
- **Rigs** do not update themselves. Point the flight sheet (HiveOS) or profile (mmpOS) at the new package and apply it.
  Before it first starts a version, a rig compares the program with the signed checksum list on dynohash.com and does not start
  one that does not match. If the rig cannot read or check the list, it says so and mines on, but without `dynohash-fp8`, the
  program RTX 50 cards use once Pearl has moved to FP8: that one never runs unchecked. `DYNOHASH_VERIFY=off` turns the check off.

### Command line

- `dynohash devices` lists your cards and their numbers.
- `dynohash mine --help` shows every mining option.
- `dynohash tune --quick` runs the short dyno pull, about 6 minutes a card.
- `dynohash stop` stops a running miner and puts the cards back.
- `dynohash restore` puts back any card a DynoHash run left changed.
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

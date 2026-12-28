# Changelog

Every release is listed here, newest first.
Downloads are in the [README](README.md#download) and on the [releases page](https://github.com/dynohash/dynohash/releases).

## 0.1.16 (2026-12-26)

- **Every coin in the app.** Pearl, Quantus, Neb, Tenrai and PowMachina are buttons on the first screen and the first
  choice in Settings. Paste a wallet and the app knows its coin; press Start and it mines on a pool that is already
  chosen: Kryptex for Pearl and Quantus, 2Miners for Neb, Suprnova for Tenrai, the coin's own servers for PowMachina. The
  other tested pools are in Settings, and so is your own pool's address. A wallet you saved for one coin stays when you
  switch to another, and your cards mine the coin you chose last unless "Mine what pays most" moves them. A Kryptex username
  mines Pearl or Quantus. The app offers only the coins your cards can mine, checks every address with the miner's own
  rules, and shows each speed in the coin's own unit. Where a live price is known for a coin it shows what you earn; for a
  coin without one it says so. Until now the app mined Pearl only: another coin took the command line.
- **Mining in two steps.** The first screen has one field and one big button: paste your wallet (or type your
  Kryptex username) and press Start mining. The whole address is shown back beside the button, and an address with a
  typo is refused before anything starts. No wallet yet? Leave the field empty and press Start: until you enter one,
  what the card mines goes to DynoHash, and the Run page says so. The coins are buttons above the field; testing the card and
  another pool are the small buttons below. A rig that already mines without a wallet opens on the Run page.
- **“Mine what pays most” is back.** One switch in the app's Settings, on from the start: it compares Pearl, Quantus and Neb,
  those you have entered a wallet for, and only when the coin you chose is one of them. Every 10 minutes the miner asks
  DynoHash's server for the pay rates, and it moves when another coin pays at least 5% more after power in two checks in a
  row. A coin whose speed is not known yet is first mined for 10 minutes to measure it; then one check decides. Without a
  price for a coin it does not move to it (Quantus has no price yet). A coin that cannot start is left again and rests for a
  week, or for a day when only its pool was away or your cards have mined it before. A limit you change while it mines holds
  on the next coin too. With Tenrai or PowMachina chosen, or with one wallet, the coin never moves. On the command line
  `--auto-switch` does nothing by itself.
- **New coin: PowMachina (POWM) on NVIDIA cards, RTX 30 series and newer.** In the app, and on the command line with
  `--algo powmachina` (also `powm`) and a `powm1q...` address. Every share is checked on the processor before it is sent. There
  is no pool in between: the coin's own servers `stratum+tcp://stratum-1.powmachina.com:7699` and
  `stratum+tcp://stratum-2.powmachina.com:7699` take your address, and the coin's network pays it once a day from 0.05
  POWM. Its dev fee is the same as for the other coins of the cards: 0% until March 1, 2027, then 2%.
- **Tenrai on Radeon cards.** RX 6600 to 6950, RX 7600 to 7900, RX 9060 to 9070 and the AI PRO R9700 mine Tenrai now, in the app
  and with `--algo tenrai`. On an AI PRO R9700 a run of ten and a half minutes at a pool measured 4.21 MH/s at 299 W: 1,279 shares
  accepted, none rejected, 27 late. On Windows it needs nothing but AMD's graphics driver. On Linux it needs AMD's OpenCL package,
  and says so when that is missing.
- **Quantus and Tenrai on more NVIDIA cards.** Quantus mines on the RTX 40 series, the GTX 16 series and the desktop RTX 3080
  and 3090 too, and Tenrai on the desktop RTX 3080 and 3090.
- **Quantus and Tenrai load with older NVIDIA drivers.** They stopped at the start unless the driver was one of the newest. Now
  Pearl, Quantus, Neb, Tenrai, PowMachina and TCASH start with driver 525 or newer, on RTX 50 cards with 570 or newer. Tried
  with the drivers 535, 550, 570 and 580.
- **Each coin has its own card settings.** Quantus and PowMachina ran on Pearl's clocks, which hold back the two parts of
  the chip that Pearl does not need. On an RTX 5080, measured on two cards: PowMachina 609 to 917 kH/s, now at 193 W;
  Quantus Street 494.10 and 494.48 MH/s at 162.8 and 155.9 W (core lock 2100 MHz), Track 642.21 and 641.23 MH/s at
  232.8 and 237.1 W (2700 MHz), Nitrous 682.3 and 682.7 MH/s at 284.2 and 288.6 W (2870 MHz fallback; the 3000 MHz pool
  proof lost 2 stale shares), all with +375 MHz offset and 810 MHz memory on the official kernel. PowMachina Street was measured too: 876 kH/s at 177 W. A dyno pull saved
  for Pearl is no longer put on a card that mines another coin.
- **New coin: TCASH (TCSH, Equihash (200,9) with BLAKE3) on the command line.** `--algo tcash` (also `tcsh`) mines
  the new TCASH network on NVIDIA cards (RTX 30 series and newer) and on Radeon RX 7900, RX 9070 and AI PRO R9700 cards,
  with CPU verification of every proof before it is sent, and its speed shows
  in Sol/s. Use `--pool stratum+tcp://pool.tcash.one:3334` (the coin's own plain pool) and `--wallet-file` with the
  one-line unified address (167 characters, `tcu1...`). The dev fee is 0% until March 1, 2027 and 2% after, always on
  the pinned TCASH fee account (`DYNOHASH_TCASH_FEE_ADDRESS` must equal it); no user wallet or pool login is a fee
  fallback. Every accepted share is checked by the CPU Equihash verifier (from the pinned MIT/Apache Rust crate).
  On an RTX 5080 a 60-second bench measured 46.82 Sol/s at 141 W and 65 °C; holding memory at 810 MHz cut it
  to 11.81 Sol/s, so the built-in Track level is the driver's own clocks with full memory. TCASH leaves the automatic
  810 MHz memory hold out and the memory rate guard compares it in its own Sol/s unit, per coin. TCASH is
  command-line only for now, until it is faster. No price exists yet, so no earnings are shown.
- **z0 on the command line.** `--algo quantus` with a z0 pool (`--pool quic://HOST.z0.network:PORT`) and your `z01...` address
  mines z0, on the rig's first NVIDIA card. The Quantus reward of the blocks found there goes to the z0 project, not to you.
  There is no dev fee on it in this version; from March 1, 2027 on it needs a newer one.
- **Three saved card profiles.** After a dyno pull, choose Fastest, Balanced or Efficient for each card on the Levels screen. The next start says so on the Run screen and first tests the choice against the default: about ten minutes a card, twenty when the two are nearly the same. A choice that is both slower and less efficient is not used. The test runs again when the last one is older than 30 days, when the driver has changed, or when the choice lost it.
- **What was made for Pearl stays with Pearl.** In the app, dyno pulls, card settings such as clocks and voltage, backup pools
  and NOCK are for Pearl; the Dyno and Card settings pages say so while another coin runs. Your limits for fan, temperature
  and power hold for every coin.
- **Neb takes backup pools.** Name them with more `--pool` addresses or `--backup-pool`; when a pool is down, Neb mines on the
  next one. The payout guard watches them like Pearl's: a changed backup pool needs `--confirm-payout` once. A certificate you pin with `--tls-pin` holds for every one of them.
- **Neb looks after your card and your PC like the other coins.** A Neb run keeps the PC awake while it mines, shows watts,
  temperature and fan, and holds the limits you set. A limit a card cannot take is named, and the card mines on without it. If you
  set a temperature at which a card must rest (`--gpu-off-temperature`, off until you set it), a card that reaches it rests and
  comes back when it has cooled down. When you stop, the card has its own power limit and fan back, and after a forced kill
  the next Neb start puts the cards back as they were, clocks and voltage too (on HiveOS and mmpOS run `dynohash restore` for
  those two). In the app a changed limit starts the Neb run again; Neb has no Street, Track or Nitrous yet.
- **Zecnero on the processor beside Neb.** "Mine on the CPU too" in the app and `--cpu` on the command line work while the
  cards mine Neb, too.
- **`--pool auto` picks the pool.** For Pearl and Neb, DynoHash takes a pool from its own list and moves to the next one when it
  is down; on Pearl it starts with the one that mined last time. It needs your wallet as the login, not an account name, and no
  other pool beside it.
- **A pool that takes no shares is left for the backup.** A pool that handed out jobs but refused every share, or hung up again
  and again, kept the rig for good, because every new connection started the count anew. Now DynoHash moves to the next pool when
  one has taken no share for 10 minutes and in that time refused 10 or more, stopped sending jobs or hung up 3 times. It tries
  the main pool again after 10 minutes, and later each time that pool takes no shares again (at most 6 hours later).
- **RTX 50 cards follow Pearl to FP8 by themselves.** Pearl plans a new kind of work, FP8; it has no date yet. The packages
  bring the program for it, `dynohash-fp8`. When your pool sends FP8 work, an RTX 50 card goes over to it without a restart;
  until then that program is not started. `--fp8 <path>` names another file, `--fp8 off` leaves it out. Other cards cannot do
  that work: they rest while the pool sends it, the card says why, and they mine again when it sends today's work.
- **A proxy for the pools, and mining windows, on the command line.**
  `--proxy <host:port>` sends every pool connection through a SOCKS5 proxy: the main pool, backup and per-card pools, the
  pools of `--pool auto`, the processor's pool (`--cpu`) and the fee connection, for Neb too. A Quantus run on a z0 pool
  cannot use a proxy: the start refuses `--proxy` there and says why. Look-ups that are not mining (new version, speed
  stats, coin rates) do not go through it.
  `--schedule HH:MM-HH:MM` (repeatable) mines only in those local wall-clock windows; outside them the
  cards rest while the process and local API stay up. An overnight window such as `22:00-06:00` runs past midnight.
  Neb does not use `--schedule` yet and mines all day.
- **A start file for every coin but TCASH in the command-line packages.** `start-pearl`, `start-quantus`, `start-neb`, `start-tenrai`,
  `start-powmachina` and `start-pearl-and-zecnero` (`.bat` on Windows, `.sh` on Linux) replace the one `start-example`. Put your
  wallet in place of `YOUR_WALLET`, save, and start it: it mines at once, with no speed test first.
- **`YOUR_WALLET` is refused.** A pool takes that word like any other name and pays nobody for it. A start line that still has an
  example word where the wallet belongs now ends with one line that says what to put there.
- **Stable exit codes for a supervising HiveOS, systemd or Docker.** `dynohash mine --exit-on-error` ends the run on an
  unrecovered GPU failure: 70 for a GPU/driver fault, 72 for a frozen driver call and 75 for no usable GPU. The default
  remains in-process recovery, so the other cards keep mining; `--help` and the README document the contract. Neb does not use
  `--exit-on-error` yet. A PC-activity pause uses 73, separate from the missing-GPU code.
- **Optional remote computer power control.** `--remote-control [ADDR:PORT]` starts a separate, token-checked API with only
  restart and shutdown. It is off by default, and the ordinary local API and read-only LAN dashboard stay unchanged. The
  per-run token is written to `remote_control.json` in the state folder. Without an address it listens on every network
  connection of the PC, port 13202, and the token travels unencrypted: use it only in a network you trust.
- **Diagnostics in one ZIP.** The About screen has a new button, Save diagnostics zip: one file with the logs and card facts, with wallets, logins, names and addresses taken out. The file stays on your computer; nothing is sent.
- **DynoHash does not mine with a changed or damaged GPU program.** It checks the GPU programs and the dev-fee addresses sealed
  inside it when it opens them. If one is not as it was released, it does not mine with it and tells you to download a good copy
  from https://dynohash.com/download/.
- **From no wallet to your own without an extra switch.** After runs with `--to-fee` (no wallet: DynoHash is paid) the payout
  guard took your first own wallet for a change behind your back and stopped with "PAYOUT CHANGED" until `--confirm-payout`.
  Your first wallet is now recorded like on a first run. Every later change is refused as before, backup pools and
  `--card-pool` addresses included, and now another `--proxy`, another `--tls-pin` or another wallet in a `--card-pool` too: the
  run stops with "PAYOUT CHANGED" (exit code 5) until you start once with `--confirm-payout`. `--to-fee` also says in the
  log and in `--help` that the run pays DynoHash, not you.
- **Without a wallet, a run mines to DynoHash's account for the coin it mines.** `--to-fee` gave every coin the account
  for Pearl, which the pools of the other coins do not know.
- **Root keeps its records in a folder of its own (Linux).** When root mined with a folder that another account of the same
  computer can change (`sudo -E`, or a `--state-dir` in somebody's folder), the payout record, the tunes and the fee's bookkeeping
  lay there too. Root now keeps them in a folder that only root can change: root's home with `sudo -E`, one under
  `/var/lib/dynohash` for such a `--state-dir`. DynoHash starts as before and says once where they are and how to take over the ones
  you have. In a container (Docker, Podman, Kubernetes) nothing changes: the folder you mount is used, whoever it belongs to. A log
  file and a report may be in any folder.
- **Problem reports remove short pool passwords and the wallets of every coin.** The outbound scrubber now masks known card
  pool passwords even when they are shorter than four characters and recognizes the wallets of Tenrai, Quantus,
  PowMachina, Z0 and TCASH, including wallets not listed in Settings.
- **The start may ask DynoHash for newer settings.** With speed stats on, an NVIDIA card that mines on the built-in Track level
  asks `https://api.dynohash.com/v1/basetune` at the start for newer settings for its model. The request names the card, the coin
  and the DynoHash version, and like any web request it shows your IP address. Your own limits and levels always win.
  `--stats off`, or the switch in Settings, turns it off.
- **New pool addresses:** Kryptex for Quantus (eight servers) and the encrypted port of 2Miners for Neb (three servers).
- **Pools, wallets and cards put right.** K1Pool asks for an account now: your login there is the Kr wallet of your K1Pool
  account. If you mine there with a coin address, you keep mining, and one line in the app and in the log tells you about it.
  K1Pool left the list of Neb pools, and two closed Pearl pools are gone: Minerlab and Rellik's Pearl server. A saved one still
  opens. A wrong Neb address is refused before anything starts, and the app offers Neb only when a card can mine it. "Mine only
  when this PC is idle" works with Neb too, and the app no longer ends a miner that waits for that. Quantus shows its right
  letters, QTC; earlier versions wrote QUAN. The backup server of the Neb dev fee is Rellik Pool instead of K1Pool.
- **Tenrai starts sooner.** The check of the 2 GiB table before the first hash takes under a second instead of 8 to 9, and 16 MB of
  the PC's memory instead of 4 GB. This is for NVIDIA cards too.
- **A calm screen while mining.** The facts of every single share (job, nonce) go to the diagnostic log only. On a fast coin they
  filled the screen with two long lines a second.
- **mmpOS shows every coin at its real speed.** mmpOS got the speed of Quantus, Tenrai and PowMachina in Pearl's unit, showed 0.00
  and restarted the miner again and again. Every coin now goes in its own unit.
- **HiveOS reads extra arguments on every line.** Of extra config arguments written on several lines only the first line was used.
- **"Mine only when this PC is idle" always comes back.** If the pool closed the connection in the very moment you touched the PC, the
  app took the run for a failed one and did not start mining again when you left.
- **`dynohash stop` is patient with a busy computer.** A miner that was slow to answer was taken for a stopped one: the command
  said "no running miner" and removed the file it is stopped with, while the miner went on. Now it asks again for 20 seconds; if
  no answer comes it says so, changes nothing and exits 1. `--kill-after` also ends a miner that answered at first and
  then hangs while it stops; one that gives no answer at all is left alone, so end that one yourself. A new start or
  `dynohash restore` leaves the cards of such a busy miner alone. The command also finds and stops a Neb run now; it said "no
  running miner" while the cards mined on.
- **A level keeps your own fan limit.** Street, Track or Nitrous in the app threw away a fan limit you had set.
- **A card keeps the temperature you hold it at.** A new fan or power limit for a card in the app took away the card's own
  temperature guard until the next start.
- **Each coin has its own dev-fee count.** Every coin but Neb shared Pearl's file in the state folder. The fee itself is as
  before: 0% until March 1, 2027, then 2%.
- **A card with a pool of its own (`--card-pool`) mines there from the first moment.** While the rig started, such a card worked
  for the rig's pool for a few seconds, and what it found then was lost. Its password may hold commas now, as in `x,d=1024`: the
  miner refused to start with one.
- **Neb: a share the pool never answers no longer stops the count.** One answer that did not come held up every share behind it
  until the next connection: the pool went on paying, but the accepted shares on the screen and the dev fee's bookkeeping stood
  still. Every answer is now matched to its own share, and a share without one is given up after ten minutes, with a line in the log.
- **The Neb line in the log shows the whole minute.** It showed only the last ten seconds, so a block that brought a new model
  could make it read half the card's speed.
- **Neb waits for its pool.** A Neb start that reached none of its pools ended the miner, and the app left it at that: some
  minutes without internet could stop a rig for good. A start now asks its pools again until one answers, at most a minute
  apart, and the app's watchdog leaves a rig without a pool alone for half an hour before it starts the miner again.
- **Neb: a card that keeps failing stays out.** When the app's watchdog leaves a card out for the rest of the session, a Neb run
  leaves it out too, like the other coins. Until now it mined on it again.
- **Neb loop and status repairs.** A reconnect does not mine the old job for one extra pass. A rate and its
  `/api/summary` rows now name the network model, fee link losses are separate from dropped fee shares,
  and the status line says why the fee is waiting. `--algo neb_tess` without a fallback stops with the
  working alternatives instead of waiting at 0 H/s.
- **`dynohash bench --algo neb` ends at once.** Neb's speed follows the model its network uses at the moment, and only a pool
  sends that. The command ran for ever; now it says so and tells you to read the rate while you mine.
- **A refused Zecnero login keeps your address short in the log.** When the pool repeated the address in its answer, the whole of
  it was written there.
- **A rig that is paid ahead says so on its fee line.** A rig that has mined more fee work than it owes
  has a negative balance, and the About screen's fee line turned any negative into "0 s owed now" — the
  same words a rig that owes exactly nothing gets, so five minutes and five hours paid ahead looked
  identical. It now reads "12 m 42 s paid ahead". Only the words changed: the ledger and the fee itself
  were right the whole time. Before 2027-03-01 the 0% fee line says "0 s owed now", not a paid-ahead credit.
- **The Neb combined scan readers use one table format.** The fused and two-launch paths read the same
  plain-word triple entries, and the bit-exact tests cover both launch paths and the shared-memory thread
  fallback. This is a correctness fix; no speed tuning changed.

## 0.1.15 (2026-12-18)

- **New: mine Zecnero (ZMR) on the processor while the cards mine.** Off until you switch it on: in the app Settings, "Mine on
  the CPU too", on the command line and on rigs `--cpu`. Four pools by name, no dev fee on it. It runs beside Pearl and
  Quantus, not yet beside NEB.
- **New coin: Tenrai (TRAI, algorithm TenQ) on NVIDIA cards.** `--algo tenrai` (also `trai`, `tenq`) mines the
  new Tenrai network with CPU verification on every share, with `--pool` and a `trai1...` wallet address (also
  `--wallet-file`). Pools: Suprnova `stratum+tcp://trai.suprnova.cc:8684` (plain) or
  `stratum+ssl://trai.suprnova.cc:8686` (TLS), 1%; the official pool
  `stratum+ssl://pool.tenrai-technologies.org:28741` (TLS, ALPN `tenrai-mining/1`), 2.5%; AriaPool
  `stratum+ssl://trai.ariabrain.com:28741` (TLS), 1%, solo port 28745. The 2 GiB epoch table is built on the card
  in about 2 s and the epoch's 16 small programs are written into a prebuilt PTX kernel at run time (one driver
  compile a day). On an RTX 5080 the built-in Track row locks the core at 2182 MHz with no power limit (the core
  lock alone held about 200 W) and full memory: 6.00 MH/s at 200 W in a ten-minute live run (171 accepted, 0
  rejected); stock clocks are 6.257 MH/s at 302 W. Full memory is required, so Tenrai leaves the automatic 810 MHz
  memory self-check out (no MEM line, no `mem_auto.json` decision); speed shows in MH/s (and MH/W on the status
  line). Its dev fee is 2% from March 1, 2027, like the other card coins: it mines to the pinned Tenrai fee
  wallet (`DYNOHASH_TRAI_FEE_ADDRESS` must equal the pin) on the user's own pool under `<fee wallet>.fee`. Its pool
  password asks Suprnova for fixed share difficulty 2,000,000 (`d=`; Suprnova has no start-only difficulty) on
  both the user and fee links. A job line prints once when the difficulty or epoch changes, not for every job;
  no share timing is printed before the miner hashes; and the fee line says "certificate verified" only for a
  TLS pool. The 2^19-attempt pass stays: a two-minute A/B at a 2182 MHz core lock on an RTX 5080 measured 5.79
  MH/s at 2^17 against 6.00 MH/s at 2^19 (2^17 costs 3.5 %, over the 1 % limit).
- **New: Quantus (QUAN) on NVIDIA cards**, from the command line (`--algo quantus`).
- **New: NEB on Radeon RX 9000 and AI PRO R9700 cards, on Linux.** Every ticket a card finds is worked out again on the
  processor before it goes to the pool.
- **The dev fee is 0% until March 1, 2027, then 2% by itself.** The date is compiled into DynoHash (2027-03-01 00:00
  UTC); no server, pool or file can move it or change either rate. A fee debt saved by an older version is cleared at
  the first start, not collected.
- **NEB mining got faster.** One scan now reads both ticket slots at once, and the new table
  shape reads three entries at a time, so the card does less work for the same tickets. Measured
  on an RTX 5080 (stock clocks, same pool, two back-to-back 20-minute runs, 2026-12-13): the work
  the pool credits you went from about 290 MH/s to about 1,440 MH/s — roughly 4 to 5 times the
  earning for about 28 % more card power.
- **The NEB speed the miner prints is now counted the way the pool counts it.** The old line
  counted every screening pass (about 4,550 MH/s on the same RTX 5080); the new line counts only
  the tickets that can become shares (about 1,080 MH/s). The printed number is smaller although
  the card earns more: the old figure counted work the pool never sees, so the figure to watch
  is the work the pool credits you (the bullet above).
- **NEB speed follows the network's model.** Every NEB ticket is worked out on a model the
  network sets, and the network changes it. A larger model is slower for every miner. On
  2026-12-14 the same RTX 5080 printed about 1,140 MH/s, then about 105 MH/s for roughly half an
  hour while a larger model was in use, then about 1,380 MH/s. During a stretch like that
  0.1.15 earns about what 0.1.14 did; the gain in the first bullet is for the usual model, which
  was in use for all but about half an hour of our five-hour test night.
- **8 GB cards run the fast path too.** The fast path keeps as much of its table as the card's
  memory holds. An RTX 3070 (8 GB) holds part of it and runs about 418 MH/s; with no table at all
  the same card still does about 313 MH/s. A card with more memory holds more of the table and
  runs faster.
- **NEB uses all the cards of a rig at the same time.** The cards used to take turns, so two cards
  in one rig earned about what one of them earns alone. Each card now mines on its own, at its own
  speed and on tickets of its own. Two RTX 5080 in one rig made 2,413 MH/s together over ten minutes;
  before, the same two made 1,240.
- **Your payout files are encrypted at rest.** The settings file, the miner's payout record, the app's confirmed
  payout, `account.txt` and `neb_wallet.txt` in DynoHash's own folders now hold their text in ciphertext, not plain
  text. A wallet file you keep somewhere else and name with `--wallet-file` is only read. On Windows the key
  lives in your Windows account, so another account on the same PC cannot open the files. On Linux the key is a
  file readable by you alone, bound to this machine, so a copied folder will not open on another machine and
  another user cannot open it either; in a container, which has no machine id, the key file alone protects
  them. A file that cannot be opened is kept, never overwritten: the miner stops
  with an error, and the app opens its setup screen and writes the reason to its log — it never goes blank on
  you without saying why. Tuning files, the control file and the fee record stay
  plain text. On a FAT/exFAT stick the readable-by-you-alone permission never lands, but the encryption still
  holds: without your key the ciphertext stays unreadable.
- **The payout guard covers every coin.** NEB and the CPU coin are guarded like Pearl now, and each coin has a record of its
  own: a changed pool or account stops the run with `PAYOUT CHANGED` until you say the change is yours. Starting another coin
  for the first time is not a change.
- **New: `dynohash config export` and `dynohash config import`** write the encrypted files as plain text into a
  folder and seal edited copies back — the way to hand-edit a payout account on a headless rig. The plain copies
  still hold your wallet, so delete them when you are done. **Before downgrading below 0.1.15, export first and
  copy the plain files back over the live ones**: an older version reads only plain files, so it starts with
  blank settings until you do, and it will ask you to confirm the payout once.
- **New: a rig can look after itself.** Six rules, on the command line and in the app's Settings; all but the first are
  off until you set them. A card whose work stops coming back for 180 seconds is taken out of the run and started
  again while the other cards keep mining (`--stall-seconds`, 0 turns it off). The run ends and a fresh one starts when
  no share has been accepted for the seconds you set (`--max-no-share-sent`). A card is taken out when the pool refuses
  more than your percent of its own shares, judged only after that card has sent 50 (`--max-rejected-shares`). A card
  leaves the run at the hot-spot temperature you set and joins again once it has cooled 10 °C below it
  (`--gpu-off-temperature`). At a second, hotter limit the run ends and the PC is asked to power off
  (`--shutdown-temperature`). And a script of your own runs when a card cannot be brought back, with the card's number
  as its one argument and a minute to finish; a script that fails or hangs never stops the other cards
  (`--card-fault-script`).
- **New: mine only when the PC is idle.** "Mine only when this PC is idle" in the app's Settings, or
  `--stop-on-activity MINUTES`: mining starts after that many minutes without keyboard or mouse and stops cleanly the
  moment the PC is used again. A rig with no desktop says so once and mines normally.
- **More new options for rig owners** (`dynohash mine --help` has the details): a pool of its own for one card
  (`--card-pool`), a temperature guard that steps a card down instead of stopping it (`--card-temp-guard`), and a
  script of your own when mining starts and when it stops cleanly (`--start-script`, `--stop-script`).
- **State files are saved more safely when DynoHash runs as root.** Settings, payout records, tuning and card records are
  written to a new file with a random name and then moved into place, so a link someone else left under the old fixed
  temporary name is never written through. On Linux, when root mines with a state folder another user can write, the records
  that give a card its own power limit, clocks and fan back are kept in `/run/dynohash`, which only root can write. On
  Windows, a card whose only change was a fan limit is now put back too when DynoHash stops answering.
- **Your limits hold on every card, tuned or not.** The rig's watts, a fan limit, a fan target and a temperature limit now work on
  every card DynoHash can control, from the first minute and while it mines, in the app and with `--rig-power`, `--fan-cap`,
  `--fan-target-temp` and `--temp-limit`. The level's clocks stay as they are, and a power limit you set with another tool is never
  raised. When you take a limit away, when mining stops and after a crash, the card's own power limit and fan come back. A card
  that cannot go as low as you ask says how low it goes (an RTX 5080: 250 W), and a card DynoHash cannot change says why.
- **"Limit fan" and a fan target move the fans of NVIDIA cards.** Until now a fan limit lowered the card's power instead, and a fan
  target did nothing. Now every fan of the card is set, and the fans go back to the driver when the limit goes, when mining stops
  and after a crash. A limit never makes a fan louder: a fan that stays under it by itself is left alone.
- **A card's own limits are saved.** The fan limit, fan target and power limit you give one card are there again at the next start,
  and the power slider goes as low as the card itself.
- **Each card says which level it runs** and what is on it, for example "Track level: 160 W, memory 810 MHz, offset +180 MHz".
- **The rig power range counts only the cards it can hold.** A PC with built-in graphics (most Ryzen and Intel desktops and laptops) no longer says its cards do not report their power range: a built-in GPU that mines nothing and has no card control adds nothing, and the range comes from the cards that mine at least one coin and that DynoHash controls. The temperature range follows the same rule. If any such mining card reports no watt range, DynoHash still accepts 100 to 20,000 W and says so.
- **A built-in level holds its memory clock before it raises the core.** The RTX 3070's Track level
  was measured at 810 MHz, so a card about to run a built-in row that names 810 MHz holds that clock
  first and then takes the row's core offset; the row is the decision, so no self-check runs for
  that card, and the memory is read back under load instead. When the card cannot be held at 810
  MHz (stock memory, a refused hold, the rig OS's own clock, or a lost hold found by the read-back)
  the row's core offset is not written, or comes off in the same run; a row proven at the driver's
  clock too (the RTX 5080's rows) keeps its offset. A GPU error on a built-in level is remembered
  for that card, model, driver and level: the next start uses half that level's offset, after a
  second error none, and a dyno pull or your own level setting clears it; one line says which.
- **A card that idles at a mid memory clock is no longer told a stranger changed it.** When a memory
  hold is given back and the card reads a clock DynoHash never set, the old line always blamed
  "something else set it during the run". A desktop card that sits at a mid memory clock by itself
  (for example 7001 MHz on an RTX 5080) is now named for what it is — the card's own mid clock — and
  only a clock the card does not list keeps the neutral wording. Nothing about the hold itself changed.
- **CPU mining on Linux turns the CPU's hardware read-ahead off while it mines.** On Intel CPUs (root, `msr` module loaded) DynoHash writes 0xf to MSR 0x1a4 on every core at start, reads it back, and puts each core's old value back on a normal stop, Ctrl-C, TERM or a crash (a killed run is repaired at the next start from a record in the state folder). A plain log line says on, off, or "not allowed" when the process cannot write the MSR (a normal user still mines as before). The switch is on by default; `--no-cpu-prefetch` turns it off. AMD CPUs are left alone for now and say so in the log. Measured about a third more CPU H/s on an Intel test rig.
- **`--cpu` together with NEB says that it does nothing.** Processor mining runs beside every other
  coin; with NEB it is not built in yet, and until now the miner did not mention it.
- **The app answers in its first minute.** Save in Settings takes you to the field that still needs something, or to the
  payout question, instead of answering out of sight. A start or a save that is refused says why. A page you open while the
  app is still loading stays open, and mining that starts by itself no longer takes you off the page you are on. The status
  line shows the miner's last real error. The earnings line names the power price it takes off, and a price like 0.085
  keeps its last digit. When the day's Pearl price cannot be had at the first try, for example on a PC that has just
  started, the app asks again within seconds instead of an hour later, and the line says why there are no earnings yet. "Test my card" has proper space around it, and in a narrow window the line about a run without a
  wallet no longer squeezes the headline.
- **The app never mines for DynoHash when you have given a wallet.** It starts Pearl; a settings file with a wallet for
  another card coin alone is refused with the reason, where it would have counted as a run without a wallet.
- **The page on your network names the coin.** `--lan-dashboard` shows a Quantus run with its own name and in MH/s, on the dial,
  the cards and the alerts. Pearl's price is used for Pearl only.
- **Took out the old "dual mining" mode (Pearl and NEB on one card at the same time).** It
  stopped working on 2026-12-09 when the NEB network changed its rules at block 30420, and the
  app kept offering a mode that could no longer mine. A rig that still had "dual mining" switched
  on now starts as plain Pearl and says so in one plain line; nothing you still need is lost.
  NEB stays a coin you can mine on its own, and Pearl stays.
- **The switch Mine what pays most is gone from Settings.** Since the old dual mode ended there is one coin per run, so it had nothing left to choose.
- **NEB counts the last shares of a run.** When a NEB run ends it waits until the pool has answered the shares still on their
  way, 10 seconds at the most. Before, it stopped listening after 3 seconds, and answers that came later were missing from the
  end result.
- **NEB says what it does not use.** A NEB run leaves the cards at the settings they have, and options such as
  `--power-limit`, `--shutdown-temperature` or a backup pool do nothing there yet. The start now names every one you gave.
- **NEB mining goes on when the pool drops the connection.** The miner connects again by itself, and
  waits longer between tries when a pool keeps refusing. A share that was on its way at that moment
  no longer ends the run.
- **A NEB run now pays the fee it says it pays.** Each accepted NEB share is booked at the work its
  difficulty stands for — the same measure the Pearl path has always used — instead of the work of
  the half-second that happened to find it. The old measure missed every stretch of scanning that
  found no share, so the fee ledger saw only a fraction of the work the card really did.
- **A paid-up NEB fee slice ends as soon as it is paid up.** The dev-fee slice now closes the
  moment the fee pool has accepted enough work to cover what is owed, instead of running its full
  minute — the card comes back to your pool sooner. That now holds whether NEB runs alongside your
  own pool or alone (`--algo neb`), and every share the fee pool accepts is booked to your fee the
  moment it is accepted. A slice cut short by a block-family disagreement ends as early as it did
  before.
- **NEB fee slices on an encrypted (TLS) pool now end early once the fee is paid.** When your NEB pool
  address is encrypted, the fee is mined with the fee account's login on your own connection rather than
  on a second connection of its own, and those shares count toward the fee the moment the pool accepts
  them — that booking ships in 0.1.14 and is forward-ported to this release — so the paid-up rule above
  reaches this route too. On one card and one encrypted pool, the two slices a 20-minute leg ran ended
  after 10 s and 26 s instead of the full 60 s, for 3.0 % of the leg (RTX 3070,
  `us-neb.2miners.com:19494`, this release's test build `b040295ee`, 2026-12-09). The leg starts with a
  fee debt owing so that a slice opens inside it, so a short leg always reads above the long-run 2 %;
  what the figure shows is the early close firing on this route, not the fee's share of a long run. The
  same booking is in the path that runs NEB alongside Pearl, where it is covered by tests and not yet by
  a rig leg.

## 0.1.14 (2026-12-11)

- **An RTX card on an older NVIDIA driver mines instead of ending with "no usable GPU".** An RTX 30, 40 or
  50 card on a driver older than CUDA 13 was handed a kernel that driver cannot load, and the run ended with
  "no usable GPU". DynoHash now reads which CUDA the driver supports before it chooses, and such a card gets a
  kernel its driver can load.
- **Post-fork dual video-memory figures, measured.** After the NEB 1.1.0 fork (block 30420) the dual total was
  re-measured on an RTX 5080 with the released 0.1.12 (`nvidia-smi` sampled every second, idle card 4 MiB,
  no other GPU process): the NEB-first dual form (`--algo neb` + Pearl fallback) holds **884 MiB steady and peak**
  with both paths resident (Pearl + NEB co-residency costs about 44 MiB on top of a standalone combined pass,
  which measured 840 MiB on a pre-release 0.1.15 test build (c5e7a2ffe)). The everyday TESS dual form ends its NEB side at
  the fork and then holds Pearl alone: 316 MiB steady, 539 MiB for a second at start-up. The 1.5 GiB budget in the
  0.1.12 notes was conservative: the real post-fork dual total is under 1 GiB.
- **A NEB pool that refuses at start no longer stops the miner.** A dual run (Pearl + NEB) dialled
  the NEB pool before Pearl started, and a pool that was down or hung up at that moment ended the
  whole miner with an error — one rig lost about 80 minutes of Pearl in 38 restarts over 80
  minutes, while a NEB connection that was already running rode out the same pool trouble without
  a problem. Now the miner says in one plain line "NEB is off for now: the NEB pool <address> did
  not accept the connection (<reason>); Pearl keeps mining." and Pearl carries the run; NEB is
  tried again the next time the miner starts. A real setup mistake (a NEB wallet that is not a
  neb1 address, a build with the wrong fee wallet) still stops the run loudly — those are yours
  to fix.
- **After the NEB 1.1.0 fork a dual rig stops dialling the NEB pool.** TESS dual mining ended at
  the fork (block 30420). A rig that has seen the fork's new tickets remembers it, and every
  later start says in one plain line "NEB is off: the NEB 1.1.0 fork (seen at block 30420) ended
  dual NEB mining; Pearl keeps mining, and no NEB connection is tried this run." — the block number
  is left out when the rig recorded no height. No NEB handshake at all, so a dead NEB pool can
  never again stop the run before Pearl starts. The memory is one small file,
  `neb_fork_observed.txt` in DynoHash's state folder; delete it to make the rig try NEB again.
- **A mining rig now checks the program before it runs it.** A rig takes its miner from one address - the flight sheet's
  package link (mmpOS: the profile's) - and ran whatever came back, as root, with nothing to tell it the bytes were wrong.
  Before the miner starts, the rig now reads the checksum list for its package from dynohash.com, checks that list's
  signature against a key that ships inside the package, and compares the program with the list. Different bytes, or a list
  the key did not sign, and the miner does not start and says which. A dynohash.com that cannot be reached is said out loud
  and mining goes on, because a rig far from the internet must keep mining; `DYNOHASH_VERIFY=strict` stops for that too and
  `DYNOHASH_VERIFY=off` turns the whole check off. What it does not do: the check and its key travel inside the
  package, so a package that is fake from end to end - a download address that is not ours - can simply leave the
  check out. It catches a program that was swapped or damaged inside a real package. Take the package link from
  dynohash.com or our GitHub releases page.
- **An upgrade over a running app no longer waits on a hidden dialog.** Before replacing files, the
  Windows installer asks the running app to quit. That asking opened a window of its own, and when the
  installer ran as another user (someone signed in at the desk), the window's browser part could not
  write its folder and showed a dialog on that person's desktop — the install then waited for someone
  to close it (about two minutes in the case we measured). The quit step now sends its message directly
  to the running app: no window, no browser, no dialog. The installer asks only an app of 0.1.14 or later; an
  older one would open that window itself, so it is ended by name instead and the cards still go back to stock.
- **A computer with only NVIDIA cards stays quiet about AMD when mining NEB.** 0.1.12 made "no AMD card
  in this computer, so its runtime (HIP) is not needed" one info line when mining Pearl; mining NEB
  alone still warned "HIP runtime not found" at every start. It is the same one info line now.
- **The dual line says NEB is off, not "reconnecting".** When NEB cannot start — its data file is
  missing or is not the one the network mines — the Run screen's dual line now carries the plain
  reason, the same words the Alerts screen shows, instead of a connection state that was never true.
- **A missing NEB data file costs one log line.** The plain line "NEB is off because its data file is
  missing; Pearl keeps mining." used to be followed by a second line saying the same in technical
  words. One line is enough; the technical one stays only for the test run that keeps mining on a
  made-up set, where it is the only notice that the shares will be rejected.
- **A rig that mines one NEB block family stops re-dialling its fee link once a second.** Choosing one
  block family (`--algo neb_tess`, or the default `--neb-blocks tess`) tells the engine to ignore the
  other family's blocks. When the dev-fee pool offered such a block, the miner treated its own refusal as
  a broken connection: it hung up, dialled again, and was refused again a second later — 131 times in 150
  seconds on the rig we measured, about 86,000 connections a day and 25 MB of log a day, with no fee earned
  either way. The fee now waits with the connection open, exactly as it already did when the two pools
  disagreed about a block, and the log says once per offered block what it is waiting for. The run's last
  line counts the refused blocks (`family refusal(s)`), the miner's own status interface reports the same
  count as `family_refusals` beside the seconds the fee was held back (`held_s`), and the page shows that
  held time as "waiting for the fee pool's block to match yours" — so "no fee because the families
  differ" can never be mistaken for a dead link.
- **Your payout files are private on Windows.** DynoHash keeps your settings and small records of where you are
  paid — the settings file, the miner's payout record, the app's confirmed payout — and each holds your payout
  account in plain text. They are now written the way your wallet files already were: readable by you and by
  Windows' own system account, nobody else. A settings or wallet file an older version left behind is brought up
  to the same rule the next time you open DynoHash or mine, and a half-saved copy left next to a record is
  brought up with it. A disk that stores no Windows permissions at all (a FAT/exFAT stick, say) still
  takes the record and mining keeps going, but such a disk cannot keep the file private from other
  accounts on the PC. A disk that refuses the permission outright gets a warning in the log instead
  of a stopped miner.
- **A pool's own words stay short and masked in the log.** When a pool refuses a share it sends back a reason, and
  DynoHash wrote that reason out whole. A pool that repeats your login inside its reason could put your whole
  address back into `miner.log`, and a long reason made one very long line. Your login inside such a reason is
  now shown the short way, and the reason is cut at 160 characters, the limit the Pearl path already used.
- **The NEB fee check names a wallet the short way.** When a build's NEB fee wallet is not the pinned one,
  DynoHash refuses to mine and says which two wallets it compared. It now shows each as its first six and last
  four characters instead of the whole address, like every other line that names an account.
- **Setup keeps a wallet address and a worker name apart.** Setup stores the wallet address alone in the payout
  slot. A worker name typed behind it (`neb1...rig1`, the login a NEB pool asks for) is not a wallet address, so
  the box says so and Save writes nothing — the pair is never filed as one address, and the Worker name box
  keeps the name you type there. (Moving a name out of a pasted login into that box lands with the release that
  sets up NEB.) Saving one coin's payout keeps the payout of every other coin this version mines; a saved
  payout of a coin it does not mine (Quantus) is dropped, so an old settings file never blocks Save.
- **A wallet address is read as a wallet address.** A paste slip that put a character in front of `prl1...` or
  `neb1...` was taken for a pool user name and filed as a Kryptex payout; Setup now names the mistake and says what
  a wallet address starts with. The Kryptex account box refuses a `neb1...` address the way it already refused a
  `prl1...` one.
- **A card with its own saved dyno pull comes up at a safer clock after its GPU faults.** When the GPU
  mis-executes — a CUDA execution fault, an illegal address or an illegal instruction — the error stays on the
  card, every card stops in the same second, and that is too fast for the live tune's own step back, so a
  watchdog started the next run at the very same clock and it faulted again. The miner now writes the clock the
  run started the card at into the card's saved pull as unstable, and the next start comes up two steps
  shallower on its own. A card running DynoHash's default tune or your own settings has no saved pull of its
  own to write to: the log says so and the next start is the same clock — the default tune's own margin is
  what protects that card. A dyno pull re-tests the card and can win the level back.
- **A NEB rig on a plain pool now opens its own secure fee connection.** When your NEB pool is a
  plain (non-TLS) connection, the NEB dev-fee slices are no longer mined over that same plain link.
  DynoHash opens its own connection to the first reachable of four pinned DynoHash fee servers —
  `us-neb.2miners.com:19494`, `neb.2miners.com:19494`, `asia-neb.2miners.com:19494` and
  `eu.neb.k1pool.com:3370` — each over TLS with the certificate checked, dialled from your machine
  when the NEB run starts and kept open between slices, and logs in as `<fee address>.fee`:
  DynoHash's own NEB fee address with the `.fee` worker suffix, never your address. Your own pool
  connection is never closed. If none of the four answers, DynoHash does not fall back to an insecure
  link: mining for you goes on and the fee work is carried to later slices (at most 10 minutes'
  worth). When your NEB pool is itself a TLS connection nothing changes — the fee rides as a second
  login on your own connection and no extra host is dialled.
- **In a Pearl + NEB run, work the NEB fee pool accepts is now booked to the NEB fee record.** Before, every
  time the cards handed back to Pearl — which happens on every NEB block — that work was dropped, so the NEB
  side kept mining the fee account instead of mining for you. It now goes back to your account when the NEB
  fee record says the debt is paid.
- **A NEB fee slice that ends early is counted once.** Your pool and the fee pool sit on different blocks most
  of the day on NEB, and when they disagree DynoHash ends the fee slice at once rather than send the fee pool
  shares it cannot use. That close now books the shares the fee pool had already accepted — they used to be
  dropped, so the fee stayed owed and the same mining was billed again — and it ends the slice in the scheduler
  too. Before, the scheduler kept running that dead slice to the end of its clock, counted a second, empty
  slice for work that had already finished, and held the next real slice off until the phantom one timed out.
- **No wallet? DynoHash still lets you in.** The first screen is now one button — **Test my card** —
  with no pool or wallet question before it (Setup stays one tap away). The test tunes your card,
  times it, prints a result slip and puts the card back the way it was; it takes about 4 to 10
  minutes depending on the card. The slip shows what the tune would earn at today's rate, and you
  choose: post it, mine with this tune, or change settings. And when you do press Start with no
  wallet entered, the miner no longer dead-ends at "no payout is set": it runs and what the card
  mines goes to DynoHash — the Run screen says so the whole time, and after 12 hours the app pauses
  and asks whether to keep going or set your wallet. The 2% dev fee always applies either way;
  entering a wallet any time switches the pay to you, and your first real wallet still goes through
  the normal confirm.
- **With no Pearl wallet, DynoHash no longer starts mining by itself.** "Start mining when DynoHash
  opens" (Settings, Options) used to start the miner as soon as the app opened — on opening the app, on
  sign-in, after the watchdog restarted it, and after an update. With no Pearl wallet entered, that run
  mines Pearl for DynoHash instead of for you, and the 12-hour pause on such a run lives only in memory,
  so every restart quietly began a fresh 12 hours nobody had agreed to. That run now starts only when you
  press **Start** yourself, and pressing it works exactly as before. An automatic start with no wallet
  begins nothing and writes one line to the app log — "not started on open: no wallet is set, and mining
  for DynoHash starts only when you press Start". A run that pays your own Pearl wallet still starts by
  itself the way it always did. A NEB-only payout has no Pearl wallet, so it waits too: press Start, or
  set your Pearl wallet.
- **A rig that loses its NVIDIA cards now says why, in words you can act on.** A new HiveOS user's
  first card check came back with no card name, no driver version and 0 VRAM, and the line they got
  blamed a card that came loose, a riser or power — none of which they could check. DynoHash now
  reads the CUDA error's code and, on Linux, `/proc/driver/nvidia/version`, and says which of these
  it is: no NVIDIA driver is running (restart the rig; if it comes back the same, run
  `nvidia-driver-update` in the Hive shell and restart), the driver was updated and the rig has not
  been restarted since (restart the rig), or the driver is too old (`nvidia-driver-update`, then
  restart). When it cannot tell, the line is exactly what it said before. When the driver's monitoring
  library gives no version but the kernel module is loaded, the module's own version is used, so the
  line and that rig's card check are not blank.
- **A rig whose NVIDIA driver cannot run DynoHash's mining code stops at the start and says what to
  run.** DynoHash needs CUDA 12 (NVIDIA driver 525 or newer). An older driver opens the cards and
  then fails on every one of them, which read as a hardware fault. Now a rig with nothing but NVIDIA
  cards stops before any mining with the driver's version, the CUDA it supports, what to run
  (`nvidia-driver-update` in the Hive shell) and that a restart follows; a rig that also has other
  cards says the same in the log and keeps mining on the cards it can. On HiveOS the start script
  waits a minute after that stop so the rig does not restart the miner in a loop.
- **The Hive dashboard carries a driver problem before the miner even starts.** On HiveOS, if the rig
  sees an NVIDIA card but no driver is running, or `nvidia-smi` reports a version mismatch or a CUDA
  older than 12, Hive gets its own `message warn` with the one thing to do — so it reaches the
  dashboard and Telegram — at most once an hour. A healthy rig sees nothing new, and this check
  changes nothing on the rig.
- **On HiveOS and mmpOS the daily "new version" line carries the new package's own link, and HiveOS
  puts it on the dashboard once per version.** A rig install never updates itself, and Hive keeps a
  package it already has from the same link, so the line now names the new version's own file for
  that rig — `dynohash-<version>.tar.gz` for the HiveOS flight sheet, `dynohash-mmpos-<version>.tgz`
  for the mmpOS profile — and Hive's own dashboard message carries it once per new version, however
  often Hive restarts the miner, and once more if the release turns critical. **A rig running 0.1.14
  or newer will be told about 0.1.15 on its dashboard.** Only a plain `x.y.z` release is built into a
  link: a beta (`-beta.1`) has no rig package at all, because both formats refuse a dash in the
  version. The desktop app and plain Linux keep the old words, and nothing new is sent about you —
  the request is unchanged.

## 0.1.13 (2026-12-05)

- **NEB alone shows its hash rate on HiveOS and mmpOS.** A rig mining NEB by itself mined and took shares but
  answered nothing on its status port and wrote no log file, so the rig dashboard showed 0 H/s, Hive's
  hash-rate watchdog restarted a healthy miner, and the log the rig OS tails was empty. The run now answers
  the same status page Pearl does and writes the log file the rig OS asks for.
- **mmpOS reads NEB in MH/s.** Its status script divided every rate by a trillion and called it TH/s, so a NEB
  rig at 695 MH/s reported 0.00 and mmpOS treated a mining card as a dead worker; the unit now follows the
  coin.
- **The rig stats carry the NEB side of a dual run.** A Pearl + NEB rig showed only Pearl on both rig systems;
  the NEB rate, its accepted and rejected shares, the chain height and which coin is mining now ride along
  in their own object, and every card shows its own rate and shares.

## 0.1.12 (2026-12-05)

- **NEB mining (`--algo neb`, NVIDIA CUDA and AMD Radeon).** DynoHash mines a second network, NEB — on NVIDIA
  CUDA and, for the first time, on AMD Radeon cards (Linux). Use your `neb1...` address and a plain-TCP NEB
  pool. On NEB the hash rate moves a lot from block to block — that is how the network works, not a fault;
  the README explains it. Speed stats say which network a row is from (`"coin": "neb"` on NEB rows,
  unchanged for Pearl). Fast pair/light34 GPU kernel with CPU share verification, dataset BLAKE3 verification
  against the pool's `dataset_hash`, pinned `neb1...` dev-fee validation, and `neb1...` address checking in
  the app.
- **The NEB dataset file ships in every package.** The 16 MB dataset file NEB needs is inside the Windows
  installer, the Linux tarball, the HiveOS and the mmpOS package, and the desktop app hands it to the miner
  itself — a user adds no flag. The miner checks the file against the pool's `dataset_hash` before it touches
  a card.
- **NEB never mines a real pool on the built-in test set.** If the dataset file is missing or does not match
  the pool, NEB switches off with one plain line — "NEB is off because its data file is missing; Pearl keeps
  mining." — the app shows it on the Alerts screen, and Pearl keeps mining; standalone `--algo neb` refuses
  to start instead of mining shares the pool would reject. The built-in test set stays for tests.
- **Windows: Stop puts the card back for good.** On Windows as a normal (non-administrator) user, every Stop
  left an RTX 50 card with its core clock locked until the PC restarted: the miner asked the helper to drop
  the clock lock before putting the clock boost back, and the helper refused. The stop now puts the clock
  boost back first and the lock second, a lock left by an earlier run is cleared at the next start, and when
  a card does not read it back the log says so instead of claiming every card is back at stock.
- **Fork day: the combined ticket no longer stops the miner.** From NEB block 30420 every GPU miner — solo
  NEB or dual — stopped on its first combined ticket (a two-table index bug panicked the mining thread, and
  Pearl went to 0 TH/s with it). Fixed, with a test that reaches the exact path.
- **TESS-only NEB mining ends cleanly at the fork.** As the setup screen promises: when the pool moves to
  combined jobs at block 30420, a dual TESS run says so in one plain line, hands the card back and Pearl
  keeps mining; a dual thread that ends any other way can no longer leave Pearl stranded at 0 TH/s.
- **The level line prints each card's own unit.** A card whose second tune axis is a clock boost now reads
  "clock boost +375 MHz" in "What the miner reported", not "-375 mV"; AMD cards still print millivolts.
- **The NEB kernels are DynoHash's own code.** The GPL tag comes off the two NEB scan kernels; they are under the
  DynoHash licence like the rest of the program. The credit for NEB's reference implementation and its data file
  (both Apache-2.0) stays in the third-party notices.
- **A wrong NEB data file now names the hash the network wants.** If the dataset ever changes on the pool side, the
  error line prints the BLAKE3 the pool expects, so you can tell whether a file you download is the right one.
  On HiveOS and mmpOS, passing your own `--neb-dataset` no longer makes the miner exit at start.
- **NEB 1.1.0 hard fork (block 30420, ~2026-12-09 08:00 MT).** From the fork height every attempt covers both model
  slots at once and the ticket is one BLAKE3 over both slot digests; the miner parses the pool's new
  `slots` + `weights_hashes` notify and keeps both tables resident. Verified against the upstream
  `vectors/combined-ticket.txt` vectors and bit-exact GPU-vs-CPU share checks.
- **The NEB combined log says which path screens the job.** The line printed on every model change used to promise the
  CPU reference and call GPU screening future work, but the GPU combined pass had already shipped, so a fork-day log said
  the card was not screening while it was screening. The job line now states the job only, and the pass itself says on the
  first round whether it armed or why it declined (once per model set, not once a second).
- **Pearl + NEB (TESS) dual mining (NVIDIA CUDA).** Co-resident single-process switcher keeps Pearl and NEB TESS loaded
  together — 380 MiB of video memory steady on an RTX 5080 (539 MiB peak at start), measured on a one-slot NEB job —
  mines Pearl on Kepler blocks, switches to NEB on TESS blocks, and returns to Pearl in milliseconds with zero CUDA
  teardown and both pool connections live. Works via `--algo pearl --neb-pool ... --neb-wallet-file ... --neb-blocks tess`,
  `--algo neb_tess --fallback-algo pearl ...`, or the desktop app (**Settings → Dual mining: Pearl + NEB (TESS)**).
  Pearl and NEB track dev fees (`fee_state.json` vs `fee_state_neb.json`) and hashrates separately. From the fork every
  attempt covers both slots, so the NEB combined pass keeps both pair tables and its scan buffers resident: 1236 MiB
  measured on its own on the same RTX 5080. The two paths share one CUDA context, so budget on the order of 1.5 GiB of
  video memory for dual mining from the fork — the combined total is re-measured after block 30420.
- **The pool list is per coin.** The app has always offered the 15 Pearl pools; it now keeps a NEB list too, with the
  7 NEB pools whose server answered DynoHash's own connection test AND accepted shares from a DynoHash rig on
  December 4, 2026: Rabid Mining, 2Miners, pool.army, K1Pool, KoboldPool, AethelBlock and Veinpool. Each entry
  carries every server and port the pool names, plain TCP and TLS where the pool offers both, and what the pool says
  about its payout. A NEB pool takes your `neb1...` wallet, not your Pearl one, and the app checks the address shape
  before it lets you start. Every pool on the list was tested on a test rig with a five-minute leg that mines Pearl
  and NEB by turns: the NEB side of such a leg hashes for tens of seconds (2.8 to 43.9 seconds in this run), and every
  pool took accepted shares in that time. The solo and TLS ports listed beside a pool are the ports the pool itself
  names: every one of them answered our connection test, and a short pass on the same rig the same day took at least
  one accepted share on each of them too. Those five solo and TLS ports were then mined again on a card nothing else
  was using - 300 seconds per leg, and a third leg for the two that failed the first time. Rabid Mining's solo port
  3471 brought no work at all in two such legs, so it is not on the list. KoboldPool solo 3470, AethelBlock solo 3085
  and Veinpool's TLS port 13970 mined, and each came back with shares we could not count; they stay, and Setup says so
  in one plain sentence when you pick one. That wording is what our rig saw, not a verdict about the pool: the same
  Rabid solo port took 6 accepted shares in a shorter leg hours earlier. InnovLab answered the connection test but took no share at all, so it is not
  on the list: the cause was our own share-submit path, not the pool, and with that fix in place the same rig took
  228 accepted shares there in one test leg (its NEB side hashed for 25.6 seconds). The fix is not in this release
  yet: it returns to the list when the fix is on the release line and a fresh test on the release build repeats it.
- **Setup can pick a NEB pool.** With NEB chosen, Setup shows the NEB pools, their servers and the `neb1...` wallet
  box with NEB wording, and finds your saved NEB pool again when you open it. The NEB choice appears when the app
  can mine NEB, so it never offers a coin it cannot start. A port DynoHash measured losing shares on is marked in the
  list and shows one plain sentence about it under the picker.
- **The dual-mining NEB picker uses that same list.** The "Dual mining: Pearl + NEB (TESS)" box no longer offers one
  fixed NEB server: its dropdown is the NEB pool list above — every pool and every server in it — with your own
  address under "Custom NEB pool URL". A saved NEB address comes back as the server it is, and the `neb1...` wallet
  box is checked the same way the app checks it at start (a Pearl `prl1...` address is refused).
- **dynohash.com/pools/ has a NEB section** under the Pearl pools, with the same copy buttons, and it says plainly
  that NEB needs DynoHash 0.1.12 and what the December test actually was.
- **No 45-second wait at start on a rig OS.** When the rig OS locks the core clock or sets memory offsets itself,
  DynoHash now reads what it set and starts right away (measured on the rig: 49 s to mining down to 3 s with offsets,
  13 s with a core lock).
- **No false warnings about GPU runtimes.** On an NVIDIA-only computer the AMD runtime line is a plain info line —
  whether the runtime is not installed or it is installed and finds no AMD card (the same the other way on an
  AMD-only computer).
- **The rig OS power share prints to one decimal** (77.8 %, not a rounded 78 % beside a limit of 77 %).
- **Self-test and speed-test open their own card.** When one card halts, the others change numbers; the tests now open
  their card by its bus id, so a healthy card is never tested, blamed or tuned in place of the halted one.
- **A pull on a halted card ends as a lost card at once.** No more confirmations on a card that cannot answer, no false
  "unstable" mark, and no stock settings saved over your tune.
- **A core voltage step that halted the card is not walked into again.** The halt is recorded per card and driver, and
  the voltage walk stops above it; a driver update lets the walk try that step again. When a walk stops at such a
  record it also forgets the old voltage journal, so a later driver update resumes from the last step that actually
  completed. The log names the axis when a step on another axis halts the card (no halt record is kept there yet).
- **Card settings apply again after a card crash.** After a card fault or a driver update the graphics driver stops
  answering the card-control requests, and every card setting - power limit, memory hold, levels - was then refused until
  the PC was restarted (the known issue in 0.1.10's notes). DynoHash now notices, re-opens the card-control session, puts
  every card back on the settings it had, and applies the setting that was being asked for. No restart of the PC needed.
- **A busy card helper is asked again.** If the Windows card helper is busy for a moment when the memory clock is set,
  the miner asks it three times (waiting half a second, then a second) and says so on the panel, instead of giving up on
  the setting.

## 0.1.11 (2026-12-03)

- **The dyno pull fills three real levels.** On RTX 50 cards the pull starts from DynoHash's measured settings, measures
  the power curve, three Xbar ratios and the undervolt (5 mV steps down to -30 mV), and confirms the winner for three
  minutes. Street is the best TH/s per watt on the power curve, Track the best TH/s per watt within 3% of top speed,
  Nitrous the pull's own top setting; all three keep the proven undervolt, Xbar ratio and clock lock. Card settings
  shows the three levels and your own values.
- **The undervolt comes back after a restart.** A start still writes no undervolt before the card mines; after a clean
  minute of mining it steps back on, 5 mV every 20 seconds, never past what the pull proved, and not again in a run where
  the card stepped back for safety. Before, a restart (and a level change restarts the miner) lost it.
- **A fresh pull beats an old "unstable" mark.** A full pull that confirms its offset clears a mark left by an interrupted
  run, so the card starts at the clock it just proved.
- **A killed run's undervolt and Xbar ratio are put back.** The next start and `dynohash restore` now find these records
  where the miner writes them (they looked only in the state folder), and the Xbar ratio has a give-back at start.
- **Speed stats carry the undervolt and the newest dyno pull** (stock vs tuned, the three levels, every measured step),
  numbers only, under the same on/off switch.
- **Speed stats report the settings a card really runs.** A saved RTX 50 tune now reports its clock lock and Xbar ratio
  (they were sent as none), a memory clock held by the memory self-check is reported (it was sent as none), and every
  report carries the core and memory clocks the card runs at.
- The dyno chart shows watts and TH/s per watt for each step.

## 0.1.10 (2026-12-02)

A big release for tuned cards: DynoHash now ships its own measured settings for the cards it has measured, so a fresh
Start already mines tuned. It also brings a settings box for every card, opt-in merge mining and a set of fixes.

- **Card settings: your own values for each card.** In the app (Settings, then Card settings, or the slider button on a
  card's row) every card gets its own box: core clock lock, core clock offset, undervolt, Xbar ratio (RTX 50), memory
  810 MHz and power limit. Each field shows what the card allows; Apply restarts mining with your values and "What the
  miner reported" shows what the card actually took. Stock puts a card back to its own settings and keeps your values
  saved; "Use DynoHash's tune" drops them. A card on its own settings does not use the levels, and the level panel says so.
- **The dyno pull tunes more:** it finds the core clock lock, the core clock offset, the Xbar ratio on RTX 50 and the
  undervolt in 5 mV steps.
- **Memory at 810 MHz on Windows RTX 20 (Turing) cards too.**
- **Licence:** it now says plainly that DynoHash is for hardware you own or may use, and that it comes as is, with no
  warranty and no liability.
- **Known in this release:** on the RTX 5080, Nitrous gives about the same speed as Track; on the RTX 2080 a core clock
  lock can drift up under load; if card settings stop applying after a card crashed (a driver error), restart the PC.

- **Built-in levels: Street, Track, Nitrous.** For every card model DynoHash has measured, three settings are built in:
  Street (the low-power one), Track (the balanced one, what Start mines on right away - no tuning needed first) and
  Nitrous (the fastest that stayed stable on that model). Street is the max-efficiency level: it runs lower power even
  before you run your own dyno pull - the measured Street settings on cards DynoHash has measured, and a safe low power
  limit on other NVIDIA cards whose power limit it can read. After a dyno pull they are three settings you can switch
  between, in the app or with `dynohash level`: Street runs the point with the most TH/s per watt, Track runs the most
  TH/s per watt among the points still within 3 % of the card's top speed, and Nitrous runs the fastest stable point
  (the most TH/s). Until you run a pull, Track and Nitrous are one setting - their buttons say "Same speed" and "Same
  speed too" - and Street still runs lower power.
- **Undervolt.** DynoHash can now lower an RTX 50 card's core voltage as part of its tune, and gives the card's old
  settings back when mining stops - even after a hard kill. On Windows the write goes through DynoHash's admin helper,
  so mining itself runs as a normal user.
- **Xbar (RTX 50).** A new tune control on RTX 50 cards (the GPC-to-XBAR ratio) that lowers power draw at the same
  speed on the cards it was measured on. It is part of the built-in tune for those cards; DynoHash writes it only on a
  card whose driver layout it has proven, and refuses on every other card. On the command line: `--xbar`.
- **Merge mining, opt-in.** Add your Nockchain address (in the app: Settings; on the command line: `--merge-nock`) and
  pools that pay NOCK as well pay both coins for the same work, with nothing slowing down. The dev fee never uses your
  NOCK address.
- **Radeon AI PRO R9700.** Tuning is more reliable on Linux: a memory-clock setting the driver refused is no longer
  mistaken for an unstable setting, a new memory-clock candidate is tried, and every level carries its own memory clock.
- **Speed reports carry the full settings.** The speed report (on by default; `--stats off` or the app's switch turns it
  off) now sends every setting behind a card's speed, not just the last tune: core lock and offset, memory clock, power
  limit and default, fan and temp limits, xbar and whether it applied, kernel, PCIe link, throttle reason and Xid fault
  codes with their counts, plus the level, the pool's host name and whether a second program was computing on the card.
  A setting the miner cannot read is sent as null, never a guess. `dynohash diag-bundle` now puts the same settings, and
  the speed, accepted and rejected shares from the last report, into its facts.txt - so one zip shows what was applied
  and how it mined.
- **Fixes.**
  - The Windows admin helper works for a standard (non-admin) user again, and `--power-limit` on Windows now applies
    through the helper when DynoHash is not run elevated.
  - Fault watch: fault lines from the AMD driver and fault events from the Windows display driver are now counted, so a
    card that faults gets stepped back instead of looking clean.
  - App: the header wraps on narrow windows, level errors show in red, the tune line has a tooltip, and the Dyno screen
    no longer shows a stale "NOW TESTING" step after you cancel a pull.
  - `dynohash bench` now measures the same kernel and settings that mining actually uses.
  - Clearer fee wording: "2% dev fee" everywhere it ships, and the terms say the fee is taken in short slices every few
    minutes.
  - The Windows helper now carries proper version info (name and version) in its file properties.
  - **A rig whose driver cannot open its cards keeps trying, and says what to do.** When the driver cannot open some or all
    of the cards (a card that came loose, a riser, power, a driver that needs a restart), the log now has one line for the
    whole rig in plain words: how many cards failed the same way, that it is the rig or its driver and not DynoHash, what to
    do (restart the rig, check the risers and the power cables), and which cards still answer. A card whose self-test fails
    without a clear reason while its memory cannot be read counts as lost too. The cards that work mine, and DynoHash tries
    the lost ones again while it runs (after 1, 2, 5 and 10 minutes, then every 10 minutes for an hour), so a rig whose
    cards come back starts mining by itself. A card that comes back joins right away when nothing holds it back; one that
    DynoHash holds under its tune, or under a power, heat or fan limit you set, mines from the next start instead, so it
    never runs outside your limits. Only a rig with no card mining that gets none back within the hour stops, with the same
    words as its last line. This also covers a rig whose driver lost the cards before DynoHash started (it used to stop at
    once with only the driver's own error), and the card check is now sent in that case too.

## 0.1.9 (2026-11-19)

A fix release on top of 0.1.8.

- **No card is locked out any more.** In 0.1.8, if the miner was ended hard (a power cut, a restart, a forced kill) twice
  while a card was running its start-up self-test, DynoHash stopped starting that card at every later start, until an
  update. That rule is gone. A card whose self-test fails, cannot open the card, or does not finish simply does not mine for
  that run, one line in the log says why, and the next start tests it again. Cards that 0.1.8 had locked out mine again on
  the first start of 0.1.9: the old record is removed by itself, and the log says so once.
- **A lost card is called a lost card.** When the driver loses a card (for example one that drops off the bus), the log now
  says that the driver lost the card and that a restart of the computer brings it back, instead of blaming DynoHash's kernel
  or saying the card "is not stable at stock settings". The card check that DynoHash sends (when speed stats are on) gives
  this case and a self-test that did not finish their own short codes, and it now carries the NVIDIA driver version
  whenever the driver can report it, not only for cards DynoHash was tuning.
- **HiveOS / mmpOS (`--os-oc`): DynoHash's own leftover settings are no longer taken for the rig's.** If a dyno pull or a
  tuned run was ended hard, its power limit and clock offset could stay on a card, and a later start without tuning could
  then make DynoHash treat them as the rig OS's own overclock and keep them. Now only a run that read and put back a card's
  rig settings marks them as clean, so the next tuning start (or `dynohash restore`) puts such a leftover back.
- The HiveOS start script's comment now says what it really does (it starts the miner as a child process; Hive's stop still
  reaches it).
- Crash logs and `dynohash diag-bundle` remove the computer name in more cases: also where it is written several times in a
  row, or right next to other letters or digits.

## 0.1.8 (2026-11-15)

0.1.8 also carries everything that was ready for 0.1.7, which was not released on its own.

- **Press Start and it mines, within seconds.** DynoHash no longer tests kernels or runs a dyno pull before the first share
  (on a first start that took about 10 minutes, behind a screen that only said it was loading). Each card has one kernel in
  this release, the fastest we measured for its model, and nothing tries or picks another. A card you have not tuned mines on
  DynoHash's default tune for its model: that kernel at the card's own power limit, with no clock or voltage changes. The
  dyno pull is the one button for tuning and never starts by itself: the quick pull takes about 6 minutes a card (measured on
  NVIDIA cards) and the full pull about 30 minutes or more; it no longer tests kernels or
  takes a separate stock reading first: it goes through the power steps from the lowest up. On the command line, `dynohash mine`
  uses a saved tune without `--autotune`; `--autotune` still tunes a card that has no tune before it mines, and `--no-tune`
  leaves every card alone.
- **After updating from 0.1.6, run one dyno pull.** A 0.1.6 tune was made on older kernels, so 0.1.8 keeps it in the file but
  does not use it: the card mines on the default tune (on an RTX 5080 that is faster anyway: 236 TH/s at 360 W against 221
  TH/s at 378 W), the Run screen says so, and the Dyno screen marks the old tune. One dyno pull (`dynohash tune` on a command
  line or HiveOS) tunes the card for 0.1.8. The same will happen after a later update that changes a card family's kernels:
  a saved tune belongs to the kernels it was made on.
- **The undervolt never goes deeper on its own.** While it mines, DynoHash still steps a card's undervolt back at the first
  error, but it no longer tries a deeper voltage after a day without errors: only a dyno pull you start does that.
- **Hot-spot limit 110 °C on a new install** (it was 100 °C). AMD cards protect themselves at about 110 °C; at 100 °C a
  Radeon AI PRO R9700 was held to its stock power (about 130 TH/s, against 140 TH/s with 110 °C). An installed DynoHash keeps
  the limit it has (the Run screen's Fan and power panel, Hot spot). NVIDIA cards report no hot spot, so nothing changes there.
- **Cards with nearly all their memory in use.** The new NVIDIA kernels need only about 0.2 GB of card memory, so an 8 GB
  card that also drives your desktop keeps its fast kernel. If other programs hold nearly all of a card's memory, that card
  mines on a kernel that fits what is left, at the card's own settings, and the Run screen says so; close them and restart
  mining for the faster one.
- **A card whose start-up check takes the PC down is stopped.** If that happens twice in a row, DynoHash stops starting that
  card and says what to send to support, until a DynoHash update changes its kernel or a driver update brings a new CUDA
  (AMD: HIP) version.
- **Faster on NVIDIA RTX 50 cards (every one we measured).** Two new kernels since 0.1.6 build their work on the chip and move almost nothing
  through card memory; 0.1.8's own kernel also keeps everything in registers. Each card at its own power limit, every share
  checked: first new kernel against 0.1.6, then 0.1.8's kernel on top of it: RTX 5090 +17% (575 W), then +5.0% (500 W);
  RTX 5080 +4% (360 W) / +7% (280 W), then +2.0% (360 W); RTX 5070 Ti +7% (300 W), then +3.3% (250 W); RTX 5070 +0.3%,
  then +2.0 to +2.8% (250 W); RTX 5060 Ti +5%, then +2.0% (180 W); RTX 5060 +2% (145 W). RTX PRO 4000 Blackwell: +21% from
  0.1.6 to 0.1.8 (145 W). 0.1.8's kernel also uses 3 to 7% less power for the same work.
- **Faster on RTX 40: the new kernel is now their default.** RTX 4090 +5%, RTX 4080 +19% (at a 224 W limit), RTX 4070 Ti
  +1%, RTX 4070 +4%, RTX 4060 Ti +4%, RTX 4060 +3%, each at its own power limit.
- **RTX 3080, 3080 Ti and 3090: +7 to +8%** on top of 0.1.6 (3090 and 3080 Ti at 350 W, 3080 at a 300 W limit).
- **RTX 3080 / 3090 and RTX 40: a faster kernel on top of those two, now their default.** RTX 4090 +2.2% (450 W and 350 W),
  RTX 4070 +2.2% (200 W), RTX 3090 +1.9% (350 W and 280 W), RTX 3080 +3.3% (a heat-limited card), and 1 to 2% less power
  for the same work.
- **CMP 170HX and A100: a new default kernel.** CMP 170HX 64 GB +5.1% (+4.4% in a second, longer test), CMP 170HX 40 GB
  +10.2%, A100 PCIe 40 GB +19.4%, each at its host's 250 W limit, and more work per watt (1.5 times on the CMP 170HX 64 GB,
  about 1.2 times on the others).
- **RTX 3060, 3060 Ti, 3070, 3070 Ti and RTX A-series: a newer kernel by default.** In our tests on rented cards at their own
  power limits: RTX 3060 (12 GB) +6.6% (170 W); RTX 3060 Ti +8.0%, then +1.9% more on 0.1.8's newest kernel (200 W); RTX 3070
  +5.4% (220 W, a card whose clock was free); RTX 3070 Ti +4.4%, then +1.5% (310 W); RTX A4000 +12.9% (140 W); RTX A2000 12GB
  +11.5% (70 W).
- **Data-centre and workstation cards:** NVIDIA A2, A16 and A40 now use the new kernel by default (A16 +13.8% per GPU, A2
  +8.5%, A40 +8.1%); the L4 is +23% and the L40S about +22%.
- **Memory clock on NVIDIA RTX 30, 40 and 50 cards, set by itself.** Most of these cards need little memory speed for Pearl,
  so with the memory at 810 MHz the watts it no longer draws go to the chip. The first time a card mines with this version
  (and after a driver update, or when its kernel changes), a check of under two minutes compares its own speed at
  its normal memory clock and at 810 MHz at the same power limit, and keeps 810 MHz only if the card is not slower there by
  more than the measurement's noise. On rented cards at their own power limits it kept 810 MHz on the RTX 3080 (+1.5 to +2.6%,
  two cards), RTX 3090 (+3.1%), RTX 4070 Ti SUPER (+0.3%) and, within its noise and with less power, the RTX 5060 Ti, 5070 and
  5090; an RTX 4060 Ti sits at the edge at its 165 W limit (kept once, not kept once). In the miner's own bench, every share
  checked, at the card's default power limit and at a lower one: RTX 3080 +1.6% (370 W) and +4.8% (280 W), RTX 3090 +2.8% (390
  W) and +8.9% (280 W), RTX 4060 Ti +0.5% (165 W) and +3.3% (130 W), RTX 4070 Ti SUPER +0.2% (295 W) and +1.1% (230 W), RTX
  4090 +0.8% (450 W) and +2.5% (350 W), RTX 5060 Ti -0.4% (180 W, 4.0% less power) and -0.7% (150 W, 3.8% less power), RTX
  5070 -0.4% (250 W, 3.7% less power) and +0.4% (190 W), RTX 5090 -0.2% (575 W, 1.6% less power) and +1.3% (450 W). The RTX
  3060, 3060 Ti and 3070 mined about 94 to 95% slower at 810 MHz on their old kernel; on their new one the check measures
  again. Off in Settings
  ("Lower the memory speed on RTX 30/40/50 cards") or with `--mem-clock stock`. On HiveOS and mmpOS a memory clock lock or
  offset the rig OS set before DynoHash starts is left as it was set (by `mine` and `dynohash tune`). A memory clock lock set
  by anything else while DynoHash mines may be reset when it stops. On Windows the
  DynoHash helper sets it: a test build ran on one Windows PC with a real RTX card; there the memory check kept the card's
  normal clock, and mining while holding 810 MHz has not yet run on Windows. RTX 20, GTX, CMP and data-centre cards never get the automatic 810 MHz (on data-centre Ampere cards a dyno pull still
  tries memory clocks, as before). The memory goes back to normal when DynoHash stops (after a crash or a forced stop: at the
  next start or with `dynohash restore`; on Windows the helper also gives it back). A normal stop gives it back while the card
  still works; after a forced stop, or a stop before mining had started, a card that sits at 810 MHz at idle by itself (some
  desktop cards do) reads the same as held, so DynoHash says in one line that the give-back is not confirmed yet (not an
  error; the next start or the next time the card mines settles it).
- **Your own card settings come back.** If a card has a power limit or a clock / voltage offset that you set yourself in
  another tool, DynoHash now writes it down before it changes anything, says so in the log ("GPU 0: your own setting (power
  limit 378.00 W (105%)) is kept on record; DynoHash uses its own while it mines and puts yours back when it stops"), and
  puts it back when it stops: after Stop, Ctrl+C or a dyno pull. After a crash or a force-quit `dynohash restore` puts it
  back at once (the app runs it right away); a new start takes the card again and puts your setting back when that run stops.
  Before, the card was left at stock and you had to set it again. DynoHash still tunes from stock while it has the card, and
  the last line of a run or a pull ("cards are back ...") is now printed only after every card was read again. Two limits: a
  clock offset above +250 MHz, or a negative one, is not put back (DynoHash never sets one and tells you at the start); your
  power limit still is. And a power limit within half a percent of the card's default counts as the default. `dynohash
  restore` now leaves a card alone that DynoHash did not set; `dynohash restore --stock` puts every card at stock. A card
  that still carries DynoHash's own mark from a run that was force-quit (a fan floor it held, its memory clock hold) goes to
  stock: what is on it is DynoHash's leftover, not yours. Closing the miner's console window on Windows (or logging off)
  gives DynoHash about 4 seconds to put the cards back; when that is not enough it counts as a force-quit. On Windows this
  needs this version's DynoHash helper: reinstall DynoHash. With an older helper still installed DynoHash tells you at the
  start that your setting will NOT be put back. Installing or updating DynoHash puts every NVIDIA card to stock once (the
  helper restarts): set your own setting again after an install. After updating from an older version that was force-quit,
  restart the computer or run `dynohash restore --stock` once: a tune that version left on a card can otherwise be taken for
  your own setting. Confirmed on a real card so far: an NVIDIA card under Linux. The Windows path (through the helper) and
  AMD cards are covered by tests only and are not yet confirmed on a real card.
- **Stop works at once, and kernels are no longer lost.** In earlier versions a Stop during the start-up kernel test was not
  heard: the app ended the miner after 30 seconds, and the kernel being tested was left out on that card for good. 0.1.8 has
  no start-up kernel test, a Stop during a dyno pull ends it at once and mining stays stopped, and kernels that were left out
  the old way no longer matter: each card simply runs its one kernel. The app's own watchdog no longer restarts a miner in the
  middle of its start.
- **The PC stays awake while mining** and during a dyno pull (a sleep dropped the pool connection); on Linux it holds the
  system's sleep lock (a desktop's own automatic suspend has not been tried yet). Only sleep is blocked, so the screen still turns off and locks. Turn off "Keep this PC awake while mining" in Settings, or use
  `--allow-sleep` / `DYNO_ALLOW_SLEEP=1`, to let it sleep. A Linux service needs a small polkit rule (in the README.md that
  comes with the download).
- **Rigs (HiveOS, mmpOS):** to update, set the miner's Installation URL to the versioned link of the release
  (`.../releases/download/v0.1.8/dynohash-0.1.8.tar.gz`, or `dynohash-mmpos-0.1.8.tgz`) and apply; the fixed-name link does
  not update a rig.
- **TH per watt:** on the app's Run screen, at the end of the miner's status line (`| 238 W, 0.308 TH/W (1m speed)`), and in
  one line per card every 5 minutes. Only measured watts are used, never a guess.
- **Less system memory with the new kernels:** about 0.2 to 0.3 GB per card while mining (0.1.6: about 0.4 GB), with no
  rise at a job change.
- **Honest bench numbers:** `bench` and the dyno pull count exactly the passes they time. Older versions
  counted one pass more, up to about 7% high on slow cards (under 1% on most), so a 0.1.8 bench can read a little lower
  than an older one while the card mines as fast or faster. Pool speeds were always right.
- **`--os-oc` never runs a card above the rig's own power limit, to the watt**, also under the card's lowest percent step.
- The log, `bench` and `selftest-point` name the build; `bench` prints the work size the card ran.

## 0.1.6 (2026-11-11)

- **NOCK on Rellik Pool now pays.** 0.1.5 earned Pearl there but no NOCK, because that pool credits NOCK only for its own
  proof shape. With a NOCK address set, a card that has the kernel for it now mines that shape by itself: NVIDIA RTX 20 to
  RTX 50 and AMD RX 9000 (not the GTX 16 cards). It needs about 5 GB of free card memory; a card with less, or one that
  cannot start at that shape, mines Pearl at its own shape there, and the log and the status say so. The shape is chosen at
  start and kept for the run. It is slower on some cards than our own: about 12% on AMD (one R9700), and RTX 3080 / 3090
  mine it without their new kernel.
- **RTX 3080 and 3090 (and their Ti models): a new kernel.** It builds its work on the chip and moves almost nothing through
  card memory (0.3 GB on the card, 3 GB before). Same speed at the stock power limit, faster under any lower one. RTX 3090:
  +4% at 300 W, +9% at 280 W, +23% at 250 W. RTX 3080: +1 to 2% at 250-280 W, +9% at 220 W (one card of each, every share
  checked). Nothing to set: these cards use it by themselves. Other cards keep their kernel; a saved dyno pull's kernel pick
  is made again once.
- **Pearlhash is no longer in the NOCK pool list.** Its servers refuse the standard mining login, so DynoHash cannot
  mine there.
- **F2Pool** is in the pool list (log in with your F2Pool account name). A backup pool that will refuse your login (a wallet
  on F2Pool, an F2Pool account name elsewhere) is pointed out at start.
- **Fewer reconnects:** a healthy pool is no longer dropped between two jobs. A silent pool is now left after 10 minutes,
  not 60 seconds (0.1.5 lost 2 to 4% of mining time to needless reconnects).
- **Shorter pause at a job change:** the work for a new job is prepared 4 to 5 times faster and while the cards finish the
  pass in flight.
- **Less memory:** at the Rellik NOCK shape the miner keeps about 0.2 GB of system memory per card instead of 4.4 GB, and
  AMD cards use about 4.5 GB of card memory instead of 9.5 GB.

## 0.1.5 (2026-11-09)

- **NOCK merge mining:** add your Nockchain address (`--merge-nock`, or Settings, NOCK address) and the pools that pay NOCK
  too give it for the same work, with nothing slowed down: Pearlhash and LuckyPool through the login, Rellik Pool through its
  merge extension. Any other pool gets your Pearl wallet only, and the log says so. The NOCK address is guarded like your
  wallet. The dev fee never uses it.
- **Backup pools** use the same pool and server picker as the main pool (or a custom address). The confirm screen names
  each pool and server. A backup that will refuse your account (a Kryptex username on a non-Kryptex pool) is pointed out.
- **Failover:** a pool that stops sending work is left after 60 s, not after 3 minutes.
- **HiveOS:** a Hive power limit added after the first start is respected. A payout-guard stop shows a message on the
  dashboard instead of a restart loop. **mmpOS:** TLS is kept, stats work on any Api port, and `--autotune` is the quick pull.
- **Two Windows users on one PC:** uninstalling for one user no longer removes the helper another user's DynoHash uses.
  The app offers to repair a missing helper.
- **Speed stats** are sent every hour. `--stats off` turns off card checks too.
- **Crash logs:** a driver error on a card DynoHash is not mining on (a disabled card, or one another program uses) is noted
  in the log but no longer counts as a DynoHash crash.
- The Example rig shows the real version and says its numbers are example data. The quick dyno pull says about 10 minutes.

## 0.1.5-beta.1 (beta, 2026-11-09)

Everything in 0.1.4, plus:

- **NOCK merge mining:** add your Nockchain address (`--merge-nock`, or Settings, NOCK address) and the pools that pay NOCK
  too give it for the same work, with nothing slowed down: Pearlhash and LuckyPool through the login, Rellik Pool through its
  merge extension. Any other pool gets your Pearl wallet only, and the log says so. The NOCK address is guarded like your
  wallet. The dev fee never uses it.
- **Backup pools** use the same pool and server picker as the main pool (or a custom address). The confirm screen names
  each pool and server. A backup that will refuse your account (a Kryptex username on a non-Kryptex pool) is pointed out.
- **Failover:** a pool that stops sending work is left after 60 s, not after 3 minutes.
- **HiveOS:** a Hive power limit added after the first start is respected. A payout-guard stop shows a message on the
  dashboard instead of a restart loop. **mmpOS:** TLS is kept, stats work on any Api port, and `--autotune` is the quick pull.
  (A beta has no rig packages: these reach HiveOS and mmpOS with the next release.)
- **Two Windows users on one PC:** uninstalling for one user no longer removes the helper another user's DynoHash uses.
  The app offers to repair a missing helper.
- **Speed stats** are sent every hour. `--stats off` turns off card checks too.
- The Example rig shows the real version and says its numbers are example data. The quick dyno pull says about 10 minutes.

## 0.1.4 (2026-11-09)

- **Backup pools:** add backup pools in Settings (or `--backup-pool` on the command line). If your pool gives no work (3 failed connections in a row, or no job for 60 s), DynoHash mines on the next one with the same account and worker, and goes back when your pool answers again. Your pool's other regional servers are added on their own (`--no-regional-backup` turns that off). The Run screen shows which server is in use. HiveOS: extra Pool URL lines in the flight sheet are backups; mmpOS: a repeated pool is a backup.
- **Payout guard** covers the backup pools you name, the same way as your main pool.
- **More NVIDIA cards:** GTX 16 series, CMP 30HX, T400-T2000 and Tesla V100 now mine with a DP4A kernel (in our tests a GTX 1660 Ti does about 8.7 TH/s, a V100 about 26). Faster defaults for the CMP 170HX and A100 and for the H100.
- **CMP 170HX:** a card that looks locked gets one line in the log and a note on its card in the app, with a link to the [unlock guide](https://dynohash.com/guides/cmp-170hx/). DynoHash does not unlock cards.
- **Dev fee:** if a fee server gives no work, the fee connects to another one (Kryptex's other servers, then HeroMiners), and your cards mine for you while it waits instead of sitting idle. The fee itself is unchanged.
- **Crash logs:** a computer or user name that appears several times in a row is now always removed from a log before it is sent (it could slip through once).

## 0.1.3 (2026-11-09)

- **NVIDIA tuning:** the dyno pull now tunes NVIDIA cards too: power limit and core clock boost, every share still checked on your CPU. On our RTX 2080 a pull as a normal Windows user went from 47.9 TH/s at stock to 61.5 TH/s at 171 W. On Windows a small DynoHash Helper service (installed once, with one admin prompt) sets the clocks and power for your account only.
- **Faster NVIDIA kernels:** new defaults for RTX 30, 40 and 50 (on our test cards an RTX 4090 at 450 W does about 296 TH/s, an RTX 5090 at 575 W about 360) and a faster GTX 10 kernel. GTX 10 cards get the clock boost only if the card accepts it; otherwise power limit only.
- **Watchdog:** if the miner stops answering, DynoHash restarts it; if the app and the miner are both gone, the helper starts the app again. A card that keeps failing is stepped back and then mined at stock. Optional: restart the PC when a card falls off the bus (off by default, at most 3 times a day). On HiveOS, Hive's own watchdog stays in charge.
- **Tune all cards:** one button on the Dyno screen tunes each card in turn while the others keep mining.
- **Built-in GPUs and cards DynoHash cannot control:** listed on the Dyno screen with the reason, and a kernel check finds their fastest kernel without changing any settings. NVIDIA cards show watts, temperatures, fan and clocks on Linux and Windows.
- **HiveOS:** the AMD runtime is in the package, so AMD rigs need nothing extra; the AMD warning shows only on AMD rigs. Hive's overclock is a ceiling the tune stays under and comes back when DynoHash stops, also after a crash. The first autotune is the quick pull and shows its speed in Hive.
- **Diagnostic logging and crash logs** from the 0.1.2 betas: Settings > Diagnostic logging (Normal by default), `diag-bundle` makes one cleaned zip of the logs to send us, and "Send crash logs to help fix problems" is off unless you turn it on.
- Windows Defender sometimes flags a new miner build. If it does, [here is what to do](https://github.com/dynohash/dynohash/blob/main/DEFENDER.md).

## 0.1.2-beta.3 (beta, 2026-11-08)

Everything in 0.1.2-beta.2, plus:

- **NVIDIA tuning:** the dyno pull now tunes NVIDIA cards too: power limit and core clock boost, every share still checked on your CPU. On our RTX 2080 a normal-user Windows pull went from 47.9 TH/s at stock to 61.5 TH/s at 171 W. On Windows a small DynoHash Helper service (installed once, with one admin prompt) sets the clocks and power for your account only; nothing else can use it.
- **Watchdog:** if the miner stops answering, DynoHash restarts it; if the app and the miner are both gone, the helper starts the app again. A card that keeps failing is stepped back and then mined at stock. Optional: restart the PC when a card falls off the bus (off by default, at most 3 times a day). On HiveOS, Hive's own watchdog stays in charge.
- **Tune all cards:** one button on the Dyno screen tunes each card in turn while the others keep mining.
- **Built-in GPUs and cards DynoHash cannot control:** listed on the Dyno screen with the reason, and a kernel check finds their fastest kernel without changing any settings. NVIDIA cards show watts, temperatures, fan and clocks on Linux and Windows.
- **Faster kernels:** new defaults for RTX 30, 40 and 50 and a faster GTX 10 kernel (a GTX 1080 Ti went from 12.2 to 15.7 TH/s at 250 W in our test). GTX 10 cards get the clock boost only if the card accepts it; otherwise power limit only.
- **HiveOS (in the next release's HiveOS package; a beta has none):** the AMD runtime is in the package, so AMD rigs need nothing extra; the AMD warning shows only on AMD rigs. Hive's overclock is a ceiling the tune stays under and comes back when DynoHash stops, also after a crash. The first autotune is the quick pull and shows its speed in Hive.
- Beta error reports now carry each card's own shares and clocks.

## 0.1.2-beta.2 (beta, 2026-11-08)

Same as 0.1.2 with extra logging to help us fix problems; sends error reports, never your wallet.

- **Faster on RTX 50 and RTX 40:** new default kernels. An RTX 5080 at its stock 360 W did about 207 TH/s in our test.
- **Diagnostic logging (on in the beta):** card readings, GPU driver and PCIe errors and the miner's log, kept on your PC.
  Settings > Diagnostic logging: Normal, Full (much more detail, at most about 2 GB on disk) or Off.
- **`diag-bundle`** makes one zip of those logs to email us, cleaned first: no wallet, pool login or password, user or
  computer name, or IP address.
- **Send crash logs to help fix problems** (Settings, off unless you turn it on): when a card crashes or hangs, that cleaned
  log is sent to us, at most 3 a day, stored privately and deleted after 30 days.
- The beta's error reports and speed stats work as in 0.1.2-beta.1.

## 0.1.2 (2026-11-08)

- **Much faster on NVIDIA RTX 30, 40 and 50:** new default kernels for these cards. On our test cards: RTX 3080 about +48%, RTX 4070 SUPER +21%, RTX 4090 +22%, RTX 5080 +24% (204 vs 165 TH/s at 360 W).
- **11 new pools in the pool list:** 2Miners, AlphaPool, PearlFortune, LuckyPool, JetskiPool, Minerlab, Rabid Pool, Linkrra, Skypool, Suprnova and Rellik Pool, beside Kryptex, HeroMiners and K1Pool. DynoHash still never picks a pool for you.
- **Plain proofs for pools that do not use compressed ones.** A pool that does not confirm gzip proofs now gets plain proofs instead of being refused, so pools such as Suprnova work. Every share is still checked on your CPU before it is sent.
- **Pools that want the login first** (AlphaPool) now connect: DynoHash reconnects and sends the login before anything else.
- **One payout line per pool** in the pool picker, taken from the pool's own page. Pool fees are no longer shown; each pool's page has them.
- **Track has no fan limit now:** it goes for the most profit, and your temperature limit still protects the card. Street keeps its 65% fan limit. A Track level you never edited drops the old 80% limit; a fan limit you set yourself is kept.
- **The dyno chart's power axis reads low to high** (70, 80, 90, 100, 110). Stock is still measured first.
- **New AMD kernels:** the Radeon AI PRO R9700 runs a persistent-workgroup kernel, and the Radeon 780M a wider RDNA3 kernel.
- **The dyno pull ranks Street and Track at the voltage offset they actually run at**, not at stock voltage.
- **Windows Defender help:** dynohash.exe now names its publisher and version in Properties > Details. If Defender flags it anyway, [here is what to do](https://github.com/dynohash/dynohash/blob/main/DEFENDER.md).
- Card checks now tell a crash from a wrong answer. Fixes and more fuzz testing of what the miner reads from pools and servers.

## 0.1.1 (2026-11-07)

- **The levels have new names and jobs.** Street is quiet (fan up to 65%, tuned for efficiency). Track is the default:
  the most profit against your power cost (fan up to 80%). Nitrous is the most stable power after tuning (no fan cap,
  power up to what the card allows).
- **If you start the miner with `--preset track`: it means something new.** In v0.1.0 `track` had no fan cap and allowed
  +10% power. Now `track` holds the fan under 80% and tunes for profit. For the old behaviour use `--preset nitrous`.
  `--preset strip` (the old default) now means `track`. The miner says this once in the log when it starts.
- `--tune-mode` now always wins when you give it. Left out, the level picks: Street efficiency, Track profit (the fastest
  stable setting when no coin rate is known), Nitrous max-hash.
- The dyno pull keeps under your temperature limit (`--temp-limit`, or the app's setting): it does not pick a power whose
  hot spot reaches it.
- While mining, power is trimmed at once when the hot spot reaches your limit. The fan is raised first only in the band
  just under the limit.
- A card running deeper than -60 mV keeps its crash record for as long as it runs there. If the PC hangs, the next start
  steps that card back two notches instead of trying the same voltage again.
- A level you edit is never deeper than what the dyno pull proved on the card. Settings shows the voltage really used, and
  says why when it is shallower than you typed.
- The app reads the current coin rate (for "per day" figures) whether speed stats are on or off. That request sends
  nothing about you; Settings > What is sent says so.
- A card you keep at stock is never lifted by Nitrous.

## 0.1.0 (2026-11-06)

- First public release: Pearl (PRL) mining, the dyno pull, time slips and The Strip.
- Windows installer and command line, Linux .deb, AppImage and command line, HiveOS and mmpOS packages.

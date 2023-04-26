注意: このダウンロード用CSVはまだベータ版提供であり、スキーマも含めて変更される可能性があります。<br>
Note: This CSV for download is still a beta offering and is subject to change, including the schema.


***

This is a schema information for results data that can download from https://stat.ink/downloads .<br>
The files are updated between approximately 0:00 UTC and 3:00 UTC.

- The CSV is encoded in UTF-8.
- If line starts with `#`, the line is a comment.
- Private jobs are not output.
- Jobs with disconnected players are not output.
- **Surprisingly, there are columns where JSON is stored.** If you do not use an appropriate parser, you can't read the CSV correctly.

# CSV Schema

| Column # | Column Name | Type | Example | Meaning |
|----------|-------------|------|---------|---------|
| 0 | season | string | `Drizzle Season 2022` | |
| 1 | rotation | datetime | `2022-10-05T00:00:00+00:00` | The rotation starts at |
| 2 | game-ver | string | `1.1.2` | |
| 3 | lobby | key-string | `normal` | `normal`: Normal rotation (standard job)<br>`big_run`: Big Run<br>`eggstra_work`: Eggstra Work |
| 4 | stage | key-string | `meuniere` | https://stat.ink/api-info/stage3 |
| 5 | cleared | boolean | `TRUE` | Is cleared standard waves (this does not reflects Xtrawave results) |
| 6 | cleared-waves | integer | `3` | Number of cleared standard waves |
| 7 | salmometer | integer | `5` | `[0, 5]`, Salmometer level. Salmometer aka "smell" |
| 8 | king-salmonid | key-string | `yokozuna` | https://stat.ink/api-info/boss-salmonid3 |
| 9 | cleared-extra | boolean | `TRUE` | Is defeated the King Salmonid |
| 10 | hazard-level | integer | `201` | Hazard Level, `201` means "201%" |
| 11 | title-before | key-string | `eggsecutive_vp` | https://stat.ink/api-info/salmon-title3<br>The title, before the job. In most cases, this will be set to a guessed value. |
| 12 | title-rank-before | integer | `420` | In this example, "Eggsecutive VP 420 / 999"<br>In most cases, this will be set to a guessed value. |
| 13 | title-after | key-string | `eggsecutive_vp` | |
| 14 | title-rank-after | integer | `440` | |
| 15 | golden-egg | integer | `102` | Team total number of Golden Eggs delivered |
| 16 | power-egg | integer | `6114` | Team total number of Power Eggs collected |
| 17 | gold-scale | integer | `0` | Obtained Golden fish scales |
| 18 | silver-scale | integer | `1` | Obtained Silver fish scales |
| 19 | bronze-scale | integer | `9` | Obtained Bronze fish scales |
| 20 | job-point | integer | `456` | `job-point` = `job-score` * `job-rate` + `job-bonus`<br>See in-game results and SplatNet 3 | 
| 21 | job-score | integer | `132` |
| 22 | job-rate | number | `2.7` |
| 23 | job-bonus | integer | `100` |
| 24 | wave-1-hazard-level | integer | | Eggstra Work only, Hazard Level of Wave 1 |
| 25 | wave-1-water-level | key-string | `normal` | Water Level (Tide)<br>`high`, `normal` or `low` |
| 26 | wave-1-event | key-string | | https://stat.ink/api-info/salmon-event3 |
| 27 | wave-1-golden-quota | integer | `27` | |
| 28 | wave-1-golden-delivered | integer | `35` | |
| 29 | wave-1-golden-appearances | integer | `60` | |
| 30 | wave-1-special-uses | JSON | `{"tripletornado":1}` | https://stat.ink/api-info/weapon3<br>In this example, a player used Triple Inkstrike once |
| 31 | wave-2-hazard-level | integer | | |
| 32 | wave-2-water-level | key-string | `normal` | |
| 33 | wave-2-event | key-string | `griller` | |
| 34 | wave-2-golden-quota | integer | `29` | |
| 35 | wave-2-golden-delivered | integer | `30` | |
| 36 | wave-2-golden-appearances | integer | `35` | |
| 37 | wave-2-special-uses | JSON | `{...}` | |
| 38 | wave-3-hazard-level | integer | | |
| 39 | wave-3-water-level | key-string | `low` | |
| 40 | wave-3-event | key-string | `cohock_charge` | |
| 41 | wave-3-golden-quota | integer | `31` | |
| 42 | wave-3-golden-delivered | integer | `37` | |
| 43 | wave-3-golden-appearances | integer | `81` | |
| 44 | wave-3-special-uses | JSON | `{...}` | |
| 45 | wave-4-hazard-level | integer | | (Wave 4 and 5: Eggstra Work only) |
| 46 | wave-4-water-level | key-string | | |
| 47 | wave-4-event | key-string | | |
| 48 | wave-4-golden-quota | integer | | | 
| 49 | wave-4-golden-delivered | integer | | |
| 50 | wave-4-golden-appearances | integer | | |
| 51 | wave-4-special-uses | JSON | | |
| 52 | wave-5-hazard-level | integer | | |
| 53 | wave-5-water-level | key-string | |
| 54 | wave-5-event | key-string | |
| 55 | wave-5-golden-quota | integer | | |
| 56 | wave-5-golden-delivered | integer | | |
| 57 | wave-5-golden-appearances | integer | | |
| 58 | wave-5-special-uses | JSON | | |
| 59 | xtrawave-hazard-level | integer | | *This column is not used* |
| 60 | xtrawave-water-level | key-string | `low` | |
| 61 | xtrawave-event | key-string | | *This column is not used* |
| 62 | xtrawave-golden-quota | integer | | *This column is not used* |
| 63 | xtrawave-golden-delivered | integer | | *This column is not used* |
| 64 | xtrawave-golden-appearances | integer | `36` | |
| 65 | xtrawave-special-uses | JSON | `{...}` | |
| 66 | player-1-special | key-string | `nicedama` | The special weapon that assigned to Player 1 |
| 67 | player-1-golden-egg | integer | `30` | Delivered by Player 1 |
| 68 | player-1-assists | integer | `1` | |
| 69 | player-1-power-egg | integer | `1337` | Collected by Player 1 |
| 70 | player-1-rescues | integer | `1` | In this example, Player 1 rescued his/her teammate once |
| 71 | player-1-rescued | integer | `2` | In this example, Player 1 was rescued twice by teammates |
| 72 | player-1-defeat-boss | integer | `18` | |
| 73 | player-1-weapon-wave-1 | key-string | `lite4k` | https://stat.ink/api-info/weapon3 |
| 74 | player-1-weapon-wave-2 | key-string | `sshooter` | |
| 75 | player-1-weapon-wave-3 | key-string | `variableroller` | |
| 76 | player-1-weapon-wave-4 | key-string | | |
| 77 | player-1-weapon-wave-5 | key-string | | |
| 78 | player-1-weapon-xtrawave | key-string | `pablo` | |
| 79-91 | (player-2) | | | |
| 92-104 | (player-3) | | | |
| 105-117 | (player-4) | | | |
| 118 | boss | `JSON` | `{"bakudan":{"appearances":3,"defeated":2}}` | In this example, Steel Head appeared 3 times and was defeated 2 times |
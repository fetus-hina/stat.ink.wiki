not detailed, for stat.ink API pro**fresh**ionals:

# Request
Endpoint URL: `https://stat.ink/api/v3/battle`  
Request Method: `POST` or `PUT`  
Authorization: Required, HTTP Header bearer auth only  
Content-Type: `application/x-msgpack`  

| name | type | example | info |
|-|-|-|-|
|`test`|boolean|`"no"`|If `"yes"`, validation only. Defaults to `"no"` |
|`uuid`|uuid-string|`"ca1e4d9d-837f-4c16-853b-570bb1af2b2b"`| Set SplatNet3's battle UUID if you know |
|`image_judge`| image | | a screenshot image of Judd (referee) and teams' pts |
|`image_result` | image | | a screenshot image of scoreboard (8 players shown) |
|`image_gear` | image | | a screenshot image of user's gears |
|`lobby`|key-string|`"regular"`|one of `regular`, `bankara_challenge`, `bankara_open`, `private`<br>[JSON] https://stat.ink/api/v3/lobby |
|`rule`|key-string|`"nawabari"`|one of `nawabari`(TW), `area`(SZ), `hoko`(RM), `yagura`(TC), `asari`(CB)<br>[JSON] https://stat.ink/api/v3/rule |
|`stage`|key-string|`"yunohana"`| https://stat.ink/api-info/stage3<br>[JSON] https://stat.ink/api/v3/stage |
|`weapon`|key-string|`"wakaba"`| https://stat.ink/api-info/weapon3<br>[JSON] https://stat.ink/api/v3/weapon |
|`result`|key-string|`"win"`|one of `win`, `lose`, `draw`|
|`knockout`|boolean|`"no"`|for TW, set `null` or not sending|
|`rank_in_team`|integer `[1, 4]`| `2` | position in scoreboard|
|`kill`|integer `[0, 99]`| `2` | |
|`assist`|integer `[0, 99]`| `3` | |
|`kill_or_assist`|integer `[0, 99]`| `5` | equals to `kill` + `assist` if you know them |
|`death`|integer `[0, 99]`| `4` | |
|`special`|integer `[0, 99]`| `6` | use count |
|`inked`|integer | `1000` | not including bonus |
|`our_team_inked` | integer | `2000` | TW, not including bonus |
|`their_team_inked` | integer | `1500` | TW, not including bonus |
|`our_team_percent` | decimal `[0.0, 100.0]` | `55.5` | TW |
|`their_team_percent` | decimal `[0.0, 100.0]` | `41.6` | TW |
|`our_team_count` | integer `[0, 100]` | `100` | Anarchy |
|`their_team_count` | integer `[0, 100]` | `5` | Anarchy |
|`level_before`| integer | `10` | level ("ランク" in JA), before the battle |
|`level_after`| integer | `11` | level ("ランク" in JA), after the battle |
|`rank_before` | key-string | `"c+"` | one of `c-` ... `s+`, lowercase only<br>`/^[abcs][+-]?$/` except `s-`<br>[JSON] https://stat.ink/api/v3/rank |
|`rank_before_s_plus` | integer | `1` | S+ **_n_**.<br>i.e., <code>42</code> for S+ 42 |
|`rank_before_exp` | integer | `100` | |
|`rank_after` | key-string | | |
|`rank_after_s_plus` | integer | | |
|`rank_after_exp` | integer | | |
|`cash_before` | integer | `10000` | | |
|`cash_after` | integer | `11000` | | |
|`our_team_players` | array of [player struct](#player-structure) | `[{...},{...},{...},{...}]` | Good guys scoreboard data (1-4 elements) |
|`their_team_players` | array of player struct | | Bad guys scoreboard data (1-4 elements) |
|`note` | string | | public note |
|`private_note` | string | | private note |
|`link_url` | http-url-string | `https://example.com/` | IDN is not allowed, it will be public |
|`agent` | string (1 ≦ length ≦ 64) | `"the super client"` | your client name * |
|`agent_version` | string (1 ≦ length ≦ 255) | `"v1.0.0"` | its version *<br>Stat.ink doesn't care the value of this entry. You can send any information to identify the version. **Be careful not to be too verbose about the user.** Maximum possible information would be OS type ("Windows", "macOS"), browser type ("Chrome", "Firefox"), and/or architecture type ("x64", "ARM").  |
|`automated` | boolean | `"yes"` | set `"yes"` if the client is operating in automatic mode |
|`start_at` | unix-time | `1599577200` | the battle starts at |
|`end_at` | unix-time | `1599577380` | the battle ends at |

## player structure

- For the player themselves, the same data will be sent twice in the main structure and this player structure.
- See above for description of duplicate items such as `kill`.

| name | type | example | info |
|-|-|-|-|
| `me` | boolean | `"yes"` | set `"yes"` if the player is "current" user. otherwise, set `"no"`. |
| `rank_in_team` | integer `[1, 4]` | `1` | position in scoreboard |
| `name` | string (1 ≦ length ≦ 10) | `"なぎさのこあくま"` | the player's name |
| `number` | integer `[0, 9999]` | `1112` | `#1112` in splashtag |
| `weapon` | key-string | `"dynamo"` | |
| `inked` | integer | `903` | not including bonus |
| `kill` | integer | `3` | |
| `assist` | integer | `0` | |
| `kill_or_assist` | integer | `3` | |
| `death` | integer | `5` | |
| `special` | integer | `1` | |
| `disconnected` | boolean | `"no"` | set `"yes"` if the player disconnected. otherwise, set `"no"`.

## types

- range (like `[1, 4]`): See [this](https://en.wikipedia.org/wiki/Interval_(mathematics))

- boolean: `"yes"` or `"no"`. Be careful - it is not a native boolean type, it is a string.  
  (Note: internally, it accepts native boolean value, but the MsgPack library does not support them.)
- http-url-string: HTTP or HTTPS URL. IDN (Internationalized Domain Names) are not supported. It might work if Punycode encode is done on the client side.
- unix-time: integer, **seconds** from 1970-01-01T00:00:00+00:00 without leap seconds. Be careful if the client using JavaScript -- its time unit is milliseconds, so it must be 1/1000.
- uuid-string: case insensitive string(lowercase recommended), `"00000000-0000-M000-N000-000000000000"` format, version 1, 3, 4 or 5 is required (M=1, 3, 4, 5). RFC 4122 variant is required (N=8, 9, a, b).
- image: send image binary as binary-string.
  - filesize limit: up to 3 mebibytes (MiB)
  - width: 100 ≦ width ≦ 3840 (typ. 1280 or 1920)
  - height: 100 ≦ height ≦ 2160 (typ. 720 or 1080)
  - format: JPEG or PNG

## agent

The agent parameters must send both or omit both.  
You cannot send only names.

# Response

## Successful (`test=yes`)

Status: HTTP 200 OK  
Content-Type: application/json  
Content: `{"error": null}`

See the `200`.

## Successful (`test=no`)

Status: HTTP 201 Created  
Content-Type: application/json  
Content: See example below
Headers:
  - `Location`: Public URL, the user can access this URL to view the detail page.
  - `X-Api-Location`: API URL
  - `X-User-Screen-Name`: `@username` (without `@`)
  - `X-Battle-ID`: Battle UUID (The **ID assigned by the server** is set, which is **different from the parameter**.)

If a battle with the same uuid parameter is submitted within 24 hours (not 1 day; DST related),
it will not be created a duplicate data, but will return the same data as before.

### Example of result

- You should **not** expect order.
- You should **not** expect JSON to be **pretty printed**.
- You should **not** expect the time zone is **UTC**.
- You should expect that most values **can be null**.
- You should expect that keys not listed will be present.

```js
{
    "id": "00f321a8-4ce7-458c-8fd5-68c82242afe2",
    "url": "https://stat.ink/@fetus_hina/spl3/00f321a8-4ce7-458c-8fd5-68c82242afe2",
    "images": {
        "judge": "https://img.stat.ink/spl3/a7/a7e83f69-61b6-42f1-88b2-546ebf3ac28c.jpg",
        "results": "https://img.stat.ink/spl3/5e/5efbead2-e301-452d-8102-25be12daf6ae.jpg",
        "gear": "https://img.stat.ink/spl3/2b/2b7f5706-a1db-433a-a08c-378bd25330cc.jpg"
    },
    "user": {
        "id": 1,
        "name": "ひな",
        "screen_name": "fetus_hina",
        "url": "https://stat.ink/@fetus_hina"
    },
    "lobby": {
        "key": "regular",
        "name": {
            "en_US": "Regular Battle",
            "ja_JP": "レギュラーマッチ"
        }
    },
    "rule": {
        "key": "nawabari",
        "name": {
            "en_US": "Turf War",
            "ja_JP": "ナワバリバトル"
        },
        "short_name": {
            "en_US": "TW",
            "ja_JP": "ナワバリ"
        }
    },
    "stage": {
        "key": "namero",
        "aliases": [
            "metalworks",
            "mincemeat_metalworks"
        ],
        "name": {
            "en_US": "Mincemeat Metalworks",
            "ja_JP": "ナメロウ金属"
        },
        "short_name": {
            "en_US": "Metalworks",
            "ja_JP": "ナメロウ"
        },
        "area": null,
        "release_at": {
            "time": 1662649200,
            "iso8601": "2022-09-08T15:00:00+00:00"
        }
    },
    "weapon": {
        "key": "hokusai",
        "aliases": [
            "octobrush",
            "1110"
        ],
        "type": {
            "key": "brush",
            "aliases": [],
            "name": {
                "en_US": "Brushes",
                "ja_JP": "フデ"
            }
        },
        "name": {
            "en_US": "Octobrush",
            "ja_JP": "ホクサイ"
        },
        "main": "hokusai",
        "sub": {
            "key": "kyubanbomb",
            "aliases": [],
            "name": {
                "en_US": "Suction Bomb",
                "ja_JP": "キューバンボム"
            }
        },
        "special": {
            "key": "shokuwander",
            "aliases": [],
            "name": {
                "en_US": "Zipcaster",
                "ja_JP": "ショクワンダー"
            }
        },
        "reskin_of": "hokusai"
    },
    "result": "win",
    "knockout": null,
    "rank_in_team": 2,
    "kill": 4,
    "assist": 2,
    "death": 3,
    "special": 5,
    "inked": 1024,
    "our_team_inked": 8192,
    "their_team_inked": 7000,
    "our_team_percent": null,
    "their_team_percent": null,
    "our_team_count": null,
    "their_team_count": null,
    "level_before": 2,
    "level_after": 3,
    "rank_before": null,
    "rank_before_s_plus": null,
    "rank_before_exp": null,
    "rank_after": null,
    "rank_after_s_plus": null,
    "rank_after_exp": null,
    "cash_before": 123,
    "cash_after": 150,
    "note": "note",
    "private_note": "private_note",
    "link_url": "https://example.com/",
    "game_version": {
        "tag": "1.1.0",
        "name": {
            "en_US": "v1.1.0",
            "ja_JP": "v1.1.0"
        },
        "release_at": {
            "time": 1661990400,
            "iso8601": "2022-09-01T00:00:00+00:00"
        }
    },
    "user_agent": {
        "name": "dev",
        "version": "1.2.3"
    },
    "automated": true,
    "start_at": {
        "time": 1662928555,
        "iso8601": "2022-09-11T20:35:55+00:00"
    },
    "end_at": {
        "time": 1662928735,
        "iso8601": "2022-09-11T20:38:55+00:00"
    },
    "period": {
        "period": 230962,
        "from": "2022-09-11T20:00:00+00:00",
        "to": "2022-09-11T22:00:00+00:00"
    },
    "created_at": {
        "time": 1662928736,
        "iso8601": "2022-09-11T20:38:56+00:00"
    }
}
```

## Error (both `test=yes` and `test=no`)

Status: HTTP 400 Bad Request  
Content-Type: application/json  
Content: `{"error": { /* error information */ }}`
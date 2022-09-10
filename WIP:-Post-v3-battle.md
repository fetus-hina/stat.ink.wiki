not detailed, for stat.ink API pro**fresh**ionals:

# Request
Endpoint URL: `https://stat.ink/api/v3/battle`  
Request Method: `POST` or `PUT`  
Authorization: Required, HTTP Header bearer auth only  
Content-Type: `application/x-msgpack`  

| name | type | example | info |
|-|-|-|-|
|`test`|boolean|`"no"`|If `"yes"`, validation only. Defaults to `"no"` |
|`uuid`|uuid-string|`"ca1e4d9d-837f-4c16-853b-570bb1af2b2b"`| _Do not send at this time_ |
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
|`note` | string | | public note |
|`private_note` | string | | private note |
|`link_url` | http-url-string | `https://example.com/` | IDN is not allowed, it will be public |
|`agent` | string (1 ≦ length ≦ 64) | `"the super client"` | your client name * |
|`agent_version` | string (1 ≦ length ≦ 255) | `"v1.0.0"` | its version *<br>Stat.ink doesn't care the value of this entry. You can send any information to identify the version. **Be careful not to be too verbose about the user.** Maximum possible information would be OS type ("Windows", "macOS"), browser type ("Chrome", "Firefox"), and/or architecture type ("x64", "ARM").  |
|`automated` | boolean | `"yes"` | set `"yes"` if the client is operating in automatic mode |
|`start_at` | unix-time | `1599577200` | the battle starts at |
|`end_at` | unix-time | `1599577380` | the battle ends at |

## types

- boolean: `"yes"` or `"no"`. Be careful - it is not a native boolean type, it is a string.  
  (Note: internally, it accepts native boolean value, but the MsgPack library does not support them.)
- http-url-string: HTTP or HTTPS URL. IDN (Internationalized Domain Names) are not supported. It might work if Punycode encode is done on the client side.
- unix-time: integer, **seconds** from 1970-01-01T00:00:00+00:00 without leap seconds. Be careful if the client using JavaScript -- its time unit is milliseconds, so it must be 1/1000.
- uuid-string: case insensitive string(lowercase recommended), `"00000000-0000-M000-N000-000000000000"` format, version 1, 3, 4 or 5 is required (M=1, 3, 4, 5). RFC 4122 variant is required (N=8, 9, a, b).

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
Content: _The response body is a meaningless value at this time and will change in the future._  
Headers:
  - `Location`: Public URL, the user can access this URL to view the detail page.
  - `X-Api-Location`: API URL
  - `X-User-Screen-Name`: `@username` (without `@`)
  - `X-Battle-ID`: Battle UUID (The **ID assigned by the server** is set, which is **different from the parameter**.)

If a battle with the same uuid parameter is submitted within 24 hours (not 1 day; DST related),
it will not be created a duplicate data, but will return the same data as before.

## Error (both `test=yes` and `test=no`)

Status: HTTP 400 Bad Request  
Content-Type: application/json  
Content: `{"error": { /* error information */ }}`
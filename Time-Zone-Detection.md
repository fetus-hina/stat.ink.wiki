# Time Zone Detection

stat.ink estimates your time zone when you first access the site.  
The estimation is done in the following order:

  1. Restore the time zone from a [cookie](https://en.wikipedia.org/wiki/HTTP_cookie).

  2. Estimate your current location from your IP address.  
     The system uses a GeoIP library and database to estimate your time zone from the location.

  3. Select a time zone based on the display language of the application.  
     The display language is obtained from your browser (and/or OS) settings.

  4. If none of the above works, `Etc/UTC` is used.

The detected time zone is saved in a cookie, which is valid for one year (366 days) and is renewed on each access.
From then on, that time zone is used as long as the cookie remains.

## Estimate from the IP address

Using the GeoIP library, we can estimate your approximate location from your IP address.  
(Note: The location we can obtain here is accurate only to the city level at best, and we never learn your actual location.)

For example, the IP address assigned to the author's home resolves to “[Takatsuki](https://en.wikipedia.org/wiki/Takatsuki), Osaka, Japan, Asia” (34.8586°N 135.6061°E, accuracy radius: 500 km / 310 mi) with the “[Asia/Tokyo](https://en.wikipedia.org/wiki/Japan_Standard_Time)” time zone. This is accurate enough to estimate the time zone, yet it is about 10 km / 6 mi away from the actual home.

If the time zone estimated by GeoIP is one of “our known time zones,” it is used as is. These include `Asia/Tokyo`, `America/New_York`, and `Europe/Paris`.

See the list of “our known time zones” on this page: https://github.com/fetus-hina/stat.ink/wiki/Time-Zone-Support

Unfortunately, GeoIP may return time zones other than those listed above.  
In that case, we pick one of our known time zones that is “probably correct”: one that has the same UTC offset and abbreviation in both winter and summer.

For example, if GeoIP returns `Europe/Berlin`, we choose “Central European Time (`Europe/Paris`).”

If no substitute can be found, the system may fall back to a UTC offset time zone such as `Etc/GMT-9` (UTC+9; note that the sign is inverted in these identifiers).  
This format cannot express offsets with 30 minutes, so such a time zone has to be added to our list.

## Estimate from the application language

The rules above should determine the time zone in almost all cases; this mechanism exists just in case.

The system selects the following time zone according to the specified or detected language:

| Language | Time zone |
|----------|-----------|
| Deutsch | `Europe/Paris` |
| English (UK) | `Europe/London` |
| English (US) | `America/Los_Angeles` |
| Español (ES) | `Europe/Paris` |
| Español (MX) | `America/Mexico_City` |
| Français (FR) | `Europe/Paris` |
| Français (CA) | `America/New_York` |
| Italiano | `Europe/Paris` |
| Nederlands | `Europe/Paris` |
| Português (BR) | `America/Sao_Paulo` |
| Русский | `Europe/Moscow` |
| 日本語 | `Asia/Tokyo` |
| 한국어 | `Asia/Seoul` |
| 简体中文 | `Asia/Shanghai` |
| 繁體中文 | `Asia/Taipei` |

For languages not listed here, this step is skipped and `Etc/UTC` is used.

# Requesting a time zone addition

[See this page](https://github.com/fetus-hina/stat.ink/wiki/Time-Zone-Support#correction-requests-for-erroneous-or-incomplete-time-zones).

Qualtrics Piped Text Date Formats
=================================

The Qualtrics survey platform allows you to interpolate formatted dates and times anywhere that allows piped text: question text, parameters to API calls, embedded data. Unfortunately only a few formats are supported, and nowhere is the full range of format specifications documented.

CurrentDate and CurrentTime vs. OtherDate and OtherTime
-------------------------------------------------------
Arbitrary format specifications aren't allowed for `CurrentDate` and `CurrentTime`, but you can work around this by using a `OtherDate`/`OtherTime` with a zero offset. For instance, `${date://OtherDate/Y%2DMM%2DDD/+0%20days}` yields 2020-06-05, which is a valid ISO 8601 day specification, whereas `${date://CurrentDate/DS}` gives you 2020-6-5, which is not valid due to the single digit month and day.

Format specifications are comprised of metacharacters from the table below. Some, such as M and D, can be repeated to get leading 0's. Other characters are included verbatim, but non-alphanumeric characters should be URL-encoded as in the example above.

These formats probably correspond to some `strftime(3)` analogue, but I didn't try to figure out which standard library or framework they belong to.

| Character | Result                                                        |
| --------- | ------------------------------------------------------------- |
| a         | am/pm lowercase                                               |
| A         | AM/PM uppercase                                               |
| d         | day of month                                                  |
| D         | day of month?                                                 |
| e         | day of month?                                                 |
| E         | day of month?                                                 |
| g         | hour, single digit?                                           |
| G         | hour, single digit?                                           |
| h         | hour, two digit?                                              |
| H         | hour, two digit, 24-hour time?                                |
| i         | minute, single digit?                                         |
| k         | ???                                                           |
| l         | D/M/YYYY                                                      |
| L         | DD/MM/YYYY                                                    |
| m         | minute, two digit?                                            |
| M         | month number                                                  |
| Q         | ???                                                           |
| s         | second, two digit?                                            |
| S         | second, single digit                                          |
| w         | week of year?                                                 |
| W         | week of year?                                                 |
| x         | µsec since epoch                                              |
| X         | seconds since epoch                                           |
| Y         | year, four digit                                              |
| z         | timezone name (e.g. PDT)                                      |
| Z         | timezone offset with sign, leading 0, and colon (e.g. -07:00) |
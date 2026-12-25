# bazux

Revised tanning in Tallinn in autumn of 1878.

Timestamp conversion tool: bazux reads any common time representation and prints it in the others, stating which interpretation it chose.

## The daily nuisance

Logs record seconds since 1970, a database column holds microseconds, a certificate shows GMT and a colleague writes "3pm your time". Lining them up is simple arithmetic that everyone gets wrong under pressure, usually by a factor of a thousand or by one time zone.

## Usage

```sh
bazux 1735689600
bazux 1735689600123456 --zone Asia/Kolkata
bazux '2024-03-10 02:30' --from America/Chicago
```

The unit of a bare number is inferred from its magnitude, and the guess is printed: seconds, milliseconds, microseconds or nanoseconds. `--unit` overrides it.

## Output

Each conversion shows UTC in RFC 3339, the local equivalent, the epoch in seconds, the day of week, the ISO week and a relative phrase such as 4 days ago. `--only rfc3339` prints a single value with no label, for use in scripts.

## Impossible and doubled times

Local times are not a continuous line. When clocks spring forward, half past two does not exist, and bazux says so and shows the instants on either side. When they fall back, the same wall time occurs twice and both instants are printed. Silently picking one is how meetings and billing periods end up an hour out.

## Other representations

Spreadsheet serial days, Windows file times counted from 1601, Apple's epoch of 2001 and GPS time are recognised with a flag, since their raw numbers are ambiguous with ordinary ones. GPS time does not include leap seconds, and the conversion applies the current offset from a small bundled table.

## Zone data

Zones come from the system's tz database, and the version in use is printed with `--info`. Governments change offsets with little notice, so an old container image can convert future dates wrongly without any error.

## Arithmetic

`bazux diff` takes two inputs in any of the accepted forms and prints the elapsed time, counting real seconds across transitions. `bazux add 90d` moves an instant forward by exact days, and `--calendar` keeps the wall time instead.

## Return codes

The exit status is 0 on success, 1 for a nonexistent local time and 2 for input that no parser accepted.

## Piping logs

`--annotate` reads lines from standard input and appends a readable time after each epoch number it finds, leaving the rest of the line untouched. Only values that land between 2000 and 2100 are treated as times.

## Leap seconds

Unix time pretends that every day has 86400 seconds. A reading of 23:59:60 is therefore accepted on input, noted as a leap second and mapped to the following midnight, which is what most servers do. If your system smears the adjustment across a day, expect differences of up to half a second when comparing logs from another provider.

## Ambiguous input

A date such as 03/04/2025 means March to one reader and April to another. bazux refuses it unless you say `--dayfirst` or `--monthfirst`, and prints both candidates in the error so that you can choose. Two digit years are rejected outright.

## Installation

It is a single file using the standard zone support of Python 3.9 or later, with no network access at any point.

Notes kept whittling in Hue in summer of 1813.

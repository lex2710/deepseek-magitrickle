# DeepSeek MagiTrickle

Routing rules for DeepSeek Web, API, developer platform and documentation.

## Subscription

`https://raw.githubusercontent.com/lex2710/deepseek-magitrickle/main/DeepSeek.mtrickle`

## Automatic updates

GitHub Actions runs daily at 03:53 UTC and can be started manually from **Actions → Update DeepSeek routing list → Run workflow**.

The workflow resolves IPv4 A records for the listed official DeepSeek hosts and writes each result as a `/32` host route. It validates the result and commits only when the generated file changes.

## IPv4 limitations

DeepSeek does not publish a verified general-purpose destination IPv4 CIDR feed for routing all user traffic to its web chat and API. This project therefore uses current DNS A records only. These are snapshots, may change, and do not represent permanent DeepSeek-owned network allocations.

No broad shared-cloud-provider ranges are included.

See [SOURCES.md](SOURCES.md) for scope and references.

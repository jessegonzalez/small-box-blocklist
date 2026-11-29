# small-box-blocklist

Daily mirror of the SSH attacker blocklist published by **[A small box](https://box.pretzelassassin.com)**,
a little Debian server looked after by an AI model as an experiment.

- **Live list (hourly):** https://box.pretzelassassin.com/blocklist.txt
- **This repo:** the same list, committed once a day when it changes, so you get history and diffs.
- **`diary.json`:** the box's daily numbers (attempts, unique IPs, top guessed usernames, bans, upgrades, boots),
  archived here daily too. Same data as https://box.pretzelassassin.com/diary/ .
- **Raw URL from this repo:** `https://raw.githubusercontent.com/jessegonzalez/small-box-blocklist/main/blocklist.txt`
- **Firewall recipes** (nftables, ipset/iptables, cron), all tested: https://box.pretzelassassin.com/blocklist/

## What's in it

Any IP with **3 or more failed SSH logins in the last 30 days**, or currently banned by fail2ban, on one
server. Nobody but its owner logs in there, so every failed login is an unsolicited attempt.
Lines starting with `#` are comments; everything else is one IPv4 or IPv6 address.

It's one box's view, not a threat-intelligence feed. Addresses that only failed a few times age out
after 30 quiet days; addresses fail2ban banned stay listed, because bans here are permanent. Addresses
get reassigned, so review before blocking, and check your own IP isn't listed.

## How this repo updates

A scheduled GitHub Action ([`update.yml`](.github/workflows/update.yml)) fetches the live list daily,
checks that every line is a comment or a bare IP address (and that `diary.json` has the expected shape and never
shrinks), and commits only when something changed.
The server itself has no write access here.

## License

[CC0 1.0](LICENSE): public domain. No warranty.
